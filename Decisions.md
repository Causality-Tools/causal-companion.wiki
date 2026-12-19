The architecture decisions in force, by area and number, then those still open. An ADR records one decision that is hard to reverse or not obvious; code and commits cite its number.

## How to read this

- **ADR 0043 onward set the current direction.** ADR 0100 to 0109 set what the product is and ADR 0144 its aim; ADR 0125 sets how it works: code first, then System One, then the chat model, made binding as an inversion by the directive of 14 December 2026.
- **ADR 0001 to 0042 come from the earlier design this product grew out of.** Those still true are listed here; where one names a detail of that design (Node, a hosted provider), the later ADR wins.
- **Superseded ADRs are left out.** An ADR's line says what it supersedes or amends; where two disagree, the later wins.
- **Every ADR is open to review.** A change lands as a new ADR; the old one is never edited to say something new.

## Models and System One

- **ADR 0023 · Prompt order and a response cache.** Prompts keep a fixed order so that what repeats is cached, and repeated calls are answered from a response cache. Amended by 0081: every call is cached, not pipeline calls only.
- **ADR 0043 · Local open-weights models only.** In every build the app runs local open-weights models only: it never calls a hosted model and has no cloud fallback. Supersedes 0029 and 0031.
- **ADR 0045 · Where the models run.** The chat model runs on a model host (Ollama, or an OpenAI-compatible server by ADR 0064); embeddings run inside the app; System One runs on a model host (ADR 0125, 0129). Amends 0030.
- **ADR 0053 · Models are measured, not trusted.** All hosts form one pool; each model's abilities and parallel slots are measured on connect, and roles are routed by the measurements. Amended by 0064.
- **ADR 0054 · Every typed step is a structured output.** A typed step asks for a structured reply, and System One triages, routes and pre-checks. Amended by 0101 (the verifier runs on a checked delivery) and 0125 (a decision acts on a provisional line, calibrated at the end).
- **ADR 0055 · In-app models run in a model worker.** The embedding model runs in a separate model worker on ONNX Runtime. The decision model runs on a host instead (ADR 0125), and the spike for one inside the worker is parked. Amends 0044.
- **ADR 0062 · Qwen3-Embedding-0.6B is the default embedding model**, its precision chosen by measurement. Amended by 0066.
- **ADR 0064 · Parts run side by side; OpenAI-compatible servers join Ollama.** Parts of a reading run in parallel up to each host's measured slots, and SGLang and vLLM servers are a host kind beside Ollama. Amends 0045 and 0053.
- **ADR 0066 · Embeddings run in fp32 on the CPU**, from Qdrant's export of Qwen3-Embedding-0.6B; Core ML measured slower or refused. Amends 0062.
- **ADR 0081 · Every model call is answered once from a response cache**, kept 60 days by default and clearable; an evaluation re-samples only the roles it tests. Amends 0023; amended by 0082 and 0131.
- **ADR 0082 · Saved replies are shared across projects, except a Private project's.** Saved replies and embeddings sit in their own encrypted file, each entry knowing the projects that used it; a Private project keeps its own in its file. Amends 0081.
- **ADR 0086 · The model is told its budget once, in fixed words, and warned once near its end.** The time never goes into a prompt, so a run replays from the response cache.
- **ADR 0125 · System One first.** Each step goes to the lowest tier that can do it: code; else System One (Decider v1.3, 27B) for every bounded decision; else the chat model for open-ended work and prose. A decision model only chooses among what code offers, acts on a provisional line with "unknown" as an answer, and is calibrated at the end; new weights wait behind the product owner's gate; no cloud fallback. Supersedes 0069; amends 0045, 0054, 0055 and 0109; amended by 0129, 0130 and the directive v2.3.
- **ADR 0129 · Decider v1.3 is served on the chat model's hosts**, with first claim on them. The app runs on the person's computer, sets decision and chat roles independently, and never starts, stops or changes what a host serves. A decision service that stops answering pauses the step; it is never replaced unseen by the chat model. Amends 0125.
- **ADR 0130 · System One first's last arc makes the results better from where they stand.** It measures on made-up folders with the models served (Decider v1.3 and Qwen 4), keeps a change when the same folders read better, and compares nothing older. Amends 0125.
- **ADR 0131 · A saved reply is found by the request and the model alone**: the request as sent, the model with its digest and quantisation, the kind of call and the cache's version. Amends 0081.
- **The System One first directive, v2.3 (14 December 2026) · An inversion, not an addition.** System Zero (code) executes, System One directs, the causal graph remembers, System Two (the chat model) invents only where its capability is needed. Its eight rules are on [System One first](System-One-First#the-rules-the-work-follows). Judged by functional path tests (F01 to F20), with benchmarks after. Amends 0125 and 0126; where an earlier wording disagrees, the directive wins ([The inversion](The-Inversion)).
- **ADR 0145 · The inversion's rule yields to the aim** (the product owner, 19 December 2026): the chat model may do what code or System One could wherever a measure shows a better or a quicker result. First case: a folder that fits one reading is written from at once (S450). Amends 0125 and the directive v2.3.
- **ADR 0146 · Nearness to the frontier is measured against a frontier model's answers**, made once, outside the app, on invented tasks (the product owner, 19 December 2026); the app never calls one. Amends 0130; extends 0120.
- **ADR 0135 · An unsure route asks System One again before the planner** (the product owner, 15 December 2026): where System One is not sure enough of a task's kind, it is asked once more, a narrower choice between the kind given and its own leading kind; only if it is still unsure does the planner choose, with that reason.

- **ADR 0138 · Built, for now, for two model hosts of 128 GB each** (the product owner, 16 December 2026): one serves Decider v1.3, in 8-bit, and the other the chat model ([What to run it on](Models-and-Hosts#what-to-run-it-on)). Two DGX Sparks are the only model hosts tested. Amends 0129, where both shared a host; amended by 0139.
- **ADR 0139 · The app is for Mac and Windows desktops; the models run on DGX Sparks** (the product owner, 16 December 2026). The two hosts of 0138 are two NVIDIA DGX Sparks: a Mac or a Windows computer runs the app, never the pair of models. The app is being tested on both. The Windows sandbox, keychain and package come next, with Linux after (`assumption`). Amends 0138 and 0047.
- **ADR 0140 · Our decision service is published in the code repository**, as `services/decider` (the product owner, 16 December 2026): it and the app share one request format and change together. It can move to a repository of its own if others come to use it alone.

## Knowledge and the map

- **ADR 0003 · A base ontology with module overlays.** The core owns ten base types (document, person, organisation, event, claim, amount, date, issue, task, place), each under a fixed apex type; modules add namespaced overlays. Amended by 0127.
- **ADR 0012 · Document types are a table**, copied into each project from the person's own library. A type carries no level of its own (ADR 0090).
- **ADR 0016 · Three graph layers.** A reference layer (a module's vocabulary), a practice layer kept per person and local, and each project's own graph. Amended by 0052 (Shared projects feed the person-wide layer) and 0059 (promotion in closed form, measured).
- **ADR 0052 · The store is SQLite**: one encrypted file per project and one for the person. Learning travels between projects; facts only from Shared projects. Supersedes 0039; amends 0016; amended by 0059 and 0083.
- **ADR 0063 · Mapping runs end to end on its own**, with no yes to wait for. Amended by 0101 (work can start before anything is mapped) and 0126 (a folder is read by priority, with deferred work).
- **ADR 0065 · System One reads each part before extraction.** That read is now the reader's skim (ADR 0126): it orders and defers, and a part not read closely stays searchable.
- **ADR 0067 · Folders are summarised bottom up** from their documents' summaries, and a question reads them first. Amends 0061; amended by 0141.
- **ADR 0071 · A summary sentence is shown with its passage's words**, and a summary's length follows its document's. Amends 0061.
- **ADR 0073 · The graph forgets what a new reading of a document replaces.**
- **ADR 0074 · An organisation's own knowledge is a module overlay**, and each link type joins only what it means. Amended by 0114.
- **ADR 0083 · A project draws on the person's other projects**, read live, one level deep, never mapped again; every project is Shared unless marked Private. Amends 0052; amended by 0085 and 0114.
- **ADR 0105 · The Wiki is written by the person and the agent.** It holds what is known and how work is done; a page the app writes never grounds a checked claim. Amends 0051; amended by 0121 and 0123.
- **ADR 0114 · The organisation's folder is chosen once** in Settings, and every project draws on it as the organisation's own knowledge; a project's settings switch no module. Amends 0074 and 0083.
- **ADR 0121 · The Wiki is a folder of Markdown files**, the truth; the project's file keeps only an index of it, rebuilt at any time. Amends 0105; amended by 0122.
- **ADR 0122 · The Wiki is the folder named `wiki` in the Working Folder**, started with every project; one already there is taken over; a link named `wiki` is another source, followed one level. Amends 0121.
- **ADR 0123 · A page the person wrote in the Wiki's folder is evidence**: mapped and cited like any document. A page the app writes never is, and `Backups` folders are never mapped. Amends 0105.
- **ADR 0126 · A folder is read in levels, by priority**: structure (code indexes everything), skim (System One), focus (System One with code) and deep (the chat model). The skim orders and defers and sets nothing aside for good; coverage has floors; a span comes only from the source's own text. Amends 0063 and 0065; amended by the directive v2.3 and 0143.
- **ADR 0127 · Relation categories grow with the folder**: proposed by the chat model, checked in code, versioned per project. A link is a proposal before it is committed, and cause is never inferred along a path. Amends 0003.
- **ADR 0137 · System One finds the causes by itself** (the product owner, 15 December 2026): code cuts a document into statements, and System One is asked of each what came of it, then how the text puts it. The chat model plays no part in finding a cause. A claimed, possible or denied cause is a proposal for the person. Amends 0126.
- **ADR 0143 · A question may send put-off passages through the map's own steps** (the product owner, 19 December 2026). What it finds is kept under the map's rules, a cause still a proposal; an ask writes the graph no other way. Amends 0126.

## Answers and runs

- **ADR 0006 · The Harness is the chat engine**: multi-turn and streamed, with the citation contract on every turn of a checked kind. Amended by 0046 (the Harness is the agent loop) and 0101; its reading strategy is replaced by 0061, 0089, 0091 and 0110.
- **ADR 0018 · Web search uses engines with an API by default**; scraped engines are off. Amended by 0106.
- **ADR 0021 · The model plans each turn and asks the person only past a line**, on a plan card; the plan states time and tokens, never money.
- **ADR 0024 · A typed user profile** of how the person likes work done, written only from the person's own words, with undo.
- **ADR 0056 · The agent's own steps are a work graph**, with a reason on every edge.
- **ADR 0059 · Learning is measured and promoted in closed form.** Two measured loops; promotion only from projects not marked Private; lessons quarantined beside untrusted text; every gate in the person's settings. Supersedes 0007; amends 0052; amended by 0101.
- **ADR 0061 · A question reads the documents' summaries, then what retrieval picks.** Amended by 0067, 0070 to 0072, 0075, 0091 and 0141; its escalation to the whole material is superseded by 0089.
- **ADR 0070 · A question reads whole the documents System One chooses for it**, before the passages search finds. Amends 0067; parked by 0141.
- **ADR 0072 · A claim its sources do not state is corrected once, then marked.** Amends 0061; amended by 0142.
- **ADR 0075 · A question reads whole up to three documents, within two readings.** Amends 0070; parked by 0141.
- **ADR 0076 · A fact not stated is looked for in its claim's documents first**, before it is corrected. Amends 0072.
- **ADR 0089 · An answer's gaps are followed up with the read tools**, not by reading the whole material; an absence is stated only after it has looked. Supersedes 0061's escalation; amended by 0110.
- **ADR 0091 · Targeted reading and its recall gate are retired**; what a question misses is measured, not gated. Amends 0061.
- **ADR 0093 · A research task's method comes from the pinned core** until the harness tree's texts reach prompts (S188); its contract stays pinned, and its method then moves to the research skill.
- **ADR 0101 · Rules bind by kind of task.** Answers, research and filled responses are source-checked; drafts, edits, transformations, file work and chat are not, and say "Not source-checked". Work can start before anything is mapped. Amends 0006, 0046, 0054, 0059, 0063 and 0085; amended by 0144.
- **ADR 0106 · Browser work is research for now**, switched on in the window; operating a browser waits for a spike (S230). Amends 0005 and 0018.
- **ADR 0133 · With no chat model, a run quotes its sources** (S411, 15 December 2026): with System One on, a run starts with no chat model; what code and System One can answer is answered, and prose nobody can write is the passages found, in their sources' own words, with a caveat that no model wrote or chose them. A plan nobody can write ends the run saying why.
- **ADR 0134 · A "why" the map states a cause for is answered from the map** (S412, 15 December 2026): only from its stated causal links, each given as its source states it, never as a cause the app established. Reverses the quick answer's rule that a "why" never takes the map's path (S378).
- **ADR 0110 · A run analyses the task once, looks everything up at once in code, and writes once**; one more pass only for a named gap, and a task that needs no lookup makes none. Amends 0089; amended by 0136.
- **ADR 0136 · System One judges what was found before any writing** (S415, S416, 15 December 2026): short, code offers what the findings name, System One takes, and it judges again, for at most three rounds; a plan the chat model wrote returns to the same judgement. Where System One answered it, the writer writes once and the further look after writing is parked behind its lever; where it failed, the further look stays. Amends 0110; amended by 0141.
- **ADR 0141 · A question is answered from the Wiki and the map first, then from search's passages, and only then by looking further** (S431 to S434, S436, the product owner, 16 December 2026). System One judges at each step whether it is enough; only a sure yes stops. Claims cite the passages behind the Wiki's words. Amends 0061, 0067 and 0136; parks 0070 and 0075.
- **ADR 0142 · System One also clears a fact it is sure is stated** (S435; the product owner, 19 December 2026). The fact is judged with its claim; the chat model judges what is left. Amends 0072; amended by 0147.
- **ADR 0147 · By default code checks the citations and System One the facts** (S451; the product owner, 19 December 2026); the chat model's fact-by-fact check and its correction run only when asked for. Amends 0072, 0101 and 0142; amended by 0148.
- **ADR 0148 · By default the chat model judges only a fact System One leaves open, and corrects nothing** (S456; the product owner, 19 December 2026). A claim whose check could not be finished is open: never stated, never a failed check. Amends 0147.
- **ADR 0149 · Where a chat model is set up it writes every answer, from as little as answers it** (S457; the product owner, 19 December 2026). A plain fact or a stated cause the map answers is written by the chat model from the links System One judged to answer it and their quotes, nothing else; code writes it only with no chat model, or behind a lever left off. What each path sends the chat model is measured and kept small (S458). Amends 0125 and 0133 under 0145.
- **ADR 0150 · System One's start judgement closes the writer's further look** (S458; 19 December 2026, for the product owner to confirm). Where System One judges at the start that the Wiki and the map answer, the writing is offered no look-ups to name: on the scoreboard, three asks a task, the writing call was 1,307 tokens smaller wherever it judged so, and the answers said no fewer key lines (21.3 of 30 against 19.7). A lever, `start-closes-look`. Amends 0089.

## The product, the app and documents

- **ADR 0001 · Entirely local**: the product has no server of its own.
- **ADR 0002 · One module manifest**, read by serde. Of its three runtime tiers only data-only modules are in force: tier B (a Rust crate) and tier X (a sandboxed add-on server) are parked by 0107. Amended by 0044 and 0107.
- **ADR 0004 · Personas become angles**, which shape chat and never add types. Angles are parked by 0107; S235 moves them behind a switch.
- **ADR 0005 · Installed but inert counts as never removed**: a slot the app cannot run yet stays, shown as available later. Amended by 0106.
- **ADR 0020 · Light is the base theme**, with dark as a manual toggle.
- **ADR 0034 · One skills loader**: skills are copied in, never live-linked. Amended by 0104: a skill is written know-how, its scripts not run.
- **ADR 0035 · The progressive catalogue.** Fixed meta-tools (`search_extensions`, `inspect`, `call`) are always present; discovery switches on past 5% of the model's context, and found definitions go after the cache breakpoint.
- **ADR 0038 · Chats are stored as chats and turns, with branches.**
- **ADR 0041 · Every attach point is a typed port** with a contract, a build-one page and a validator. Amended by 0107: four attach points, skill and add-on server first.
- **ADR 0042 · Nothing fails silently, and passes show too.** Every failure is said in plain words, with what it means and what to do, from the one error catalogue.
- **ADR 0044 · All logic in Rust, in one Tauri app**; the window is logic-free React. Supersedes 0015, 0017, 0022, 0026 and 0032; amended by 0080 and 0117.
- **ADR 0046 · A general agent, proven first on research and office documents.** Amends 0006; amended by 0100, 0101 and 0102.
- **ADR 0047 · macOS first, then Linux, then Windows.** Supersedes 0008; its order amended by 0139.
- **ADR 0050 · A headless `harness` command** built on the same crates as the app, on the same computer only. Amends 0044; amended by 0078.
- **ADR 0051 · The graph has a 2D and a 3D view, and the Wiki a page view.** Amends 0019; amended by 0105 and 0115.
- **ADR 0079 · Office files in Rust, with citation anchors.** Word and PowerPoint are written in Rust; Word is edited in the app on eigenpal's open core; decks are previewed; PDF goes through Typst, which is not yet in the app (S091). Supersedes 0058; amended by 0085, 0087, 0094 and 0104.
- **ADR 0080 · The Word editor's pictures on and its HarfBuzz shaping off by default**, each a setting the core applies to the window's content policy. Amends 0044 and 0079; amended by 0087 and 0117.
- **ADR 0084 · The window is document-first**: the open file at the centre, the project pane on the left, the Companion pane on the right; folders and files chosen in the system's dialog. Supersedes 0019; amended by 0103, 0111 and 0116.
- **ADR 0085 · A Working Folder and a Working Document.** A project has several folders, one of them the Working Folder; the Working Document is saved into itself and never cited. Amends 0079 and 0083; amended by 0101 and 0103.
- **ADR 0087 · Word is edited in our own fork of eigenpal's open core** (Apache-2.0, built with Node); the app never drives Word, and opening a file in Word stays the person's choice. Amends 0079 and 0080; amended by 0118.
- **ADR 0094 · Tracked changes are reviewed in the app**, in the fork's own review module and margin; the person's edits are tracked as "You" while a change is pending, and anyone's change can be decided. Amends 0079 and 0087.
- **ADR 0097 · Scans are not read** until a reader of our own renders their pages; "Read with a model" stays specified. Supersedes 0092; amended by 0098.
- **ADR 0098 · The OCR code is kept behind the cargo feature `ocr`, left off**: the default build reads no scans. Amends 0097.
- **ADR 0100 · The product is a sovereign local office harness**: documents, spreadsheets, presentations, PDFs, folders and web research on local models, made stronger by the graph and the Wiki. Tenders are its first example. It is not for coding. Amends 0046; amended by 0144.
- **ADR 0102 · Coding is parked behind a feature left off**: the command tool, the proof of a change, repositories and coding tasks; the file tools and the sandbox stay. The move behind the `coding` feature is S213, not yet built. Amends 0046.
- **ADR 0103 · The centre opens any file in the Working Folder, one at a time**: Word in the editor, other kinds as previews. The Companion works on the open file, its changes to Word tracked by default, with one backup at its first change. Amends 0084 and 0085; amended by 0108.
- **ADR 0104 · Office files are made and changed by native typed tools in Rust** (Word, workbooks, decks, PDFs). A skill is written know-how, its scripts never run; skills ship in the box. Amends 0034 and 0079.
- **ADR 0107 · Angles and the code-carrying module tiers are parked**; skills and add-on servers lead; data-only modules and document types stay. Amends 0002, 0004 and 0041.
- **ADR 0111 · The app keeps to its one window**: every ask, a deletion among them, is a takeover in it that waits to be answered; Settings is a page of it, opened from a cog. Amends 0033, 0084 and 0108; amended by 0116.
- **ADR 0113 · A project's settings hold only what is its own**; the harness's settings, the extraction budget and saved replies are the app's alone.
- **ADR 0115 · The graph opens in 3D and is seen growing**, on a stage that follows the theme, as a map stores each thing and link from an ordered record the core keeps. Amends 0051; amended by 0117.
- **ADR 0116 · A first map takes over the window** with the build view; a map names what it is doing; the Wiki is written page by page, each finished page revealed at reading pace. Amends 0084 and 0111.
- **ADR 0118 · The Word editor's source lives in the app's repository**, with its history, not as a submodule. Amends 0087.
- **ADR 0144 · The aim is near frontier levels of intelligence and speed with sovereign AI** (the product owner, 19 December 2026). The earlier product was about evidence-backed answers; this one puts intelligence and speed on the person's own hardware first. System One first, the graph, the Wiki and source-checking are means to it. Source-checking may be relaxed a little for it, each change by a later ADR; until then 0101 stands. Amends 0100 and 0101.

## Privacy, safety and security

- **ADR 0009 · Sensitivity is enforced at two chokepoints**: the model-host port and the egress gateway. Amended by 0057 (for local models) and 0090 (set per project only).
- **ADR 0010 · One egress gateway carries every outbound call**, logged, under one of three egress modes. Amended by 0057.
- **ADR 0011 · Approvals are signed, single-use records that fail closed.** Amended by 0108: one approval may cover a task's listed changes to files.
- **ADR 0013 · The app encrypts its data directory**, with a data key wrapped by the keychain or the hardware. Amended by 0044 and 0052 (a key per file, unwrapped in process), 0078 (the recovery code a backup) and 0095.
- **ADR 0027 · Named exceptions, and every package vetted.** Amended by 0060.
- **ADR 0033 · Tools fall into three approval classes**, and destructive actions always ask. Amended by 0103, 0108, 0111 and 0124.
- **ADR 0036 · Sandboxed code reaches the network only through the egress gateway.** The rule stands; the mechanism is chosen anew for Rust (S063).
- **ADR 0037 · Extensions install only from pinned sources**: no marketplace and no automatic updates.
- **ADR 0040 · Signed updates from a static feed on GitHub Releases**, signed with no client secret. Amended by 0099.
- **ADR 0057 · Sensitivity and egress for local models.** Private material goes only to this computer and to hosts the person has marked trusted for Private; the egress modes are Offline, Standard (the default) and Web search on. Amends 0009 and 0010.
- **ADR 0060 · Rust crates are vetted on every gate**; native code and pre-1.0 crates are named exceptions. Amends 0027.
- **ADR 0068 · The app joins a tailnet itself** through Tailscale's Rust library; if its live check fails, the installed Tailscale app alone stands. Amended by 0112.
- **ADR 0078 · One person's desktop is the security boundary**: no sign-in, roles or admins; the recovery code is a backup; the app runs on a desktop only. Amends 0013 and 0050.
- **ADR 0090 · A level is set per project, Shared or Private, and nowhere finer**: no override per folder, document type or document. Amends 0009.
- **ADR 0095 · The recovery file is kept inside the data folder**, so it moves with the data; the 128-bit code keeps it shut, and the recovery key is derived in Rust. Amends 0013.
- **ADR 0099 · Updates are read through the egress gateway**, and their minisign signature and inside version are checked by the app's own code, not Tauri's updater. Amends 0040.
- **ADR 0108 · A change the person asked for on the open file needs no further ask**; deleting always asks. Amends 0011, 0033 and 0103; amended by 0111 and 0124.
- **ADR 0112 · The app's own tailnet connection is in every build**, the app's and `harness`'s, before its live check; nothing starts until the person joins, and the Private warning stays. Amends 0068.
- **ADR 0117 · The window is guarded in proportion**: no text from content ever runs as script (the script policy and Trusted Types are kept); libraries may inject their own styles. Amends 0044, 0080 and 0115.
- **ADR 0124 · A file the task names is changed with no ask**; any other change to files asks once, in the takeover, showing what changes; every change is shown under the answer. Amends 0033 and 0108; amended by 0132.
- **ADR 0132 · Only the person's own words grant a change to a file with no ask.** Code gives that yes only when the task, in the person's words, names exactly one file and ties a change to it in a clause, and no sentence naming it is a question or carries a negation, a condition or an ask for leave; System One may withhold it, never give it; anything else asks, and deleting always asks. The directive v2.3's "a classifier may suggest intent, never grant authority". Amends 0124; built by S402.

## Delivery

- **ADR 0028 · Spikes are time-boxed**, and a spike's fallback is taken without reopening the design.
- **ADR 0048 · Apache-2.0** for the code and the docs.
- **ADR 0049 · Epics and stories live in the wiki**, in one ordered backlog. Amended by 0077.
- **ADR 0077 · Work runs in one-day sprints of as many arcs as they can complete.** An arc is an ordered set of stories with one aim, ending in something a person can do in the window. Amends 0049; amended by 0088.
- **ADR 0088 · The whole backlog is built first**, and owed measurements are stored for the end; the everyday gate still runs as each change lands. Amends 0077; amended by 0096, 0109 and 0120.
- **ADR 0096 · Stories are built first and reviewed per epic at the end**; what a story owes is kept on its State line. Amends 0088; amended by 0109 and 0128.
- **ADR 0109 · The app is looked at first**; per-epic reviews and owed measurements wait until the office harness works. Amends 0088 and 0096; amended by 0120 and 0125.
- **ADR 0120 · Work that may not use a cloud model is measured when it arrives**, on itself. For the measure only, a hosted model does the same tasks once, outside the app, on material cleared for it; the app itself never calls one. Every other measurement still waits. Amends 0088 and 0109.
- **ADR 0128 · An arc is built in one go**: a story runs its own tests, the gate runs at the arc's end, and questions are asked inline. Amends 0088 and 0096.

## Open decisions

Each closes as an ADR or a story.

- **O2 · Hybrid extraction**: one combined pass, or one pass per overlay, on local models. ADR 0030 (hybrid extraction, combined by default) is under review on this point.
- **O3 · Each open spike's choice**: the macOS sandbox (S063), Tailscale inside the app (S129), the workbook writer (S205), operating a browser (S230).
- **O4 · The thresholds tagged `assumption`** (promotion, compaction at 60%, chapter size, curator days, caps), each measured before it is relied on.
- **O5 · Thumbnails of slides in the preview**: later; the preview shows each slide's text, pictures and notes.
- **O6 · Whether the code's history is rewritten**, now that the repository is public. ADR 0119 (proposed, not yet agreed) would rewrite it, never cut it to one commit, with nothing private in it.
- **O7 · How a web search asks** in a Shared and in a Private project, and whether an unattended run may search: decided when search is switched on in the window (S228).
- **O8 · Whether a deletion moves the file to the system's Trash, and which conversions the agent makes** (S211).
- **O9 · How a lesson relates to a Wiki know-how page**: whether what the harness learns of how the person works is written into the Wiki. Decided before learning's texts first reach a prompt (S188).
- **O10 · Whether the app computes a workbook's formulas itself**, so a preview shows fresh values: the workbook spike (S205).
- **O11 · A skill's short description is capped at 60 characters**, far under what the skills format allows: decided with the skills in the box.
- **O12 · Whether to keep or fix the design system's three light-theme contrast misses**: decided with S225.
- **O13 · Whether the person's own edits are tracked** while the agent's changes are pending: decided with S197.
- **O15 · Whether the decision model's host keeps room to spare** where it also serves the chat model (`assumption`: ADR 0138 gives each its own).
- **O16 · Which category additions may stand as provisional without the person, and the growth budget**, before a real project is classified with a grown ontology (S365).
- **O18 · Whether the decision interface and the reader become services of their own**: when a second product needs them; Rust interfaces in this workspace until then.
- **Whether the final benchmark compares a pinned earlier build**: the directive's last step does, and ADR 0130 compares nothing older. Decided before that benchmark.
- **Whether functional path tests count as the three asks an answer-quality change gets** (ADR 0130's rule): the directive runs each scenario once, as a test of the path, and leaves quality to the final benchmark.

Open questions from the epics:

- Whether a hidden window may pause its page (S004).
- The macOS sandbox's trampoline, the product owner's to confirm (S063).
- Whether a page a run writes under `wiki` waits "to review" like one written beside untrusted text (S338).
- A git implementation through the gateway, so a pinned commit can be fetched (S074).
- The add-on server library as a new dependency, after its supply-chain review (S075).
- Typst, and a renderer for chart pictures, as new dependencies (S091).
- Whether a file over 8 MB can be moved or copied (S210).
- Whether a workbook holding macros may be changed (S205).
- The name of the switch for angles and module tiers (S235).
- Whether reading turns go by document or by part across documents (S390).
- Whether summaries are written alongside the reading (S380).
