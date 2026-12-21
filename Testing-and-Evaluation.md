This page covers how Causal Companion is checked: the gate and the tests that hold its rules, looking at the app, live runs, and `harness eval`, which measures whether a change makes results better. [How we work](How-We-Work) says when each runs in an arc.

## In short

- **Two kinds of check.** Tests prove the rules hold, with no model and no network. Evals measure results on real local models; they are runs of `harness eval`, never tests, and never part of the gate.
- **A story runs the tests it adds or changes. The gate runs once, at the end of an arc** (ADR 0128).
- **Evaluation is by kind of task** (ADR 0101). A checked kind is scored on supported claims against an answer key. An unchecked kind's measure is not built.
- **Build, look, then measure.** The app is looked at as each arc lands. Reviews and measurements wait until the office harness works (ADR 0088, ADR 0109). The inversion is proven by path tests ([below](#path-tests)); benchmarks and calibration come after them.
- **An answer-quality change is judged on three asks**, reported as a spread, never on one ask.
- **Measure on the setup people run**, and never clear the response cache before tests, evals or live runs.

## The gate

| What | When | Runs |
|---|---|---|
| **A story's own tests** | As each story lands | The code compiles, test code included, and only the tests the story adds or changes run |
| **The gate**, `cargo xtask gate` (`npm run gate`) | Once, at the end of an arc, before anything long-running | Every step below, about ten minutes |
| **Release checks** | Before a release, when the product owner asks | Proposed, not built: the sandbox suite on each platform, an office round-trip suite, parser accuracy, a build for each platform |

The gate's steps, in order, from `xtask/src/main.rs`. It stops at the first failure, naming the step and what failed, and prints how long each step took.

1. **The build folder kept small.** Object files no build has written for three days leave `target/debug/deps`; the step counts the folder's files, warns over 200,000 and never fails (`cargo xtask sweep` runs it alone). A huge build folder makes every test program slow to start.
2. **Format**: `cargo fmt --all -- --check`.
3. **Lints**: `cargo clippy --workspace --all-targets` with warnings denied. `unsafe` code is refused everywhere except a few marked places in `sandbox` and `store`.
4. **Dependency owners and licences** (`cargo xtask deps`): only a crate's owner may depend on it directly (see [Architecture](Architecture#rules-between-crates)); `core` keeps to its allowed list; test-only features stay in dev-dependencies; every licence fits Apache-2.0 or is a named exception; no file under the Word editor vendor's paid licence is in the tree.
5. **Supply chain** (`cargo xtask supply`): `cargo deny check advisories sources`, then `cargo vet`. A new crate that no audit covers fails here, and the message gives the exact commands. With no network, the cached advisory database is used and the gate says so.
6. **Domain-blindness and source rules** (`cargo xtask scan`): no domain word in the crates, prompts or window; sockets, processes and SQLite only in their owner crates; no I/O in `core`; no module named outside a composition root; no page of the old spec cited, where a comment cites the wiki's page.
7. **The call-site ledger** (`cargo xtask ledger`), where the wiki's clone sits beside the code's: [the ledger's page](Call-Site-Ledger) has one row for each chat purpose the code names, and none other. A purpose with no row fails, named.
8. **Tests**: `cargo test --workspace`.
9. **The patched Tailscale runtime's tests**, built on their own in `third_party/ts_runtime`.
10. **A build without the `tailnet` feature**: `egress` linted and its tailnet tests run without it, and `harness` checked to say it cannot join.
11. **The Word editor built from our fork** (`node scripts/editor-build.mjs --check`), checked against what the window installed.
12. **The window's typecheck, lint and tests** (`npm run check` in `apps/ui`): TypeScript, the no-logic lint and Vitest.

The gate needs `cargo-deny` and `cargo-vet` installed, and `npm ci` run in `apps/ui` first; it says so when either is missing.

- **Run it in the working tree, in the foreground**, with no edit under way and nothing else being timed. Run it once for an arc, and again only to confirm its failures are fixed.
- **A failure is fixed then**, in a commit named for the story it belongs to.
- **A step much slower than its work explains is a fault to fix**, never called slow by design. Suspect the build folder's size first.
- **A test that passes only sometimes is a failure**, fixed, never run again until it passes (ADR 0042).

### Per story

`cargo check`, then `cargo test -p <crate> <filter>` for the tests the story adds or changes, and `npm run --silent check` in `apps/ui` when the window changes. Never a whole crate's tests or the workspace's per story. A story that changes words the tests assert greps every crate's tests for the old words.

## Path tests

The inversion is proven by functional tests of the execution path, F01 to F20
([The inversion](The-Inversion#functional-acceptance)), not by benchmarks.

- **The trace records each call's order, tier, role and purpose**, whether the cache or the host answered
  (`--trace`, S398). Checks over it (`cc_models::paths`) assert no call to the chat model, chat calls only for the
  purposes allowed, one call before another (the evidence check before the first writer call), and the answer
  written once; a check that fails names each call it did not allow.
- **A span says where a step's time went** (`harness ask --trace`, S449): one line for the reading before the
  first step, one for each step and one for the checks after the last, each with its whole time and four parts
  of it, in milliseconds: waiting for a place on the decision host, in the models (the decision host answering
  and the chat model's calls, the fact check's among them), looking up, and in the project's database. A
  look-up is timed from its start to its end, so what it asks the decision model and reads from the database
  is in that count and in theirs too. A step's span runs from where it
  says it starts to where the next one does, so a call is counted on the step that made it; calls made at once
  are summed, so the parts can come to more than the whole. Where a step went another way it ends with the
  reason, one of three fixed in code: the choice was handed up to the chat model, the decision model did not
  answer, or the fallback decision model answered. A span holds counts and that reason only: no word of a
  source, a question or a reply, no address and no key. Spans are kept with the run's result, not saved, and
  the window does not show them.
- **A chat model that refuses every call** (the stub host's `refuse_chat`) stands in where none should be needed:
  known-domain mapping, answers the graph holds, supported atomic claims, ordinary multi-hop look-ups. A call that
  should have gone fails the test even when the answer is right; an expected escalation allows only that call.
  The app's path tests live together (`crates/app/src/tests/paths.rs`), those of the gate before writing in
  `crates/core/src/tests/gate.rs`.
- **Every call a role makes is asserted, answered from the cache or not**, so a saved reply cannot hide a
  dependency; the cache is never cleared. Saved replies live in the data folder (`cache.db`), so a live path run
  that must reach the model uses a fresh data folder.
- **The normal defaults**, as the `harness` command and the window run them, never a path only tests use. Each
  scenario runs once; one live smoke test on the approved hosts checks the wiring.

## The tests that hold the rules

| Rule | How it is held |
|---|---|
| The core does no I/O | The same input asks byte-identical effects (`crates/core/src/tests.rs`); the dependency allowlist and the scan |
| The core never names a domain | The domain-blindness scan over the crates, the prompts and the window |
| Boundaries have one owner | `cargo xtask deps` and `cargo xtask scan`, each with tests of its own refusals |
| Every edge has a reason | The graph's type and its table both refuse an empty reason |
| A checked claim cites what it was shown | The verifier's tests: keys, paths, Wiki pages and handles never shown are refused ([Cited answers](Cited-Answers)) |
| Nothing fails silently | Every error type maps to a catalogue entry, or the crate does not compile; tests assert the words the person sees |
| Approvals fail closed | A used, changed, expired, forged or other run's approval is refused (`crates/approvals`) |
| The sandbox holds | The sandbox's tests start real children under each policy and check what is refused |
| The window and core agree | `bindings_are_current` fails when the generated TypeScript is stale (`npm run bindings` rewrites it) |
| The window holds no logic | The no-logic lint |
| Office files survive | Written files are reopened and read whole by the core, their anchors checked. No check drives Word or PowerPoint (ADR 0087) |

## Looking at the app

A build is looked at in the real window as each arc lands, before anything is reviewed or measured (ADR 0109). A look scores nothing. The look line lets an AI assistant do it without a person at the screen:

- `npm run dev:look` starts the window on a scratch data folder with the look line on; `npm run dev:scratch` starts the same window for a person, with the line off and the system's own dialogs. `node scripts/look.mjs run '<js>'` runs a step in the window and prints what it gives; `shot <file>` captures the window, even while it is covered; `answer '<json>'` queues answers for the system's dialogs. A dialog with no answer waiting is cancelled, and the step fails. The confirmation of a call that cannot be taken back is never scripted.
- `npm run dev:look -- --built` starts the same window on the bundle a person's app is built from, under the app's content security policy, and reports each refusal by the policy. The development server's pages run under no policy, so only this look proves anything about one.
- The look line belongs to the development server, on this machine only, with a token in the scratch folder. A release build holds none of it.
- What a look cannot do is what only a real pointer or keyboard does: a drag from the Finder, a hover, a system shortcut. Those stay with a person's own look.

Scratch runs use the `dev-keychain` build, so nothing waits on a keychain prompt. A scratch folder never holds real documents.

## Live runs and timing

A live run is a real run on real models: a look in the app, an ask, a map, a timing. It comes after the arc's gate.

- `harness ask <project> "<question>" --kind <kind> --open <file.docx> --selection <text>` makes a run as the window makes it; `--timing` then prints each chat-model call with its role, model, host, seconds, tokens and its prompt's size by section.
- `node scripts/time-kinds.mjs <project> <open.docx> <selection> <out folder>` times three asks, an Edit of a selection, a section drafted into the open document and an Answer, and writes the table. Its output holds the project's words, so it goes outside every repository.
- `npm run demo` sets up and maps the made-up demo project from `samples/demo-folder`; `npm run demo:ask` and `npm run demo:eval` ask it and score it.
- **Plan every job to fit 30 minutes**, and say how long a long one will take before starting it.

## The response cache

Every model call is answered once and saved, found again by the request and the model (ADR 0081, ADR 0131).

- **Never clear the cache before tests, evals or live runs.** The same input to the same model must be a hit.
- **A miss caused by a value the call does not need is a fault** to fix: a timestamp, a run id. Where a call needs a date, it gets one no finer than it needs.
- **A call answered from the cache is marked**, and says nothing about the model's speed. A first run is timed on a fresh data folder only when the product owner asks.
- **`harness eval` asks the roles it measures again** (below), so its samples are real while every other call is a hit.

## Measure on the setup people run

- **The build and settings a person runs**: the embedding model loaded, System One on, the chat model and System One on their model hosts as served ([Models and hosts](Models-and-Hosts)), and the modules the project would pick up. Check that the run says so before trusting a score.
- **When a scratch run differs from the app, fix the run or the code's default, never the claim.**
- **A missing model is offered for download**, never worked around with a weaker one.
- **Local models only.** Every eval runs on open-weights models on the person's hosts, and real documents never enter a repository.

## Evaluation by kind of task

| Kind ([Task kinds](Task-Kinds)) | Measured by | State |
|---|---|---|
| Answer, Research, Fill a response | Supported claims against an answer key | Built, in `harness eval` |
| Draft, Edit, Transform | The file changed as asked and nothing else did; it opens cleanly; what the person kept | Not built, `assumption` |
| Organise files | The folder changed as asked and nothing else did; what the person kept | Not built, `assumption` |
| Chat | No measure decided | Open |

## `harness eval`

The eval command of the headless `harness`. It spends real tokens on real local models, so it is never part of the gate.

### Answer keys

- **A key is a Markdown file**, `*.key.md`: a `## Question`; an `## Expected answer`; `## Supporting quotes`, a table of each line of the answer with the file and the verbatim quote that bears it out; optionally `## Trap phrases` (false premises a good answer must not repeat); a `## Project` naming the mapped project.
- **A document key** adds `## Requirements`, each in the asker's own words with its quote and any word limit, and may give a `## Task`: fill a response form, revise a clause as a tracked change, or build a deck. The task's file is checked to fit before anything is asked.
- **A set is a folder of keys.** `harness eval --set <folder>` runs every task, with a summary for each and one for the set; `--key <file>` runs one. `--response <file.docx>` scores a Word file already written, asking nothing.
- **Public samples**: `samples/demo-folder.key.md`, and the sets `samples/research-set`, `samples/document-set` and `samples/scoreboard`, all made up, so anyone can run them. A test loads every public key as `harness eval` does.
- **A key marks itself.** `public: true` marks a sample with nothing private in it. A key not so marked is refused inside a git repository, before anything is asked, and results are never kept inside one. A key marked `private: true`, or a Private project, keeps the log to its scores: no question, quote, file, name, claim or figure.
- **Results go to the data folder's `eval-log/`** as JSON.

### Scoring

- **A key item counts only when a supported claim carries it**: a claim that cites a source, and that the support check ran over and did not mark as not stated. A run whose support check did not run credits nothing, and says so.
- **A key's lines are scored five ways**, because citation overlap alone credits a claim that distorts its source and misses a line said from another page: lines covered (a supported claim's citation overlaps the line's quote); lines by meaning (System One judges whether some supported claim makes the line); figures found in a cited passage; figures found anywhere in the folder; and traps hit.
- **A requirement is scored** on whether a claim answers it, cites a source, is supported, and stays within its word limit.
- **Unsupported claims and invented evidence are counted.** Invented evidence must be zero: a figure no passage of the folder holds, or a source the run was never shown.
- **A written file is reopened in the core and read whole**: its text, comments, structure and anchors. Word and PowerPoint are never opened.
- **`--answers <folder>` keeps each run's answer**, outside every repository.
- **Cost and time are reported beside the score**: model calls, tokens, calls answered from the cache, the tokens the chat model was sent in all and to write the answer (by the host's own count; a host that gives none reads "not counted", never zero, S458), the wait to the first word and to done, and the models and hosts each role went to. `harness ask --timing` gives each chat call's prompt by section: the folder, orientation, plan, task, material, the map's links, chosen results, the evidence packet, tool results.

### Three asks and a spread

- **An answer-quality change is judged on three asks**, reported as a spread across them, never as one ask. One ask is a quick probe, and is said to be weak.
- `--runs` defaults to 3. From the second run on, the roles under evaluation (by default the planner, the part reader and the checker; `--fresh` names others) are asked again, passing over their saved replies; every other call is answered from the cache.
- **The noise floor first.** `harness eval --noise` asks each task twice on the same harness and keeps each measure's difference as the task's floor, until its key changes. A difference within the floor is not a result. The floor is kept under the key's folder; where none is stored, the key has changed, or it was measured on other models, the eval says so.
- **Paired runs**: `--pairs N --arm-b <lever=value,...>` asks each task N times as the person's questions run (arm A) and N times with the levers set apart (arm B), in turn. Each task gets each arm's mean and spread, and the difference of the means marked **within** or **beyond** its floor, with what a run cost on each arm. In paired and noise runs every run asks the roles under test again. Each answer says what was switched off for it, and a lever not built yet is refused, saying what it waits on.
- **A weaker model is the more telling signal.** A change that helps only the strongest model has not been shown to help.

### The scoreboard

How near the aim a build stands, in one run (S452, ADR 0146): `harness eval --set samples/scoreboard`, ten
invented tasks over the demo folder, project `Demo`. They are a plain fact, a chain of causes, who decided, a
document that another corrects, a red herring, timing, and a list.

- **The reference is a frontier model's answer**, written once, outside the app, from the folder's documents, with
  the quotes behind each of its sentences. The app never calls a hosted model, and only invented documents are ever
  shown to one. The first references were written by the assistant that develops the app, which also wrote the
  tasks: weaker than a blind run by another model, and to be replaced by one.
- **Nearness** is said two ways: the reference's lines the answer says, checked or not, as System One judges
  their meaning; and the reference's sentences a claim the check confirmed carries, with the traps avoided. The
  first is how near the content is; the second, how much of it the person can rely on. A claim the check left
  open credits nothing, and is counted as a measure of its own, apart from the unsupported claims (S456).
- **The wait** is said twice for every run: to the answer's first word (the first token of the step that writes
  it, a moment before its first readable word, or the moment an answer code wrote was verified) and to done,
  checks included. Both are compared between arms beside model calls and tokens. System One's calls are answered
  from the response cache when a task is asked again on the same data folder, so only a task's first ask there
  shows the wait a new question has.
- **A change is kept or dropped on it**: `--direct off --pairs N --arm-b direct=quick`, or `--arm-b full-check=off`,
  runs the tasks both ways in turn; `--direct` and `--check` set arm A, which otherwise asks as the app does by
  default. One ask a task is a probe; three are a result.

### Levers

Each can be switched for arm B. A lever's default follows its measurement, and every default is still an `assumption` until one is paired live.

| Lever | What it switches |
|---|---|
| `orientation` | The Wiki's index orients the run |
| `summaries` | The project's, folders' and documents' summaries a question starts from |
| `meaning` | Search by meaning beside words |
| `follow-up`, `after-parts` | What an answer, or a reading in parts, found missing is looked for |
| `at-once` | The plan names every lookup and code runs them at once (ADR 0110); off, the model chooses them round by round |
| `material` | What the writer is shown of what the lookups found: `packet`, `fit`, `all`, `rank` or `brief` |
| `route` | System One asked the task's kind: `act`, `shadow` (its choice only recorded) or `off` |
| `rerank`, `read-whole`, `pre-check` | System One reorders search's first passages; chooses documents to read whole, only with the earlier start on; settles each fact it is sure of before the checker |
| `correction-thinking` | The support check's one correction thinks before it writes |
| `passes` | The project's documents read into the graph in one pass or two. They are read the other way once, for all of arm B's runs, then read as set again; after an eval stopped part way, `harness map` puts them back before the next |
| `direct` | A question about a folder that fits one reading is written from all of it at once: `quick`, the default, `thinking` or `off` (S450, S455) |
| `full-check` | The full support check: the chat model also splits a claim into its facts and corrects once. `off`, the default, is the quick check (S451, S456) |
| `links-to-writer` | A plain fact the map answers is written by the chat model from the links that answer it. `off` has code write it, as it does with no chat model (S457) |
| `start-closes-look` | System One's judgement at the start that the Wiki and the map answer also closes the writer's further look, so it is offered no look-ups to name: a fifth of the writing call. `on`, the default since the scoreboard showed the answers no worse (S458, ADR 0150) |
| `write-think` | How the writer thinks: `judged`, the default, not at all where System One judged what was found enough and at low effort elsewhere; `low`, at low effort; `host`, at the host's own effort (S459, ADR 0151) |
| `material-once` | A line of the writer's material the evidence packet repeats, by its handle or its quote, is left out of it, so what was found is sent once. `on`, the default (S460) |
| `chosen-whole` | A folder past one reading is written from the documents System One chooses for the question, each whole, where they fit. `on`, the default (S461) |
| `list-by-item` | A question after several things and the state of each is written item by item, each with its state and source. `on`, the default (S462) |
| `short-scores` | System One scores each document for a question past one reading from its summary's first 600 characters, not the whole summary. `on`, the default (S467, `assumption`) |
| `packet-alone` | Where System One judged what was found enough, the writer is sent the evidence packet alone, not the run's material beside it. `on`, the default (S469, `assumption`) |
| `deep-map` | The project is mapped in depth, every document read by System One and the chat model, as before arc F1; `off`, the default, the fast map of cards, labels, topics, graph and Wiki (ADR 0153). An arm kept before arc F1 reads `on`; an arm's lever wins over a project's own Fast or Deep (ADR 0154) |
| `question-cards` | On the fast map, System One scores up to 40 cards for a question past one reading, not 24, taken in turn from search and the question's words (S482), each led by its document's sentences that share the question's words; only where no document has a summary. `on`, the default (arc F1, `assumption`); an arm kept before reads `off` |
| `lessons` | A review after each delivered run may write one lesson; off by default. A lesson with no step of the run behind it is refused, and one learned beside a document waits for the person ([Asking](Asking#learning)) |

## Making results better

The rules a change to results is held to (ADR 0125, ADR 0130). No baseline of an earlier harness and no contest
between models. Better means nearer [the aim](Goals#the-aim): a better result, a shorter wait, or both, on the
person's own hardware (ADR 0144). How near a frontier model the results stand is read from
[the scoreboard](#the-scoreboard) (ADR 0146).

- **The models are the ones served**, on their hosts, with the embedding model present, as a person runs them.
- **The folders are made up**, each with labels written from its documents before it is mapped, never by the decision model.
- **Each story makes one result better**, judged on the same folders before and after: answers on three asks against
  their keys, links against the labels, and the time a map and an ask take.
- **Fails outright**: an invented span, a call outside policy, a write to the graph that was not allowed, a citation
  that does not hold. Each is fixed before anything else.
- **The decision model is never the only judge of itself.**

One exception to waiting (ADR 0120): work that may not use a cloud model at all is measured when it arrives, on its own material, which stays out of every repository and page.

## Failures

| Failure | What happens |
|---|---|
| A gate step fails | The gate stops and names the step and the failing check |
| A tool the gate needs is missing | The gate says which, and how to install it |
| A key not marked public inside a git repository | Refused before anything is asked, naming the key |
| A key's quote or file is not in the project's folder | Refused when the key is loaded, naming the row and why |
| A run whose support check did not run | It credits nothing, and the run and the summary say so |
