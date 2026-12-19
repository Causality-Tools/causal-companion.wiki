The one ordered backlog of Causal Companion: how it works, the arcs still to build, each epic with its open stories, and what built stories still owe. The open stories in full, with their acceptance criteria, are on [Open Stories](Open-Stories), [Open Stories 2](Open-Stories-2), [Open Stories 3](Open-Stories-3) and [Open Stories 4](Open-Stories-4).

## How the backlog works

- **The aim orders it** (ADR 0144): near frontier levels of intelligence and speed with sovereign AI ([Goals](Goals#the-aim)). An arc earns its place by the better result or shorter wait it brings.
- **One backlog, kept in the wiki**, never on a board (ADR 0049). Each epic keeps its number for good; story ids (S001, S002 and on) are global and never reused, and a commit names the story it delivers.
- **Work runs in one-day sprints of arcs** (ADR 0077, 0128): an arc is an ordered set of stories with one aim, and ends with something a person can do in the window that they could not before. A sprint completes as many arcs as it can, and an agreed arc is built in one go.
- **Every story** has acceptance criteria anyone can check, a MoSCoW tag, its failure states named with what the person sees (ADR 0042), and `assumption` where it rests on a guess not yet validated.
- **Build first, then review and measure** (ADR 0088, 0096, 0109): a story runs its own tests as it lands; reviews per epic and owed measurements wait until the office harness works. The inversion is proven by functional path tests, F01 to F20; benchmarks and calibration come after ([The inversion](The-Inversion#when-the-milestone-is-met)).
- **States:** Proposed (agreed, not started); Active (being built); Built (committed with its tests, not yet reviewed with its epic, or criteria still open); Verified (reviewed, every criterion passed); Parked (kept behind a switch left off, never deleted); Removed (withdrawn, the id not reused).

How a story is picked up, built and recorded is on [How We Work](How-We-Work).

## Arcs still to build

### First: near the frontier (E30)

The aim is measured and worked towards directly (ADR 0144 to 0147; the product owner, 19 December 2026): a
scoreboard says how near a result is to a frontier model's and how long the person waited, and each change to the
harness is kept or dropped by it. Where it shows a better or a quicker result, the inversion's rule yields
(ADR 0145). Later arcs are proposed from what the scoreboard shows.

| Arc | Aim | Done when | Open stories |
|---|---|---|---|
| N1 Straight to the answer | A question about a folder that fits one reading is written from all of it at once; a quick check by code and System One alone, behind a switch; a scoreboard of ten invented tasks with a first set of reference answers | Each has its path tests; the scoreboard runs on the tested hosts and reports nearness, the wait to the first word and the wait to done | None: built (S450, S451, S452, S454); S453 proposed |
| N2 The chat model writes, from little | The direct path is the default (S455); only what System One leaves open goes to the chat model's check, and a claim whose check was not finished has a state of its own; the chat model writes every answer where one is set up; what goes into the chat model is measured and kept small | Each has its path tests; on three asks a task the scoreboard shows the waits no longer and the nearness no lower than before | None: S455 to S458 built |
| N3 Lists answered quickly | A list across a folder answered with a short wait: the writer thinks only where System One has not judged the material enough; it is sent one copy of what was found; a folder past one reading is answered from documents System One chooses, whole; a list is written item by item | Each has its path tests; on three asks a task, list questions over a large folder included, the first word comes sooner and the nearness is not clearly lower | S460 to S462; S459 built |

### Next: the inversion (E28)

System One first (E27, arcs D1 to D8) is built, but an external review found the main paths still
generative-first. Mapping is now inverted; asking is in part, and checking is not yet
([where the code falls short](System-One-First#where-the-code-falls-short)). **The inversion, E28, comes
before every other arc but those the product owner puts first for the aim** (ADR 0145), in the directive's order ([The inversion](The-Inversion#the-order-of-work)); its tests
F01 to F20 say when it is done. Its open stories are on [Open Stories 4](Open-Stories-4); each later arc's
are proposed to the product owner as it comes up.

| Arc | Aim | Done when | Open stories |
|---|---|---|---|
| I1 Trace, check and ledger | Every model call traced by role, purpose and reason; a chat model that refuses every call, for tests; each role's model checked on its host; the settings a map and a run used, shown; permission to change a file kept apart from any model's judgement; the call-site ledger; the README and help made true | F01; F14's permission cases; the ledger written | None: built |
| I2 Mapping and reading inverted | Candidates from parsers, the graph and Locate, classified by System One, before any chat extraction; deferring low-ranked parts made the normal reader; early, bounded category discovery; enrichment that resumes, with its backlog shown | F02 to F07, F16, F19 | None: built (S405 to S410, S426 to S428), each F a path test |
| I3 System One owns the loop | No planner needed to start a run; enough evidence judged before writing; the actions on offer rebuilt after each observation; wider candidates | F08 to F10, F17, F20 | None: built (S411 to S421, S431 to S436) |
| I4 Checks and caches | Routine claims checked by code and System One; cache identity; batching; Stop reaching the support check, a contradiction answer kept, the question embedded once | F11 to F15, F18 | None: built (S397, S440 to S449) |
| I5 Proven | Every F test passing on the normal defaults; the report the directive asks for | F01 to F20 | To propose |

### Then: a folder useful at once (E29)

Once the inversion is proven, and before the office arcs (the product owner, 19 December 2026). A new folder is
useful while it is still being read, a second question gains from the first, and a correction changes both. The
app stays as it is: one encrypted file a project, no server, no new model, no other database. Each arc's stories
are proposed to the product owner as it comes up; its groupings and limits are `assumption`s until measured, and
measuring waits for the inversion's final benchmark.

| Arc | Aim | Done when |
|---|---|---|
| R1 The right sentence, cheap search | The sentence that answers is the one quoted, chosen by code, and by Locate where code is unsure; search by meaning keeps only its best and loads the text of those alone | A question worded unlike its source quotes the answering sentence; the search matches an exhaustive one on every fixture |
| R2 Ask while it maps | A question asked mid-map is answered from what is read so far and says what was and was not read; it sends the put-off passages it needs through the map's own steps (ADR 0143) | An ask during a held map answers from a passage already kept and shows the coverage statement (S446); a put-off fact is recovered and kept |
| R3 Leads in groups | Related passages are grouped in an index that can be rebuilt and is never evidence; a broad question draws on distinct groups, with copies folded and differences kept; a look left unfinished resumes | A correction among twenty copies is found; dropping the index loses no source, link or page |
| R4 Each question leaves more behind | What a question established is reused by the next; open questions are kept; the Wiki's facts are written before its prose | A reworded follow-up reuses the findings with nothing extracted twice; a changed source changes the answer and marks its pages |

The office arcs keep their order after both; these still hold open stories:

| Arc | Aim | Open stories |
|---|---|---|
| O0 See it run | The app launched and looked at as built; what is broken is fixed or made a story | No story: the looks in the app owed on E12, E21 and E22 |
| O1 Edit and draft in the open document | "Rewrite this" and "add a section on…" in the open Word file, tracked, with Undo | S188 |
| O2 Respond to a tender, in the window | Start something; the questions as a checklist, each answered into the response, source-checked | S200, S201, S215, S221 |
| O3 Any file, and the folder | Any file opened at the centre; files renamed, moved and tidied | S192, S193, S198, S199, S210, S212 |
| O4 Workbooks, decks and PDFs | A budget workbook built; a deck made from a report | S205, S206, S207, S208, S202, S203 |
| O5 The Wiki you write | Know-how pages written and edited by the person and the agent | S217 |
| O6 Research in the window | Web search on from the composer; research as a task | S228, S229 |
| O7 Look and first run | The design system; a first model without help; the plan card | S225, S231, S227 |
| Later | Worded from the looks at the window, in no arc yet | S259, S260, S261, S262, S263, S266, S267, S268, S269, S271, S272, S273, S281, S282, S283, S284, S285, S187, S197, S211, S213, S230, S232, S233, S234, S235, S257 |

The other open stories (spikes, platform work, answer keys, extensions) sit on their epics below, in no arc.

## Epics

Each epic gives its MoSCoW tag, its state and its stories by state, its outcome, and its open stories by title. An epic is Built when every story in it is built, verified, parked or removed.

### E01 Foundations
Must · Active: 3 verified, 12 built, 2 proposed. The Cargo workspace, the Tauri shell, a logic-free React window over types generated from Rust, the store, the error catalogue, the headless `harness` command and the gate.

Proposed: S272 The look line sets the window's size; S289 `chrono`, flagged unmaintained, is replaced or its exception confirmed by 17 March 2027 (confirmed once, 16 December 2026).

### E02 Model hosts
Must · Active: 4 verified, 25 built, 3 active, 4 proposed. Ollama, SGLang and vLLM hosts, on this computer and across the network, as one pool: each model measured on connect, roles routed by the measurements, pulls only with consent.

Active: S015 Pull a model with consent; S129 Spike S7: Tailscale inside the app; S131 Add a host by its tailnet name.

Proposed: S231 A guided first model at first run; S232 Pictures sent to a model; S282 A model call that sends nothing is stopped sooner; S285 A model that repeats itself is stopped.

### E03 In-app models
Must · Built: 1 verified, 4 built, 1 parked. Embeddings inside the app, downloaded with consent and checked by hash; the first System One interface, which E27 builds on.

### E04 Evaluation
Must · Active: 2 verified, 3 built, 4 active, 1 proposed. Answer keys for the checked kinds, measures for the unchecked kinds, and paired runs. Its coding tasks are parked.

Active: S094 Research answer keys from a real folder; S095 Document answer keys; S096 Public sample keys and coding tasks; S097 Levers on and off.

Proposed: S233 The unchecked kinds evaluated: the file changed as asked, and nothing else.

### E05 Agent loop
Must · Active: 7 verified, 17 built, 6 proposed. A core that does no I/O and returns effects: typed steps, streamed turns, budgets the model sees, part readers across the pool, chats with branches, the work graph and a drafting role.

Proposed: S023 Replay the earlier harness's recorded corpus; S188 The harness tree's texts reach a prompt, and the wins recorded before they did are cleared; S257 The person is asked which thing a name means; S259 A step's line never names a tool or a handle; S262 A lookup is made once in a run; S263 A second writing says why.

### E06 Safe to act
Must · Active: 2 verified, 11 built, 1 active. Approval classes and signed approvals that fail closed; what a change to the person's files asks, one backup and Undo; the macOS sandbox, the egress gateway and the outbound log.

Active: S063 Spike S5: the macOS sandbox.

### E07 Ingest and the causal graph
Must · Active: 1 verified, 22 built, 2 active, 3 proposed, 1 parked, 1 removed. A folder mapped end to end on its own (parse, chunk, embed, extract), with evidence spans, the three layers and the person-wide graph that Shared projects feed.

Active: S042 Parse in the parser worker, with caps; S048 Shared projects feed the person-wide graph.

Proposed: S040 Spike S6: parsers at scale; S267 One event told two ways is one thing in the map; S281 A document the Companion wrote is read as a source only when the person says so.

### E08 Cited answers
Must · Active: 3 verified, 12 built, 5 proposed, 1 removed. The checked kinds' method: the citation contract, a deterministic verifier, the support check, reading in parts and "How this answer was made".

Proposed: S260 The counts under a result agree with what is shown; S261 A caveat is in the person's words; S271 A claim that the documents do not say something is checked as an absence; S283 A running step shows it is alive; S284 "Answer now" while claims are being checked.

### E09 The Wiki
Must · Active: 1 verified, 16 built, 1 active, 3 proposed, 1 parked, 1 removed. What the project knows, written by runs, the person and the agent: pages, chapters, digests, the index, and know-how pages read before a task.

Active: S057 Annotations as typed acts.

Proposed: S056 Practice: sweep, promote, run as learned checks; S215 Know-how pages: house style, how a kind of work is done, standing instructions; S217 The agent writes a know-how page when asked, shown and undone.

### E10 Graph and Wiki views
Must · Active: 17 built, 1 active. The graph in 3D by default and growing live, beside the 2D graph and the Wiki view; a first map and the Wiki seen being built.

Active: S062 The Wiki view.

### E11 Web research
Must · Active: 3 verified, 1 built, 2 active, 4 proposed. Search engines by API, fetching through the gateway, System One triage of fetched text, sources cited; web search switched on from the composer; operating a browser after a spike.

Active: S082 Research as a task; S083 Check scholarly references.

Proposed: S228 Web search switched on from the composer; S229 Research offered in the window; S230 Spike: operating a browser; S266 A page the person refuses has its own line.

### E12 Word, decks and PDFs
Must · Active: 13 built, 1 active, 5 proposed. Word files and decks created, filled and updated in their own templates, as tools a run calls; deck changes; PDFs merged, split and exported.

Active: S091 PDF through Typst, and charts.

Proposed: S200 The Word and deck writers offered to runs in the window; S201 A response filled into the open document from the Companion; S202 Deck changes: delete, reorder, pictures, tables; S203 PDFs merged, split and exported; S268 The deck test passes every time.

### E13 Files and folders
Must · Active: 8 built, 1 active, 4 proposed, 2 parked. Files read, written, renamed, moved, copied, converted and tidied in the Working Folder, each change shown and undone. The shell and coding tools are parked.

Active: S357 A change to a file the task names is made in few steps.

Proposed: S210 Rename, move, copy and make a folder; S211 Convert a file; S212 A tidy-up asked once, as a list; S213 The coding tools moved behind the `coding` feature.

### E14 Extensions
Should · Active: 5 active. Skills first, then add-on servers, the progressive catalogue and pinned sources.

Active: S074 Install from a pinned source; S075 MCP servers in the sandbox; S076 Tool definitions pinned by hash; S077 Skills; S078 The progressive catalogue.

### E15 Learning
Should · Active: 2 verified, 6 built, 1 proposed. Steps as rows, lessons, the improve pass, promotion that reverts itself, and learning from unchecked work.

Proposed: S234 Learning from unchecked work: what the person kept, undid or re-edited.

### E16 Modules and document types
Should · Active: 4 built, 2 active, 1 proposed, 1 parked. The manifest, modules in a project and document types. Angles and module tiers B and X are parked.

Active: S117 The three tiers in Rust; S121 Build-one pages with templates and validators.

Proposed: S235 Angles and module tiers behind a switch, and no level on a module or a document type.

### E17 Data at rest
Should · Active: 2 built, 1 active. An encrypted store, a hardware-wrapped key and recovery.

Active: S106 The data key, wrapped by the hardware.

### E18 Windows, then Linux
Should · Active: 2 active, 2 proposed. Packaging and a sandbox for each platform, and signed updates. Windows comes first (ADR 0139).

Active: S111 Linux desktop packages; S112 Signed updates with consent.

Proposed: S113 Windows; S110 The Linux sandbox.

### E19 Scheduled tasks and search
Could · Built: 2 built. Unattended runs on a signed allowlist, and search across chats.

### E20 Drawing on projects
Must · Built: 5 built. A project reads the person's other projects it draws on: live, one level deep, never mapped again, each claim naming its source's project.

### E21 The document-first window
Must · Active: 2 verified, 20 built, 2 proposed. The open file at the centre, the project pane on the left, the Companion pane on the right; the design system, the checklist, "What it knows" and the plan card.

Proposed: S225 The window takes the design system; S227 The plan card.

### E22 Our own Word editor
Must · Built: 5 verified, 3 built. The Word editor is our own fork of eigenpal's Apache-2.0 open core, built with Node alone; what it lacks is added in the fork.

### E23 Task kinds
Must · Active: 9 built, 1 proposed. Rules by kind of task: unchecked work says "Not source-checked", work starts before the map, every result shows what it drew on.

Proposed: S187 "Check sources" on an unchecked draft.

### E24 The open document
Must · Active: 7 built, 5 proposed. Any file at the centre, one at a time; the Companion changes the open file, tracked in Word, or shown with Undo in a preview.

Proposed: S192 Any file in the Working Folder opens at the centre, one at a time; S193 Previews: a workbook, a deck, a PDF, Markdown, a picture; S197 A setting for plain insertion; the person's own edits stay plain; S198 A file leaves the evidence when first changed in the app, and can be put back; S199 A change to a previewed file shown as what changed, with Undo.

### E25 Spreadsheets
Must · Proposed: 4 proposed. Workbooks read with their formulas, created and changed by the app's own typed tools.

Proposed: S205 Spike: the crate that writes workbooks; S206 Read a workbook with its formulas; read CSV; S207 Create a workbook, from a template or from nothing; S208 Change a workbook: cells, formulas, sheets, formats.

### E26 Skills in the box
Must · Active: 5 built, 3 proposed. Respond to a tender, Write from a folder and Review a document; "Start something" on the Start screen; a skill's checklist.

Proposed: S221 Respond to a tender: the questions as a checklist with weights, answered into the response; S269 A skill starts in the project its folder already has; S273 A started skill's screen says what it is doing.

### E27 System One first
Must · Built: 5 verified, 31 built. A map and an answer quick enough to work with, each step at the lowest tier that can do it: the decision interface, Decider v1.3, the reader, categories that grow, links as proposals, and a last arc that makes the results better.

### E28 The inversion
Must · Active: 38 built. System One takes over the thinking the chat model does on the main paths, instead of running beside it, in the directive's order: trace and check, mapping and reading, the agent's loop, checks and caches, then proof by tests F01 to F20 ([The inversion](The-Inversion)).

Arcs I1 and I2 are built (S398 to S410), with System One finding the causes (S426, ADR 0137), then who, when and where (S427), by itself, and the causes it is unsure of checked by the person in the window (S428); arc I3 is built (S411, S412, S414 to S416, S418, S419, S421, and S431 to S436, an answer from the Wiki first, ADR 0141), a follow-up and a perspective read by System One with no plan (S413), the writer's room fitted by code (S417) and a decision role pinned from the Hosts screen (S420); of arc I4 a question is embedded and searched once (S440) a plain fact is checked by code and System One with no split (S441) every saved step stands on the model's build (S397) an unsupported claim is kept as a caveat (S442) Stop and the budget reach the support check (S443) a contradiction its second search finds is kept (S444) and a model that does not answer is never read as a "no" (S445) the command and the window say one statement of how far a folder is read (S446) the boundaries of a file and of a project hold against a model that tries to cross them (S447) the things search finds join those a question names on the first offer (S448) and each step says where its time went (S449): arc I4 is built. S415 and S416, the gate before writing and a plan's return to it, await the product owner's agreement as built.

### E29 A folder useful at once
Must · Proposed: four arcs, their stories to propose. A new folder answers questions while it is still being read, what a question finds is kept for the next, and a correction changes both. Cheap discovery (words, vectors, groups) says where to look; only the causal graph says what a source states ([the arcs](#then-a-folder-useful-at-once-e29)).

### E30 Near the frontier
Must · Active: 9 built, 4 open; arcs N1 and N2 built, N3 under way. Results as near a frontier model's as open-weights models on the person's own hardware can give, with the shortest wait: measured on a scoreboard, and worked towards one change at a time ([the arc](#first-near-the-frontier-e30)).

Active: S460 to S462, arc N3. Proposed: S453 "Check sources": the full check asked for from an answer.

## What is owed

Every Built story owes its review with its epic (ADR 0096), held until the office harness works (ADR 0109). E27's arcs D1 to D6 are reviewed; its arcs D7 and D8 await their review. Beyond the reviews, the Built stories owe these checks, by epic. "A look" means the app launched and seen working; "three asks" means a change judged on three runs of the same questions, as a spread.

- **E01 Foundations:** the window, a failure and a passing check seen in the app (S004, S006); a look at a night's build made with the look script (S236); a release build's first launch on the real keychain (S005); the first signed and notarized build, on the product owner's yes (S009); the gate at S318's commit, the release itself waiting on ADR 0119.
- **E02 Model hosts:** a live vLLM host added, measured and asked (S123); timings and parity measured again (S124, S133, S134, S140); the app's own tailnet connection tried live: joining, a real peer, a restart on kept keys, leaving, a dropped network, an expired key, a day across sleep (S130, S320, S347); the host list seen filling in (S322); an address on plain HTTP outside the network agreed to, the warning with Tailscale off, and the search model got from Get ready, each seen live (S422, S423).
- **E03 In-app models:** the embedding model running in the sandboxed worker, in the app and in `harness ask` (S017); int8 against fp32 on real chunks (S019); the passage line drawn from the person's labels (S021).
- **E04 Evaluation:** the commitment check read by hand against a real response's claims, then scored live (S154); the baseline read with the product owner (S237).
- **E05 Agent loop:** the one-pass run judged on three asks, both ways timed (S238, S240, S241); a draft's speed and prose on the real hosts (S189); a form filled on this build (S324, S325); looks and pictures (S027, S239, S242, S251).
- **E06 Safe to act:** the takeover and the change cards seen in the app, light and dark (S067, S190, S191, S278, S351, S353); how often System One reads a real request for a file as none (S340).
- **E07 Ingest and the causal graph:** maps timed on this build beside the one before, and the estimate against real maps (S046, S329, S331, S332); a folder that lost parts mapped losing none (S330); added and changed files mapped unasked on opening (S047); a linked reference folder mapped in the app (S339); open criteria on S044, S138, S142, S150 and S151.
- **E08 Cited answers:** reading in parts across two live hosts (S034); the follow-up pass on and off, and the correction capped, on three asks (S035, S243); System One's reordering against search's recall (S136); a key's asks scored (S126); three checks of one fixed answer (S334); a gap's sentence cut to fit (S355); looks (S276, S356).
- **E09 The Wiki:** chapters, digests and overviews judged on a real mapped folder (S052, S053); orientation on and off on a key (S054); summaries against one reading (S125); a person's own wiki taken over, on a copy (S337); the claim question on a folder with its own `wiki` (S344); looks (S055, S336).
- **E10 Graph and Wiki views:** looks at the whole window with the screen on, light and dark, through a first map: the 3D and 2D graph growing, the build view, the Wiki written live, a stopped and a failed map, reduced motion, more than 2,000 things (S059 to S061, S291 to S304).
- **E11 Web research:** a live research run looked up at once (S247).
- **E12 Word, decks and PDFs:** files the app wrote opened by the person in Word or PowerPoint with no repair asked, anchors and changes kept (S086 to S089, S204); a question on a real contract's tracked changes (S085); a real template filled live and scored (S155); a table read by hand (S152); the margin and the deck preview seen in the app (S090).
- **E13 Files and folders:** a change asked, made, shown and undone in the app (S070, S209, S338, S352); the edit tools timed (S343, S345, S346); the parked command rules checked when coding returns (S072).
- **E15 Learning:** lessons on against off in `harness eval` (S099); live improve passes, adopted and gone back from (S101, S102); Memory, "Remembered" and Settings seen in the app (S103 to S105).
- **E16 Modules and document types:** suggestions judged on real folders; Add-ons, the suggestion card and the type list seen in the app (S116, S118, S120).
- **E17 Data at rest:** a real move to a second Mac with the recovery code (S107); an export opened on another computer (S108).
- **E19 Scheduled tasks and search:** scheduled tasks and chat search seen in the app, and a live scheduled run (S114, S115).
- **E20 Drawing on projects:** drawing on another project measured on three runs (S171); the organisation's folder answering a question in another project (S288).
- **E21 The document-first window:** dialogs, Settings and the panes seen in the app (S161 to S164, S166, S167, S226, S252, S258, S270, S277, S286, S287, S342); the Wiki's tree with its folders seen while a map writes it (S438, S439, built with S437, a still graph that takes no processor); three asks with a Working Document set and not set (S168); a live fetch of a public address (S169).
- **E22 Our own Word editor:** a returned contract and a revised one worked in the app (S178); the kept selection seen (S255); the editor built on a second developer's computer (S305).
- **E23 Task kinds:** a turn of each kind seen in the app (S181 to S186, S245, S248, S250).
- **E24 The open document:** edits and drafts into the open document seen in the app (S194 to S196, S264, S274, S350); whether an edit's line of three times and 400 characters is right (S265).
- **E26 Skills in the box:** each skill in the box started in the app, the tender checklist on the public sample bid folder (S220, S222 to S224, S253).
- **E28 The inversion:** the follow-up's question and its line judged on three asks, a chain's kind among them (S413); a long reading cut to fit and a long chat carried by its handles, each judged on three asks (S417); pictures of a decision role pinned on the Hosts screen and of the statement under an answer, both read in the window by script (S420, S446); the causes to check, and how causal links stand out on the graph, looked at: the list was worked by script in the real window, its look not yet seen (S428); pictures of a run with no chat model in the window (S411, S414); an unsure route asked again, seen live (S421); a round after the gate judged a question short, seen live (S415); causes read in a long document, joined across documents, on a host that does not read a shared page once, and the time a large folder takes (S426, S427); events joined across many documents, asked a page at a time (S427); three asks of a question the Wiki answers and of one it does not, for the lines System One judges the start, the pages and the facts at (S431 to S436); an ask with the decision model's host switched off for real, timed, and the same short outage kept from spending a passage's tries in the things, causes and who steps, as it now is in the closer reading (S445); the statement of how far a folder is read timed on a large folder (S446); the wider first offer judged on three asks, as a spread (S448).
- **E27 System One first:** looks at the window (S361 to S363, S367); a run with the decision model away, end to end (S372); S373's line calibrated; a made-up folder mapped twice (S374); a map with no request timed out (S375); the map's links against labels (S376); an ask that cites a passage it was never shown (S377); the arc's first measure (S384).
- **E30 Near the frontier:** on three asks a task: the direct path, and a folder near its limit (S450); a plain fact written from the map's links against code's sentence (S457); the start judgement closing the further look (S458); the writer's thinking (S459). A question with no kind chosen timed in the window, a folder too big beside a long chat seen live (S455); System One's line calibrated on sentences (S451); an open claim seen in the window (S456); a live reply ended by the blank-space guard (S454); the scoreboard's noise floor, and references written blind by another frontier model (S452).
