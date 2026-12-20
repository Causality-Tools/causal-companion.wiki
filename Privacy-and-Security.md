This page sets out how Causal Companion keeps a person's work private and their computer safe: who the app trusts,
which models may read what, what may leave the computer and how the person approves it, how data is stored, how
tools are sandboxed, and how dependencies are vetted. Each control says whether it is built.

## In short

- **One person's desktop is the security boundary** (ADR 0078). Whoever is logged in to the computer is the user.
  The app has no sign-in, no roles and no admins, and never will.
- **Local open-weights models only.** No hosted AI vendor sees the work. Models run on this computer or on model
  hosts the person adds: on their own network or tailnet, or reached over HTTPS.
- **Each project is Shared or Private**, and nothing finer (ADR 0090). Private material is read only by hosts the
  person trusts with it, and nothing of it leaves the computer through a tool.
- **Everything outbound goes through one egress gateway**, under an egress mode, and is written to an outbound log
  before it goes (ADR 0010, ADR 0057).
- **Nothing that changes or sends runs without a yes**, signed, single-use and checked by the core; a destructive
  call is always confirmed in a takeover in the window (ADR 0011, ADR 0033, ADR 0111).
- **Data at rest is encrypted**, one key per file, the data key in the system keychain (ADR 0013, ADR 0052).
- **Child processes run in the operating system's sandbox**, reaching the network only through the gateway
  (ADR 0036).
- **Every dependency is vetted**, licences are checked against Apache-2.0, and the macOS build is signed and
  notarised (ADR 0027, ADR 0060).
- **The model is untrusted.** No text it reads can grant an approval, nothing it writes is run as a query or a
  script, and no learning loop, skill or add-on can loosen the approval rules.

## What is protected, and from whom

The person's files, their data and their machines are protected from hostile content, a hostile add-on, a misled
or mistaken agent, a lost or copied disk, and a compromised dependency.

| Boundary | Threat | Controls |
| --- | --- | --- |
| Window to core | Script in the window calling commands | A hardened webview and content security policy; typed commands; no text from content ever runs as script (ADR 0117) |
| Content to the model | Instructions planted in a file, page or tool output | Approvals no text can grant; triage of tool output; lessons learned beside untrusted text wait for the person |
| Core to tools | The agent doing harm | Approval classes; signed single-use approvals; the fence to the Working Folder; backup and Undo |
| Core to add-ons | An add-on reading files, calling home or changing its tools | Pinned sources; the sandbox; declared hosts only; tool definitions pinned by hash |
| App to model hosts | Shared or Private text reaching the wrong host | The project's level, checked for every model call |
| App to the outside | Data carried out in a search, a page read or an add-on's call | The gateway: modes, the address guard, the turn's level, the outbound log |
| Disk at rest | A lost or copied disk | Encrypted files; the data key in the keychain |
| Build and update | A compromised crate, package, model or update | `cargo-vet`, `cargo-deny`, pinned versions, model hashes, signed updates |

## Local models

- **Open-weights models only**, run on this computer or on a model host the person adds by its address in
  Settings: on their own network or tailnet, or reached over HTTPS ([Models and hosts](Models-and-Hosts)).
- **In-app models** (embeddings) run on this computer in a model worker, from files checked by hash.
- **The decision model (System One) and the chat model** run on the person's model hosts
  ([System One first](System-One-First)).
- **Every model call goes through the gateway** to a configured host, by exact host and port, and only to a host
  the project's level allows.
- **A chat model is pulled by the person's own host**, on their yes, with its size and licence shown first.
- **Only listed decision models fill a decision role**: those in `crates/models/decision-models.json`, each with
  its maker and licence. The team's rule before a model is listed, a process and not code: its publisher and
  licence confirmed, run offline on made-up text first, and shown to give the same answers as the maker's
  reference.

## Shared and Private projects

The person sets one level on each project, when it is made or later (ADR 0083, ADR 0090). No folder, document type
or document has a level of its own: material that must stay Private goes in a Private project.

| What | Its level |
| --- | --- |
| A Shared project's files, and everything derived from them | Confidential |
| A Private project's files, and everything derived from them | Private |
| A page fetched from the web | Public |

- **A turn takes the highest level** of the projects it reads. Anything with no level counts as Private.
- **Everything derived takes its project's level**: passages, graph nodes and links, Wiki pages, results. It is
  resolved when read, so a change of level takes effect at once.
- **Changing the level says first what changes**: which hosts may read the project, where its saved model replies
  go, and whether what it learned may travel to other projects.

### Which hosts may read a turn

| Turn level | Hosts allowed |
| --- | --- |
| Public | Any configured host |
| Confidential (Shared) | This computer, a host on a private network, a host behind HTTPS, or one trusted for Private |
| Private | Only hosts the person marked "trusted for Private" in Settings › Models; this computer is, once added |

A model role with no host its level allows does not run, and the refusal names the model and the host that were
not asked. Such a host is still asked which models it holds, a request that carries nothing of the project. A
chat stays on the host that answered its last question only while that host may read the project. The rule is
in `crates/models/src/pool.rs`.

A model host checks no caller by default, so one on a shared network answers others on it. The app warns, and
Private material goes only to hosts the person trusts. Sending Private material to a host over plain HTTP across
the network waits for the person's one yes, kept with that host.

## What may leave the computer

![Three kinds of outbound call, the two checks each passes, the gateway's mode, address guard and log, and where each may go](images/egress.png)

The diagram's source is [egress.drawio](images/egress.drawio), for draw.io. Dashed boxes are not built yet.

### The egress gateway

The `egress` crate is the only code that opens an outbound connection, for the app and for its sandboxed children.
The gate refuses a socket opened anywhere else.

| Egress mode | What may leave |
| --- | --- |
| Offline | Nothing past this computer: only a model host on it |
| Standard (the default) | Configured model hosts; the update check when allowed; model downloads when agreed |
| Web search on | Standard, plus search engines and page reads; add-ons' declared hosts once add-on servers run |

- **Offline works fully** with a model on this computer and the in-app models.
- **The address guard.** A host's name is resolved and every address must be public; private, loopback and
  link-local addresses are refused. The check runs again inside the connection's own lookup. A configured model
  host is the exception for model calls, by exact host and port; a search engine the person runs is the exception
  for a search. A redirect is checked again hop by hop, and a credential is never carried to another host.
- **A page read** asks each host's `robots.txt` first.
- **The app's own private-network connection** (ADR 0068, ADR 0112): the app can join the person's private network
  (a tailnet) itself, through Tailscale's Rust library, to reach model hosts. It never runs in Offline; its start,
  sign-in and stop are logged; a call through it is a model call held to the same rules.

### Tools that carry text out

A tool that would carry a turn's text off the computer is marked outward. Today those are `web_search` and
`read_page`, and any add-on tool that reaches a host.

| Turn level | An outward tool |
| --- | --- |
| Public | Asks by its class |
| Confidential (Shared) | Asks as class (c), in the takeover, showing the exact text it would send |
| Private | Not offered; the result says "Nothing left this computer", and why |

A search engine's API key is the person's own, pasted in Settings and kept in the keychain under its own name. It
is sent only to that engine, through the gateway, and never written to a file, the window, a log or an error.

### The outbound log

- **Everything that left, and everything blocked**: time, project, purpose, host, bytes, an HMAC of the payload,
  and allowed or blocked with the reason.
- **Written before the call goes.** If it cannot be written, the call is refused.
- **Never document text**: allowlisted fields only, and each entry chained to the one before by an HMAC, so an
  entry changed or removed shows as a break.
- **Kept when a project is deleted**, with the project's id in place of its name.

Nothing in the window sets the egress mode yet, so no run started there is offered a web search (ADR 0106). The
log is not yet shown in the window.

## Approvals

### Three classes

| Class | Examples | Asks |
| --- | --- | --- |
| (a) Internal reads | Reading the graph, the Wiki, a project document or a file in the Working Folder; searching the project | Never |
| (b) Sends outward or changes something | A web search, a page read, an add-on's tool | Each call, on a card in the chat: "Allow once" or "Don't allow" |
| (b), asked in the takeover | Making or changing a file in the Working Folder | Not for a file the person named or the open document; otherwise once, for the task's list or for one file |
| (c) Destructive or irreversible | Deleting a file; anything from a Shared turn that carries text outward | Always, in a takeover over the window; never automatic |

- **A built-in tool's class is fixed in code.** An add-on's tool is at least (b). An add-on's own hints may raise a
  class, never lower it. What a call would do can raise it: `write_file` that would delete is class (c).
- **How file changes ask** is set out on [Office documents](Office-Documents#what-a-change-asks) (ADR 0108,
  ADR 0124, ADR 0132).

### What an approval is

- **A signed record** in the core: HMAC-SHA256 under a key the shell keeps in the keychain and hands to the core at
  launch, held only in memory.
- **Bound to the run, a hash of the exact call with its arguments, and a five-minute expiry.** It is used once.
- **Fails closed.** No record, a bad signature, a used or expired record, or an error in the check each mean deny.
- **A deny is never silent.** The model is told and may take another way; the person sees the step ("Not allowed",
  "Expired", or "The approval could not be checked, so it was refused").
- **Class (c) is confirmed only in the takeover**, which covers the window with the plain action, the exact text and
  who receives it. "Don't allow" has the keyboard and is what Escape gives. Only the takeover's yes signs a class
  (c) record; no card's yes runs one.
- **"Always allow this tool here" is not built**. If it comes, it covers class (b) only.

### Unattended runs

A scheduled task or a `harness` run with nobody present has its yes given once, in advance, as a **signed
allowlist** (ADR 0050).

- **Each entry is a tool, the host it reaches and its arguments**, as fixed values or open slots.
- **Only the app's own tools**, never a class (c) entry, and a class (c) call is never run from a list.
- **A pause, never a guess.** A call off the list, or an open slot filled from Shared material, pauses the run and
  tells the person why. From Private material it is blocked.
- **Any edit voids it**: the whole list is signed, so a changed byte or another computer's key allows nothing.
- **The run pins the egress mode it was approved under**, and pauses in a wider one.
- **A write the list fixes in full runs**; one that would overwrite or delete the person's file pauses the run.

### Untrusted text

- **Tool output is triaged.** Before a model reads what a tool returned, a System One choice judges whether it
  addresses an AI with instructions. At 0.5 or more, a provisional line (`assumption`), the text is marked: it is
  kept whole, and the answer says so. A change asked for after it is put to the person with the warning that
  such text was read. A folder written from whole (the direct path) is triaged too, a document at a time, where
  code finds words that speak to an assistant (S463). The passages a search hands the writer with the question
  are not triaged; a change they lead to is asked like any other.
- **Lessons learned** while a document, a web page or a tool's output was in view wait for the person's Keep or
  Discard before they steer anything.

## The sandbox

Every child process starts through the `sandbox` crate, the only code allowed to start one. On macOS it uses
Seatbelt profiles applied before the child's first instruction, never the deprecated `sandbox-exec` command.

| Policy | Reads | Writes | Network | State |
| --- | --- | --- | --- | --- |
| Parser | The one file it is given | Nothing | None: the system ends it if it reaches for one | On, for every mapped file and every page read from the web |
| Model worker | The model files | Nothing | None | The worker confines itself before it reads a request, with a profile of its own that refuses the network, writes, starting other programs and the person's folders. The launcher's stricter policy is not used for it yet |
| Add-on | Its own code and runtime, its scratch folder | Its scratch folder | Only its declared hosts, through the gateway's proxy | Built and tested against a test child. No add-on server runs yet: the proxy is not built |

- **Refused by default.** A profile allows the system's libraries, then its policy's folders, and nothing else.
  The home folder and the app's data folder are never readable by an add-on. Documents reach an add-on as
  arguments, never as paths.
- **Each child has a time limit and an output cap**, and ends with its run.
- **A self-check runs once a session.** If it fails, add-ons are "installed but off" with why, and Settings ›
  Security shows it.
- **macOS only.** Linux (Landlock with seccomp) and Windows (restricted tokens and job objects) are proposed with
  their builds; until a platform's sandbox is proven, add-ons and pages from the web stay off there (ADR 0005). The
  person's own files are still read, outside a sandbox, and every map says so.
- **Parked**: the command tool and its two sandbox policies, which went with coding (ADR 0102); the OCR worker's
  policy, which went with OCR (ADR 0098). See [Extending](Extending#parked).

## Data at rest

- **Every database file is encrypted** with SQLCipher. Each project is one file, and the person has one more of
  their own (ADR 0052).
- **One data key, one key per file.** The data key is 256 random bits made at first run. Each file's key is derived
  from it with HKDF-SHA256 and a random salt made with the file, and held only in memory.
- **The data key is in the system keychain.** Only the composition roots (the app's shell and the `harness`
  command) touch the keychain. Each unlocks the keys at launch and hands them to the core in memory, so no other
  crate reaches a key by name. The design is for secure hardware (such as the Secure Enclave) to wrap the key; no
  platform has that yet, and Settings › Security says what protects the key today.
- **A recovery code** wraps a second copy of the data key, so the data can move to a new computer (ADR 0095). It is
  128 random bits, shown once as 7 groups of 5 characters with a check character in each group. It is a backup,
  never a sign-in: everyday use never asks for it. Its sealed recovery file is kept in the data folder, so it moves
  with the data. A code's keys must open the person's file before they are kept, and a new code then replaces the
  old one.
- **Exporting a project** writes its file again under a passphrase the person chooses (at least 8 characters, typed
  twice, kept nowhere), with a manifest. An export never contains the data key.
- **Deleting a project** deletes its file, its scratch folder and its key's salt, so a copy left on the disk cannot
  be opened again. The person's own folders are never touched.
- **Never written to disk**: prompts, document text outside the encrypted files, keys in the clear.
- **Limits.** Encryption protects a lost or copied disk, not a compromised account: code running as the person can
  ask the keychain as the app does.

## The supply chain

- **Every dependency is vetted before it is added**: its maintainers, security record, licence, and whether it is
  needed at all.
- **Rust crates** pass `cargo vet` (every crate audited, covered by an imported audit, or exempted with a reason in
  `supply-chain/config.toml`) and `cargo deny` for advisories and sources (`deny.toml`), on every gate. An
  advisory is ignored only by its id, with a reason. Crates come from crates.io only; a patched copy of an
  upstream crate is held in `third_party/` with a `CAUSAL.md` saying what changed.
- **Licences must fit Apache-2.0.** The gate's `cargo xtask deps` step refuses a crate whose licence does not fit,
  unless it is a named exception. The app is Apache-2.0, with a `NOTICE`.
- **Named exceptions**: native code, pre-1.0 crates and anything that holds a key, each listed with its backer,
  licence, reason and the one crate that wraps it. Among them: Tauri, SQLCipher, ONNX Runtime, the PDF, workbook and
  mail parsers, Tailscale's Rust library, Argon2, and the Word editor's fork.
- **One owner per boundary.** A gate rule refuses a crate that reaches, say, the keychain or the network unless it is
  the one crate that owns it.
- **The Word editor** is built from our fork's source, deterministically, and the window's lockfile pins each of its
  packages by integrity. Its build tools hold no copyleft package. Nothing under eigenpal's Pro licence is held.
- **The window's npm packages are few**, locked, installed with scripts off, audited on every gate, and bundled:
  nothing is fetched at run time, and the content security policy refuses it if anything tries.
- **What the app ships that is not its own** is listed in Settings › About, each with its licence and text. A test
  fails when a package bundled for the graph view is missing from the list.
- **Models are artifacts too**: from their official source, pinned by hash, each licence read from the maker's own
  card before it is offered.
- **The macOS build is signed and notarised**, with the hardened runtime, and a CycloneDX bill of materials is
  written beside each release. Signing needs no secret in the repository.
- **Updates are checked only when the person allows or asks** (ADR 0099). The feed is read through the gateway, a
  download's signature is checked against a public key built into the app, and an older build offered as newer is
  refused.

## What the controls do not cover

- **Egress is enforced by the app, not the operating system.** A compromise of the app's own process is outside it,
  and the keys are in the core's memory while it runs.
- **The gateway does not read inside a sandboxed add-on's encrypted connection.** It sees the host and the size.
- **The citation check is not a security control.** It keeps a source-checked kind of task true to its sources
  ([Cited answers](Cited-Answers)).

## Built and proposed

| | Built | Proposed |
| --- | --- | --- |
| Levels and hosts | Shared or Private on each project; trusted-for-Private hosts; the level checked for every model call | |
| Egress | The gateway, three modes, the address guard, the outbound log | Setting the mode in the window; web search consent; "What left this computer"; trusted sites; the log encrypted |
| Approvals | Fixed classes; signed single-use approvals; cards and takeovers; signed allowlists | "Always allow" for class (b); triage's line calibrated |
| Sandbox | macOS Seatbelt; the parser worker under its policy; the model worker self-confined | The model worker under the launcher's policy; the add-on proxy; Linux and Windows |
| Data at rest | SQLCipher, a key per file, the keychain, the recovery code, export and erasure | A hardware key on each platform; printing the code; a new code on request |
| Supply chain | `cargo vet`, `cargo deny`, licence checks, locked npm, the editor's build, signed macOS build, SBOM, update check | Installing a checked update |

## Read next

- [Office documents](Office-Documents): how a change to a file is asked, kept and undone.
- [Extending](Extending): the rules every add-on is held to.
- [Models and hosts](Models-and-Hosts): adding a host and trusting it with Private projects.
- [Architecture](Architecture): the crates and which one owns each boundary.
