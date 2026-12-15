Every task has a kind, and the kind sets the rules that bind it (ADR 0101): whether its result is source-checked, what it delivers, and who plans and writes it. This page lists the kinds, how one is chosen, how files are changed, and research and the web; how a run proceeds is on [Asking](Asking), and the checking itself on [Cited Answers](Cited-Answers).

## In short

- **Eight kinds.** Three are source-checked: an answer, a piece of research and a filled response. Five are not: a draft, an edit, a transformation, organising files and chat. Their results say "Not source-checked".
- **Every kind draws on what the project knows**, the map and the Wiki, and every result shows what it drew on.
- **The kind is chosen** by the person or a skill, else by System One, else by the chat model's planner when System One is unsure. In doubt between a question and a chat, the checked kind is taken.
- **Work can start before anything is mapped.**
- **A file the person's own words tie a change to is changed with no ask**; any other change to files asks once, in a takeover of the window (ADR 0124, ADR 0132).
- **Web search and page reading are built** as tools, ask on every call, and are never offered to a Private project. Nothing in the app turns web search on yet.

## The kinds

| Kind | Such as | Checked | Ends in | Who plans | Who writes |
|---|---|---|---|---|---|
| **Answer** | "What does the tender say about data residency?" | Yes | `final_answer`: claims, each with its sources; caveats | System One's pick, unless handed up | Chat model (planner) |
| **Research** | "What have regulators said on this since 2024?", over the files and the web | Yes | `final_answer`, and a research page in the Wiki | Always the chat model | Chat model (planner) |
| **Fill a response** | A tender's questions answered into its response document | Yes | `final_document`: sections, each claim citing its sources | Always the chat model | Chat model (planner) |
| **Draft** | "Write a covering letter for this bid", "a two-page report on the folder" | No | `final_document`: sections, with gaps marked | System One's pick, unless handed up | Chat model (drafter) |
| **Edit** | The open document or its selection rewritten, shortened, translated or restructured | No | `final_document` | The chat model, unless the change goes through the editor | Chat model (drafter) |
| **Transform** | A report turned into a deck, quotes into a table | No | `final_document` | System One's pick, unless handed up | Chat model (drafter) |
| **Organise files** | Files made, changed or deleted; a folder tidied | No | `final_result`: what was done, and the files changed | Always the chat model | Chat model (planner) |
| **Chat** | A plain conversation, or "how would I lay out a risk register?" | No | `final_result` | System One's pick, unless handed up | Chat model (planner) |

- **The drafter** is the chat model ranked first for writing; with none measured, the planner's model drafts ([Models and Hosts](Models-and-Hosts)).
- **"Handed up"** means the chat model plans: for a follow-up in a chat, a skill in use, a kind not settled, or where System One is unsure ([Asking](Asking#the-planner)). Every turn after a chat line's first is a follow-up.
- **Filling a Word response document** runs from `harness fill`: each slot is asked as an Answer of its own, and code writes each answer into its slot with its claims anchored, as a new version beside the original ([Office Documents](Office-Documents)).
- **Two kinds are kept in code and never offered.** `general` reads back as an Answer, so older runs still open. **Change**, a change to the project's files delivered with the command outputs that show it worked, is parked with coding (ADR 0102); only a kind given makes one.
- **Which kinds are checked is pinned** in the core (`crates/core/src/run.rs`, `TaskKind::checked`). No setting, lesson, skill or module can change it; adding a kind is a change to the code.

## How a kind is chosen

1. **The person or a skill.** The composer's kind picker reads "Let the Companion decide" by default and lists the eight kinds, each unchecked one marked "(not source-checked)". A skill the person starts carries its kind. **Fill a response is only ever started this way.**
2. **System One's route**, for a kind left open: one choice over the kinds, with "unknown" offered, acting at 0.7 (`assumption`).
3. **The chat model's planner**, where System One is still unsure when asked again between two kinds (S421), does not answer, or the task falls in the 1 in 20 kept to learn from. The plan then names the kind.

The planner is told:

- **A task that asks for new words is a Draft**, even when what it says comes from the files: "add a section on…", a report, a letter, a note.
- **Changing words the open file already holds is an Edit.**
- **A question about what the files say is an Answer** (or Research), never a chat or a draft. In doubt, the kind that answers from the files.

**The turn shows the kind chosen**, and **Ask again as…** puts the same question again as another kind, beside the first.

## Checked kinds

The whole contract on [Cited Answers](Cited-Answers) binds them:

- every claim cites what the run was shown;
- the verifier and the support check run;
- a failing claim is repaired once, then marked;
- "How this answer was made" says what was read and checked.

A checked answer never rests on the person's work in progress: their Working Document is left out of the evidence (ADR 0085). A checked kind reads what is mapped. A file the task names that is not mapped yet is named as not read, and an absence is never stated on the strength of an unmapped folder.

## Unchecked kinds

- **No verifier, no support check, no repair round.** The run plans, reads, acts and delivers.
- **The result says "Not source-checked"** where the person reads it, and "How this answer was made" says it was delivered as written, with no check against the project's sources. It is never shown as checked (ADR 0042). The run's last line is "Done. Not source-checked."; a chat that only talks ends "Done.".
- **A gap is marked, not filled.** Where a draft needs something the files do not hold, the writer puts `[missing: what is needed]` at that place, and the window highlights it. Nothing is invented to fill it.
- **What it drew on** is listed under every result: the documents and passages used, each opening at the place used.
- **Done means the work is there to see**: the text written, any changes suggested to the open document with why, and the files changed, each with what changed and Undo on the step list.
- **Lessons and the improve pass measure supported claims**, so neither is meant for an unchecked kind (`assumption`: not checked in code) ([Asking](Asking#learning)).
- **Proposed, not built: "Check sources"**, which the person could ask on a draft or a transformed file. It would look for each sentence that states a fact in the project's sources, as the support check does, and mark it in the margin, never taking words out of the file (`assumption`).

## Drafts, edits and the open file

What the person has open steers where an unchecked kind's change goes ([Office Documents](Office-Documents)):

- **With a selection**, an Edit or a Transform goes in through the editor, and never through a file write.
- **With a Word document open**, a Draft goes in through the editor too.
- **Not when the task names another file**, or when System One reads the task as plainly asking for a file or a page to be made or changed: "write a wiki page on this" with a Word document open is about the page.
- **In the Word editor** the Companion's change goes in as tracked changes, with a copy of the file kept first, for the person to accept or reject. The app never drives Word or PowerPoint (ADR 0087).
- **Word files and decks.** An answer can be saved as a Word document, built from a document type's template. No run writes a deck file: a Transform delivers text, and the file tools write text files only. A deck's slides can be added, or a shape's text changed, with `harness revise`; the window shows a deck's slides with their sources.

## Changing files

The window offers the file tools to a run of every kind: `read_file`, `write_file` (make, change or delete a text file), `change_file` (find a piece of text and replace it) and `state_changes` (the list of files a task will change). They work only inside the project's Working Folder. There is no tool to move or rename a file yet.

How a change is asked (ADR 0124, ADR 0132):

- **A file the person's own words tie a change to is made or changed with no ask.** Code binds it: a clause of the task names exactly that file, a change word governs it, and no sentence naming it is a question or carries a negation, a condition or an ask for leave ([Office documents](Office-Documents#what-a-change-asks)). Their request is the yes, for exactly that file.
- **System One may withhold that yes, never give it**: below 0.5 (`assumption`) it doubts the task asks for a change, and the person is asked. The way that granted on its reading at 0.5 is parked, switched off.
- **System One's reading below 0.2** (`assumption`) means the task asked for no file: the run is told to deliver the text and make none.
- **For any other file**, the task states its list and the person is asked once, for all of them, in a takeover over the whole window. For one file it shows the lines taken out and put in.
- **A name two files share is asked about**, unless the task gives the path.
- **Once a new file is refused**, no other new file is asked for in that task.
- **Deleting always asks**, in the takeover. A file the Companion itself made is changed with no ask.
- **Every change is kept with what it replaced** and can be undone; the ask says so.
- **With nobody at the window**, nothing is given unasked: an unattended run changes only what its signed allowlist fixes ([Privacy and Security](Privacy-and-Security)).

## Research and the web

**Research is a checked kind**: the run with a research method, under the whole citation contract. Its method is told from the pinned core (ADR 0093).

- **Started** from the kind picker in the window, or with `harness ask --research`.
- **Planned by the chat model**: the questions to answer, the seed queries and the sources that bear.
- **The project's own files first.** Files and the web are one task; the web fills what the files lack.
- **Looked up at once.** The plan's searches run together. The first writing, shown what they found, names the pages to read; they are read in the one further look, and the answer is written again.
- **Every claim cites a span** of a file or of a page read. A claim resting on a search result alone is left out by the verifier.
- **A research page** is written to the project's Wiki at `research/<series>/<run>.md`, from the run's own log however it ended, never from what the model said it did: each query, searched or not with why; the pages read, and those not read with why; each span a claim cites; and who answered each ask. It orients a later research of the same question and is never evidence.

**The two tools** ([Asking](Asking#the-tools-a-run-has)):

| Tool | What it does | What leaves the machine |
|---|---|---|
| `web_search` | Asks every engine at once; results merged, an address two engines gave kept once; System One puts them in order against the task, dropping none | The query |
| `read_page` | Fetches one page, parses it in the sandbox, keeps it as a Public document of the project, and returns its text a page at a time | The page's address |

- **Engines** are chosen in Settings, Search engines: the Brave Search API (with a key the person gives, sent only to Brave and never shown again), a SearXNG instance the person runs, and Wikipedia and Wikidata. Scraped engines are off and have no switch (ADR 0018).
- **Results are leads, not sources.** A result carries no handle; a claim rests on a page once `read_page` has kept it.
- **Reading a page** goes one request at a time to a host, after its `robots.txt` allows it, following redirects a hop at a time, each checked the same way. A page read under 7 days ago is shown as kept, with no call. Without the sandbox, no page is fetched, and the step says why.
- **Everything goes through the egress gateway** and is written in the outbound log ([Privacy and Security](Privacy-and-Security)).
- **Fetched text is untrusted.** System One triages each tool output for text addressed to an AI and flags it ([Asking](Asking#looking-up-and-writing)). A flag grants nothing: every outward call still asks.

**Approvals.** Both tools are outward, so each call asks on its own, with its exact arguments:

| Where | What happens |
|---|---|
| A Shared project | Each search and each page read asks the person, showing the exact query or address and who receives it |
| A Private project | Neither tool is offered. Nothing is looked up, and the result says so |
| An unattended run (a scheduled task, the `harness` command) | It cannot search: the run stops at its first search or page read, and says what was not searched and why |

**As built, nothing in the app turns web search on.** The tools are offered only under the egress mode "Web search on", and no switch in the window or the `harness` command sets it. So research works over the project's files alone, and every scholarly reference reads as not verified because web search is off ([Cited Answers](Cited-Answers#references)). How a search should ask once the switch is built, since a dialog per search would make research in the window hard to use, is open (ADR 0106).

**Operating a browser** (going to a page, clicking, filling in a form, reading a page behind a sign-in) is not specified. It waits for a time-boxed spike (ADR 0106). Today a sign-in wall means a page is not read, and the step says so.

## Work before the map

- **An unchecked kind needs no map.** It works on the open file and the files the task names, read directly.
- **A kind left open** reads the files the task names directly too.
- **A checked kind** reads what is mapped, and says what it could not read because it is not mapped yet. Chosen with nothing mapped, its result says it read nothing yet, which is not the same as the files not saying.
- **Mapping runs on its own** ([Reading a Folder](Reading-a-Folder)), and what it adds is there for the next turn.

## Built, proposed, parked

| State | What |
|---|---|
| Built | The eight kinds and which are checked, pinned in the core; the kind picker, routing and "Ask again as…"; "Not source-checked" and "What it drew on"; gaps marked; the file tools in the window, with the asks of ADR 0124 and Undo; research and its page; web search, page reading and their engines; reference checks; work before the map |
| Built, not reachable | Web search and page reading in a run: no switch sets "Web search on" |
| Proposed, not built | "Check sources"; the web search switch and its consent screen; scholarly search sources; a tool to move or rename files; a kind set by an action on a selection, such as Rewrite |
| Parked | The Change kind and the command tool, with coding (ADR 0102); asking about files on cards in the pane, kept behind a switch left off (ADR 0124) |
| Not specified | Operating a browser |
