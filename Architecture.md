This page covers how Causal Companion is built: one desktop app with all its logic in Rust, the crates and what each owns, where data is kept, the processes the app starts, the ways out of the machine, and how it is packaged and updated. [How it works](How-It-Works) says what happens in a run; this page says where each part lives.

## In short

- **One app process, all logic in Rust** (ADR 0044). A Tauri 2 shell runs the Rust crates. The window is React and TypeScript and holds no logic. The headless `harness` command runs the same crates with no window (ADR 0050).
- **The agent core does no I/O.** It returns the effects it needs next, and a host performs them. The same input always asks the same effects, so a run's log can be replayed as a test.
- **Each boundary has one owner crate.** Only `egress` opens a network connection, only `sandbox` starts a process, only `store` names SQLite. The gate checks this; review alone does not.
- **Child processes only for work the app does not trust**: a parser worker for each file, and the model worker for embeddings. Each runs in the operating system's sandbox. There is no browser process and no script interpreter.
- **Models run outside the app.** The chat model and System One answer from model hosts (Ollama, SGLang or vLLM) on this computer, on the person's own network or tailnet, or over HTTPS. Only the embedding model runs inside, in the model worker. See [Models and hosts](Models-and-Hosts).
- **Encrypted SQLite files**: one per project, one for the person, and a shared cache. Every outbound call is written to a hash-chained log.

![The app process and its crates, its sandboxed child processes, the data folder, model hosts and the internet, each reached through the egress gateway](images/architecture.png)

The diagram's source is [architecture.drawio](images/architecture.drawio), for draw.io. Dashed boxes are not built yet.

## The parts

| Part | What it does | Where |
|---|---|---|
| Window | Draws state and sends intents: the open file, the Companion's pane, the project, the graph and the Wiki. Holds view state only ([Window and screens](Window-and-Screens)) | `apps/ui` |
| Shell | The app's composition root. It wires the crates together and owns the window, the menus, the system's file and folder dialogs, the keychain and updates | `apps/desktop` |
| `harness` command | The second composition root: the same crates, no window. It maps, asks, drafts, revises, evaluates and inspects from a terminal | `apps/cli` |
| IPC surface | Typed commands, events and channels: everything the window can ask for or hear | `crates/ipc` |
| Agent core | The loop as a state machine, the harness tree and its pinned core, the ledger of what a run was shown, and the verifier of cited claims ([Cited answers](Cited-Answers)) | `crates/core` |
| Host | Performs the core's effects (model calls and tool calls), independent ones side by side, under budgets, time limits and cancellation, across the pool of model hosts | `crates/host` |
| Shared wiring | What both roots share, so neither holds logic the other lacks: the data folder and its keys, the gateway and its log, model hosts, projects, mapping and asking | `crates/app` |

## The crates

One Cargo workspace. Each crate is the package `cc-<name>` in `crates/<name>`. `core`, `host`, `ipc` and `app` are in the table above.

| Crate | What it owns |
|---|---|
| `keychain` | The system keychain (the data key, the person file's salt, the approval key), the computer's hardware key where there is one, and the recovery code |
| `catalogue` | Every failure state: its type, its plain words and the next step. A failure with no entry does not compile |
| `store` | Encrypted SQLite files, migrations, full-text and vector search |
| `graph` | The causal graph and the work graph: types, reasoned edges, evidence, layers and walks. The only crate that reads or writes graph tables ([Causal graph](Causal-Graph)) |
| `codex` | The Wiki: pages as Markdown files, their index, staleness and retrieval. The crate keeps its old name ([Project Wiki](Project-Wiki)) |
| `ingest` | Walking a folder, the parser worker, chunking and previews; the document, text and passage tables ([Reading a folder](Reading-a-Folder)) |
| `extract` | Graph extraction: prompts, output schemas and the type allowlist; summaries |
| `models` | The model-host port: the Ollama client, the client for OpenAI-compatible servers (SGLang, vLLM), the host pool and measured abilities, System One's decision interface, and the response cache |
| `local-models` | In-app embeddings. The only crate that links a native inference runtime (ONNX Runtime) |
| `tools` | The built-in tools, each with its schema and approval class |
| `office` | Word and PowerPoint: read, create, update, tracked changes and citation anchors; charts as SVG ([Office documents](Office-Documents)) |
| `research` | Web search through engines with an API, reading pages, sources |
| `extensions` | Add-on servers (MCP), the skills loader, the catalogue of add-on tools, pinned sources ([Extending](Extending)) |
| `sdk` | A data-only module's manifest, its validator and test kit |
| `approvals` | Approval classes, signed single-use approvals, allowlists |
| `sandbox` | The per-platform sandbox launcher and its policies. The only crate that starts a process |
| `egress` | The egress gateway: egress modes, the SSRF guard, the outbound log, the proxy for sandboxed code, and the app's own tailnet connection. The only crate that opens a socket |
| `learning` | Steps as rows, lessons, the curator and ledger, the improve loop |

### Beside the crates

| Folder | What it holds |
|---|---|
| `apps/ui` | The window's views. `src/bindings.ts` is generated from `ipc` |
| `modules/` | Data-only modules: a manifest and written guidance, no code |
| `skills/` | Skills that come with the app: written know-how |
| `templates/` | Starting points for a skill, a module, a document type and a model host |
| `samples/` | Made-up folders and answer keys that anyone can run ([Testing and evaluation](Testing-and-Evaluation#harness-eval)) |
| `third_party/eigenpal-base` | Our fork of eigenpal's open-core Word editor, built with Node. Its `CAUSAL.md` lists our changes (ADR 0087, ADR 0118) |
| `third_party/ts_runtime` | A patched copy of the Tailscale library's runtime crate. Its `CAUSAL.md` says what changed |
| `xtask/` | The gate's own checks (`cargo xtask gate`) and the release's bill of materials |
| `scripts/` | Development scripts: the scratch window and the look line, timing runs, the editor build, the macOS release |
| `supply-chain/` | The audits and exemptions `cargo vet` reads |

## Rules between crates

Dependencies point one way. The apps depend on crates. A crate depends on `core`'s types and on its own concern. A module depends on nothing but `sdk`.

| Rule | Checked by |
|---|---|
| The core does no I/O: no async runtime, file, socket, process, clock, random source or environment | `cargo xtask deps` holds `core` to a short list of allowed dependencies; `cargo xtask scan` refuses I/O names in its source; a test asks the same input twice and expects byte-identical effects |
| Only `egress` opens a network connection | `deps` lets only `egress` depend on the HTTP crates; `scan` refuses socket types anywhere else |
| Only `sandbox` starts a process | `scan` refuses process spawning anywhere else |
| Only `store` names SQLite | `deps` and `scan` |
| Only `local-models` links a native inference runtime, and only `extensions` the MCP library | `deps` |
| Only a composition root touches the keychain, and only the shell depends on Tauri | `deps` |
| No crate names a domain: no core crate knows what a tender is | The domain-blindness scan over the crates' Rust, the prompts and the window's source, against `xtask/domain-words.txt`. Domain words live in modules and skills |
| No crate names a module | `scan`; only the composition roots name a module |
| The window holds no logic | `apps/ui/scripts/no-logic.mjs` refuses `fetch` and other connections, storage beyond view state, evaluated code, raw HTML and typed paths, and allows only vetted imports |

- **A shared helper lives once**, in the crate that owns its concern, moved there by the change that adds its second user (ADR 0041). A copied helper drifts.
- **Parked code stays in the tree behind a cargo feature left off.** Today: `ocr` on `ingest`, reading scans (ADR 0098), and `project-harness` on `app`, a project's own harness settings. Coding is parked too (ADR 0102), but its command tool is not yet behind a feature.
- **`tailnet`**, on `egress`, is the app's own connection to the person's tailnet. It is on in every build of the app and `harness` (ADR 0112); the gate also lints and tests a build without it.
- **`dev-keychain`** keeps the keys in plain files in a scratch data folder, for development runs where a keychain prompt would block. It is off by default, so a release build cannot have it, and every run with it says so.

## Processes

| Process | What runs | What it may reach | How it talks |
|---|---|---|---|
| The app | The shell, the crates, and the window in its webview | The project's folders, read through parser workers; changes only in the Working Folder; the network only through `egress` | Window and core by the IPC surface |
| Parser worker | The app's own program in parse mode, one for each file. It returns the file's text, layout and spans | That one file, read-only. No network. Caps on size, pages, characters and time | Arguments in, one line of JSON out |
| Model worker | The app's own program in model mode: in-app embeddings on ONNX Runtime. It confines itself before reading a request, and exits after five minutes with nothing asked | The model files, read-only. No network | One JSON request a line on its input, one answer a line on its output |
| Add-on server | A third-party MCP server, installed from a pinned source | Its own code, its scratch folder, and its declared hosts through the gateway's proxy | MCP over stdio |

- **The sandbox is built for macOS only**: Seatbelt, applied through the system's own call. Linux (Landlock with seccomp) and Windows are not built, and a platform ships only once its sandbox is proven.
- **The model worker runs unconfined only when the system refuses** to confine it, and then it says so.
- **An add-on server is installed but off.** Its stdio client and its credential for the gateway's proxy are not built, so it cannot start yet.
- **No script and no browser.** A skill's scripts are not run. Office files are made and changed by native tools in the app process, fenced to the Working Folder (ADR 0104). "Open in Word" hands the file to the operating system; the app never drives Word or PowerPoint (ADR 0087).

## Ways out of the machine

Every outbound call goes through `egress`, under the egress mode the person sets, and is written to the outbound log (ADR 0010). [Privacy and security](Privacy-and-Security) has the rules.

- **Model hosts**, by `models`, at their exact host and port. Private material goes only to hosts trusted for Private. The app can join the person's tailnet itself to reach them (ADR 0068, ADR 0112).
- **Search engines and web pages**, by `research`, under the SSRF guard.
- **In-app model files and add-on sources**, pinned by hash or commit, fetched only on the person's yes.
- **The update feed**, by the shell, only when the person allows or asks.

## The IPC surface

- **Commands** carry intents ("start this task", "open this file", "approve this card") and queries ("this graph slice", "this Wiki page"). Each takes typed input and is granted to the app's own windows only, the app's window (`apps/desktop/capabilities/main.json`). No plugin gives the webview the file system, the shell, HTTP or dialogs.
- **Channels** carry streams: a turn's steps, tool calls, approval requests and verifier results, and a long job's progress. Cancelling stops the job, and the window says so.
- **Approvals belong to the core, never the window.** A card sends the approval's id; the core checks and signs it (ADR 0011, ADR 0033).
- **Types are generated from Rust** by `specta` and `tauri-specta`. A change on one side that the other does not follow fails the window's typecheck.
- **The webview is guarded in proportion** (ADR 0117): no text from content ever runs as script. Its content security policy lets scripts come only from the app, requires Trusted Types for script, and refuses objects, form posts, frames from anywhere but the app, and being framed. Inline styles are allowed.

## Data

The data folder's layout is set in `crates/store/src/lib.rs`:

```text
<data folder>/
  person.db                  settings, projects and their salts, model hosts and their measurements, the profile
  cache.db                   the shared cache: saved model replies and embeddings that held nothing Private
  recovery.key               the data key, sealed under the recovery code
  projects/<id>/project.db   documents, passages, the graph and evidence, the Wiki's index, chats, runs, lessons
  projects/<id>/scratch/     the sandboxed tools' working folder
  models/                    in-app model files, each named by its SHA-256
  modules/  extensions/      the modules and add-ons the person adds
  updates/                   a downloaded update while it is checked
  logs/outbound.jsonl        the outbound log
  eval-log/                  results of `harness eval`
```

- **Three kinds of SQLite file**, all behind `store`: the person's, a project's, and the shared cache. Each is encrypted by SQLCipher under its own key, derived from the data key (ADR 0052). A transaction on a file that can be written begins by taking the write lock, so a map and an ask on one project wait their turns rather than fail; an ask's graph walks read in a snapshot beside a map's writes (S464).
- **The outbound log is a JSON-lines file**, owned by `egress`. It is append-only, and each entry carries an HMAC that names the entry before it, so a changed or removed entry shows as a break. It never holds a body, a path or a query. It is not yet encrypted at rest.
- **Every project is Shared unless the person marks it Private** (ADR 0083, ADR 0090). A Private project's saved replies stay in its own file (ADR 0082).
- **Sources are read where they are.** The store keeps text, passages, spans and the graph, not copies of the files.
- **The Wiki is a folder of Markdown files**, `wiki` in the project's Working Folder. The files are the truth; the project's file keeps only an index of them, rebuilt at any time (ADR 0121, ADR 0122).
- **A backup is not in a store.** It is a copy in `Backups` beside the file changed, in the Working Folder.
- **One writer per project file.** A second process opening a project already open, such as `harness` while the app has it, is refused in plain words: "This project is open in …".
- **Deleting a project** deletes its file, its scratch folder and its salt. The salt is overwritten where it lay, so the project's key can never be derived again. The person's own files are never touched.

### Migrations

- **Each file kind has its own ordered, append-only list** of migrations, counted in the file. Each crate that owns tables (`graph`, `codex`, `ingest` and others) keeps its own list on the file, counted per owner.
- **A file runs any missing migrations when it opens**, each in its own transaction. A failure leaves the file as it was and says so.
- **A file newer than the app is refused**, never opened and guessed at.

### Caches

| Cache | What it is | Where |
|---|---|---|
| Response cache | Every model call's whole reply, found by the request and the model, never the host (ADR 0131). Kept 60 days unless the person sets 1 to 365; `harness cache clear` empties it (ADR 0081) | The shared cache; a Private project's in its own file |
| Embeddings | Found by the passage's text and the embedding model | As the response cache |
| Content hashes | An unchanged file is skipped on a later map | The project's file |
| Model measurements | Per host, its server's version, model and digest | The person's file |

## Packaging and updates

- **Packaged for macOS today, Windows next, then Linux** (ADR 0047, ADR 0139). One Tauri bundle per platform, with no Node inside and no model bundled. `harness` is to ship inside the bundle (ADR 0050); the macOS build does not hold it yet.
- **macOS (Apple silicon)**: a DMG, signed with a Developer ID, notarised and stapled by `scripts/release-macos.sh` (`npm run release:mac`), which then checks every signature. `--check` checks the certificate and credentials without building. No secret is kept in the repository (ADR 0040).
- **Windows is being tested from source, with no package yet.** With no Windows sandbox, files are read outside one, every map says so, and pages from the web are not read. With no Windows keychain, only a development build opens its data, and it keeps its keys in plain files.
- **The Windows and Linux packages are not built.** They wait for their sandboxes.
- **Builds are locked**: cargo with `--locked`, the window from its lockfile (`npm ci`), and the toolchain pinned in `rust-toolchain.toml`. `cargo xtask sbom` writes a CycloneDX bill of materials beside the DMG.
- **Native pieces are named**, each with its licence: ONNX Runtime for embeddings and SQLCipher for the store. PDFs are read by `oxidize-pdf`, a Rust crate.

### Updates

- **A static `latest.json`** in Tauri's feed format, read by the app's own code through the gateway, so the egress mode governs it and the outbound log records it (ADR 0040, ADR 0099). The webview holds no updater permission.
- **Checked only when the person allows or asks**: "Check automatically when the app starts" is off until they turn it on, and "Check now" is in About.
- **Downloaded only when asked**, into the data folder's `updates` folder. The minisign signature is checked against the public key built into the build. The feed is not signed, so the app reads the version inside the signed bundle and refuses anything not newer.
- **A build with no feed or no key built in** (`CC_UPDATE_FEED`, `CC_UPDATE_KEY` at build time) never checks, and says "Updates aren't set up in this build".
- **Not built**: installing a checked download, which waits for a signed release build and a published feed. `harness` updates with the app, never by itself.

### First run

The app makes its encrypted data folder and shows the recovery code once. The Start screen's **Get ready** then says what is missing. The person adds the model hosts they already run; the app probes each and measures its models. In-app models download only on the person's yes, named with their size and licence and checked by hash. **Not built**: a guided path from an empty computer to a working model host. Without a host, nothing that needs a model works.

## Built and not built

| | What |
|---|---|
| **Built** | The app process and window, the IPC surface, the core and host, the store, the gateway and its outbound log, the macOS sandbox with the parser and model workers, the `harness` command, model hosts on Ollama, SGLang and vLLM, the signed macOS build, update checks and downloads |
| **Not built** | The Linux and Windows sandboxes and keychains, and so their packages; running an add-on server; writing workbooks and PDFs (`office` covers Word and PowerPoint); installing an update; `harness` inside the app's bundle; encrypting the outbound log |

What the window shows and which kinds of task work end to end: [Window and screens](Window-and-Screens), [Office documents](Office-Documents) and [Task kinds](Task-Kinds).

## Where a new thing goes

| Adding | It goes in |
|---|---|
| Something the window can ask for | A command or channel in `ipc`, handled in the shell |
| A domain word, rule, framing or check | A skill or a data-only module, never a crate ([Extending](Extending)) |
| A built-in tool | `tools`, with its schema and approval class |
| Reading or writing a kind of office file | `office`, offered as a tool through `tools` |
| Any outbound call | Through `egress` |
| Anything that runs a process | Through `sandbox` |
| A table or a migration | The owning crate's list, through `store` |
| A failure state | A `catalogue` entry, with a test of the words the person sees |
| A screen or component | `apps/ui`, using only the generated bindings |

## Failures this part owns

Each is a catalogue entry, shown where the person meets it (ADR 0042): the app cannot open its data (the key is missing, the file is damaged or newer than the app), and the window says which; a child process crashes or overruns its caps, and its step shows as failed with the reason; the project is open in another process, which is named.
