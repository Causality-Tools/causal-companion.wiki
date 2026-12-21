Causal Companion runs local open-weights models only, on hardware the person controls. This page covers the
two models on model hosts (the decision model and the chat model), what to run them on, how hosts join one pool, how models are
measured and routed, the response cache, and the embedding model that runs inside the app.

## Two models, two jobs

| Model | Tier | What it does |
|---|---|---|
| **Decider v1.3**, 27B (Perplexity, Apache-2.0) | System One | Every bounded decision: yes or no, a probability, a label, a choice among listed items, the exact words that answer. It writes nothing ([System One first](System-One-First)) |
| **Qwen 4** | The chat model | Open-ended work: reading documents into things and links, summaries, plans, writing, the hard cases handed up |
| **Qwen3-Embedding 0.6B** (Apache-2.0) | In the app | Passages and questions as vectors, for search by meaning ([below](#the-embedding-model-in-the-app)) |

- **The code names no chat model.** It asks for a role and routes it to a measured model in the pool. Qwen 4
  is the model the team serves for every chat role (ADR 0130).
- **Only listed decision models fill a decision role**: those in `crates/models/decision-models.json`, each with
  its maker and licence. `pplx-decider-flash`, a smaller Decider, is the named fallback where no host serves
  Decider v1.3; a step it answered says so.
- **No hosted model API, in any build** (ADR 0043). No model is pulled or served without a clear licence, read
  first, and the person's yes.

## What to run it on

**The app and the model hosts are two separate things.** Causal Companion is the harness: the app and the `harness`
command, on the person's own desktop. A model host is a server the person runs, which the app only calls.

- **The app is being tested on Mac and Windows desktops** (ADR 0139), built from source. Windows has no sandbox, keychain
  or installer of its own yet ([Packaging](Architecture#packaging-and-updates)).
- **The models run, for now, on two NVIDIA DGX Sparks with 128 GB of memory each** (ADR 0138): one serves the decision
  model, the other the chat model.

| Host | Serves | With | GPU memory in use, one reading |
|---|---|---|---|
| First | Decider v1.3, in 8-bit | A decision service of its own | About 34 GiB |
| Second | Qwen 4 (`Qwen/Qwen4-35B-A3B-FP8`) | SGLang | About 55 GiB |

- **The only model hosts tested are two DGX Sparks.** Both models on one machine is untried.
- **How long work takes there**, one run with the app on a Mac on 16 December 2026 with no embedding model loaded: a first map of the public
  sample, 13 short invented documents, took 4 minutes 49 seconds, and one question about it 4 minutes 32 seconds,
  the checking of its 13 claims included. A later map reads only what changed.
- **Those times need our decision service**, which answers eight requests at once and is in the code repository, in
  `services/decider` (ADR 0140), with how to build and run it. A Decider served through Ollama has no Locate, and nobody has timed a map with one.
- **8-bit costs little**: on sixteen invented test documents System One finds 148 of 194 causes in 8-bit and 150 in
  16-bit, and none that the documents deny. The method was tuned on those documents, so this is not a measure of unseen ones.
- **Not tested**: real folders, long documents, and causes joined across many documents.

## Model hosts

A model host is a server the person runs: **Ollama**, **SGLang** or **vLLM**, on this computer, on a machine on
their own network or tailnet, or on a host reached over HTTPS. A host is an address, not an add-on: the person installs the server and gives the app its
address, in Settings › Models or with `harness host add`. **In the window it is one step** (S423): the address, the
key where it has one (pasted, or read from a file the person picks), and whether it is trusted with Private
projects. It goes on when the page is closed. Remove takes a host, its key and its measurements out of the app and
leaves the models on it alone.

When a host is added, the app:

1. **Checks what serves there** (Ollama, SGLang or vLLM) and its version, and refuses an address that is not a
   host and port, or a server too old. A model Ollama serves from its own cloud is never used (told by its
   name, `assumption`).
2. **Lists its models**, with sizes and digests. An SGLang or vLLM server serves the one model it was started with.
3. **Asks once about plain HTTP** outside a private network, and says why: the traffic is not encrypted.
4. **Takes the server's API key**, when it has one. The key is kept in the encrypted person file and sent only
   to that host. It never shows in the window, the command's output, the outbound log or an error.
5. **Allows that exact host and port** at the egress gateway, which refuses every other private address.
6. **Measures its models** ([below](#one-pool-measured-and-routed)).

More on hosts:

- **Trust for Private.** A Private project's material goes only to this computer and to hosts the person marks
  trusted for Private (`harness host trust`). A host on this computer is trusted when added; every other host starts
  untrusted ([Privacy and security](Privacy-and-Security)).
- **Pulling a model** happens only on an Ollama host, only on the person's yes, with the model's name, size and
  licence shown first. SGLang and vLLM models are set up on the host itself.
- **The app can join the person's Tailscale network itself** (ADR 0068), so a host there is reached by name
  without the Tailscale app running.
- **No guided first model yet.** A new person installs a host and a model themselves; a guided path is
  Proposed ([Backlog](Backlog)).

## One pool, measured and routed

Every host joins one pool, and every model is measured on its host, never trusted from its card (ADR 0053).

| Measure | Used for |
|---|---|
| **Thinking**, and the effort levels its server takes | Whether thinking is on, by role |
| **Speed**: time to the first token, then tokens a second | Which role it can serve, and every time estimate |
| **Structured outputs**: the harness's own schemas, filled from short passages | Whether its answers keep their meaning under a schema |
| **Tool calls**: one call with one tool offered, on an Ollama host that declares tools; other servers are not measured, and no step uses them there | Whether it calls tools natively |
| **Context**: what the server declares, held at 32,768 tokens until usable context is measured at depth (`assumption`) | The most it is asked to read at once; past it, reading is in parts |
| **Parallel slots**: calls at once, at rising levels, while each level still gains | How many calls the host is given at once |
| **Writing**: a short passage rewritten as a three-paragraph report, measured last | Whether it may draft documents (the drafter role) |

The harness asks for a **role**, never a model by name:

| Role | What it does |
|---|---|
| Planner and answerer | Plans a turn where a plan is needed, and writes the answer |
| Part reader | Reads one part of a large reading, many at once |
| Extractor | Reads a document's parts into things and links, each with its quote |
| Summariser | Compacts a long chat history |
| Checker | Splits claims into facts and judges each ([Cited answers](Cited-Answers)) |
| Drafter | Writes and rewrites prose for drafts, edits and transformations; with none set, the planner writes |

How a call is routed:

- **A pin wins** while its host is allowed for the material (`harness host pin`).
- **Independent work is spread** across every allowed host with a fitting model, up to each host's measured
  slots: the parts of one reading, a map's close reading, documents' summaries.
- **A chat stays on its host** while it answers, so the host's prompt cache is reused.
- **No fitting model stops the task before it starts**, naming what would fit. Nothing runs on an unmeasured
  stand-in.
- **A host that stops answering** hands the role to the next fitting host for the rest of the run, and the step
  says so.
- **The context is set on every call**, and nothing a model reads is ever cut: text too long for a model is read
  in parts or goes to a model that reads more.

How a host is called (`crates/models`):

- **Ollama's own API to Ollama**, and the OpenAI-compatible API to SGLang and vLLM.
- **Every typed step is a structured output**: it sends its JSON Schema, and the answer is checked again. A
  malformed answer is asked once more with the validator's words.
- **Thinking effort** on SGLang and vLLM is low, medium, high or xhigh, medium unless the person sets another.
- **Every reply has a cap**, thinking included: what the context leaves, between 1,024 and 8,192 tokens
  (`assumption`). A reply that reaches it unfinished is asked once more without thinking.
- **A structured reply that runs on in blank space is ended by code** (S454), on SGLang and vLLM: a model held
  to a schema may write its answer and then only spaces and new lines until its cap, minutes on a busy host.
  After 24 such pieces in a row (`assumption`) the app stops reading, which stops the host writing, closes
  what was written and takes it as the answer; what closing cannot make an answer of is a reply cut at its cap.
- **Only the `models` crate talks to a host**, and only through the egress gateway; every call is in the
  outbound log ([Architecture](Architecture)).

## System One on a model host

The decision model runs on a model host, never inside the app (ADR 0125). It is served beside the chat model,
on the same kind of hosts, in one of two ways behind one interface:

- **`/v1/systemone`**, on Ollama or on a decision server that names its model in the request;
- **`/v1/decisions`**, a decision service of its own, serving one model.

Which a host speaks is found by a probe when the host is added or measured, and kept in its capability record
with the model's digest, runtime, quantisation, whether it serves Locate and the limits tested. No ordinary
start probes a host.

**Check models**, in Settings › Models, asks each job's model on its host for real and says in a line each what
answered, for Shared projects and for Private ones (S424). **`harness host check`** gives the same in full: it
checks each role's model on its host, never from the cache and with no timing (S400,
the inversion's test F01). Roles are routed as a new project's are. The decision model and its fallback are
asked a choice, a yes or no and a score on made-up text; Locate is asked over text with accents, an emoji and
Han characters, and passes only when its span lands on the right characters; each chat model is asked for one
short generation, once however many roles share it. Each line names the model's identity, the interface asked
and whether its key was accepted. A host not answering, a key refused, a model not served, an ability not
served, a reply that fails the decision interface's checks and an empty generation are each a named failure,
never a turn to the chat model, and the command exits 1.

- **Three decision roles**: the decision model, its fallback, and Locate. A pin wins, then the list's order. The
  pin is set with `harness host pin decision|decision-fallback|locate <host> <model>`, only to a decision model
  the app lists, or under that model's "Pin roles" on the Hosts screen (S420). A chat role is pinned the same way.
  No chat role falls to a decision model, and no decision role to a chat model.
- **Locate** is served only where the host serves it; Ollama's endpoint does not. Elsewhere a reading's own span
  stands in, checked against the source.
- **One queue a host** for the whole app (`crates/models/src/lanes.rs`): eight requests out at once, and those
  that wait do so in two lanes. A person's question goes first; one of a map's requests goes after every four
  of a person's, so mapping is never starved (both `assumption`). A request given up by Stop or a deadline
  leaves the queue and is never sent.
- **A decision service of its own is sent as many requests at once as it says it takes** (`at_once` at its
  health address, eight at most), and two where it answers without saying (`assumption`). The first request
  asks, waiting 5 seconds at most; the rest go on meanwhile. Where the ask fails, eight stands and it is asked
  again after 30 seconds. One that reads the requests waiting together in one pass over its model gains by it.
- **One refused as busy** is sent again after a short wait, four times at most, and the queue sends one fewer at
  once; it sends one more again after each 5 seconds with no refusal (`assumption`). A request that finds the
  queue full, with no place taken or given back for three minutes, gives up and says the queue is jammed, beside
  the answer, never a hang.
- **After three requests in a row with no answer**, a model is not asked for 30 seconds, so requests fail at
  once; then one is let through, and an answer clears the record (both `assumption`).
- **A decision goes on a kept connection**, spared a name lookup and a connect: one is kept 3 seconds idle, under
  the 5 after which SGLang's and vLLM's servers close it. So does every other short model call answered whole. One
  the host closes or resets before answering is sent once more, on a connection opened for it (`assumption`). A
  streamed chat always opens its own, since it is never sent twice.
- **A decision model must be on a host trusted with the project's level.** Otherwise each use takes its slower
  path and says why.

## The response cache

Every call to a host is answered once: chat turns, structured steps and System One's decisions (ADR 0081). The
rule: the same input to the same model gets the same answer from the cache.

- **The key is what the model is sent and which model answers, and nothing else** (ADR 0131): the request as
  sent (messages, tools, schema, sampling, thinking), the model with its digest where the host gives one and its
  quantisation, the kind of call, and the cache's version. Never the host, the project or the step. The model
  that finds spans is keyed with its precision too (S397).
- **A model with no digest is known by its name** (`assumption`). OpenAI-compatible hosts give none, so a new
  build served under the same name must be given a new name.
- **A reply kept under the older key still answers**, and is kept again under the new key with its age.
- **A saved vector's key tells a question from a passage** (S397): an embedding model may embed the two
  differently. A question's vector is kept for its ask only, not between questions.
- **Shared unless Private** (ADR 0082). A call whose context holds nothing Private is kept in the shared cache,
  an encrypted file of its own, with the projects that made or used each entry. A Private project's replies
  stay in its own file and go with it; it may reuse a shared reply and never writes one.
- **Kept 60 days** by default, up to 365 (`harness cache life`), and cleared in Settings or with
  `harness cache clear`, for all or one project.
- **Only a complete reply is kept**: never an error, a reply cut at its cap, or a cancelled call. A structured
  answer is kept only once it fits its schema.
- **Asked every time**: the calls that measure a host, and in `harness eval` the roles under test from its
  second run, the one deliberate miss.
- **Every miss says why** (S394): first asked, re-sampled by an eval, past its life, its last reply not kept,
  its saved reply gone, or which part of its key changed since the same step last asked about the same
  passage, pair, page or message. Each step's last call about each thing is kept as hashes only, and
  `--json` gives each call's step and cause, never its text (`crates/models/src/cache/miss.rs`).
- **Counted**: `harness map`, `ask`, `fill` and `eval` end by saying how many calls went to a host and how many
  the cache answered.
- **A prompt that changes for no reason is a fault**: it turns a hit into a miss. A cause such as a timestamp in
  a prompt is taken out.

## The embedding model, in the app

One small model runs inside the app, so text is compared by meaning with no server.

- **Qwen3-Embedding 0.6B**, run by ONNX Runtime on the CPU in fp32. It is the one embedding model the app offers.
- **Downloaded only on the person's yes**, from the official registry through the egress gateway, its size and
  licence shown first, and checked by SHA-256 before first use. Until it is there, search is by words alone.
- **It runs in a model worker**: the app's own binary in model mode, sandboxed with no network, so a crash in
  native inference code never takes the app down. The worker loads the model on first use and exits after
  five idle minutes. A crash fails the request it was working on; a second within a minute turns in-app
  models off for the session, and the window says so.
- **Vectors are cached** by the passage's text and the model, like replies, so a folder mapped twice is not
  embedded twice. Every vector is kept with the model that made it.
