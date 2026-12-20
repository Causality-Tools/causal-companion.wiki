How a question or task is worked, from the moment the person asks to the result they see: what is gathered before the run, who decides each step, what the person sees, and what the app learns from them. How claims are checked is on [Cited Answers](Cited-Answers); the kinds of task are on [Task Kinds](Task-Kinds).

> **This is the ask as built.** System One picks the look-ups and judges what they found before anything is
> written. What is still the chat model's and need not be is on
> [System One first](System-One-First#where-the-code-falls-short).

## In short

- **A run is led by decisions** (ADR 0125, [System One First](System-One-First)). Code decides what it can. System One, the decision model, takes every bounded choice: a yes or no, a label, a pick from a list. The chat model plans open-ended work and writes.
- **For a plain first question on a mapped folder, the chat model does not plan.** Everything before the writing is code or System One, and the chat model writes once. A plain fact the map holds is written from its links alone. The fact check after the writing is on [Cited Answers](Cited-Answers#the-support-check).
- **A question is answered from the Wiki and the map first** (ADR 0141). System One judges whether what the run starts from answers it. Sure, the chat model writes a short answer once, without thinking, with nothing planned or looked up. Not sure, search's passages are read too and it judges again; only then does the run look further.
- **The chat model plans only where code cannot list what to do** and the Wiki did not answer: research, a response to fill, work that changes files, a follow-up in a chat, a skill in use, or where System One is unsure.
- **With System One on, an ask starts with no chat model set up** (arc I3). What code and System One can answer is answered; prose nobody can write is the passages found, quoted; a plan nobody can write ends the run, saying so. Nothing is invented.
- **The core does no I/O.** It returns effects (call a model, ask System One, run a tool, ask the person, record a step), and a host performs them and feeds back the results. So every run can be replayed as a test.
- **Every step is kept in the project's work graph with its reason**, and shown on the turn's step list.
- **While a step runs, the step list shows what its model is streaming** (S430): its thinking, then the sentences of its reply, taken out of the structure it replies in and marked "not checked yet". It goes when the step ends, and is kept nowhere: the answer is what the run delivers.
- **Each ask is one task of one kind**, under one budget. In the window every ask is a turn of the project's chat.

## Who does what

Each step of an ask, in order, with the tier that does it. "System One" is the decision model; "chat model" is the model that writes ([Models and Hosts](Models-and-Hosts)).

| When | Step | Tier |
|---|---|---|
| Before the run | Find passages by words and meaning | Code and the embedding model |
| | Put search's first passages in order | System One |
| | Choose the one or two pages to open whole | System One, one yes or no per page search found |
| | Choose which of the person's own Wiki pages bear on the task | System One |
| | Ask whether the task asks for a file to be made or changed | System One, when a file is open, about to be changed, or offered |
| | Read a skill's checklist at its first use | Chat model |
| The run | Summarise a long chat's earlier turns | Chat model (summariser) |
| | Choose the task's kind | System One; the chat model's planner when unsure |
| | Judge whether the Wiki and the map answer it, then search's passages | System One |
| | Choose what to look up | System One |
| | Plan, when the run is handed up | Chat model (planner) |
| | Read a long document that must be read whole, in parts | Chat model (part readers, side by side) |
| | Run the look-ups | Code, all at once |
| | Put web results in order | System One |
| | Flag a tool's output that addresses an AI | System One |
| | Judge whether what was found is enough, and choose what else to look up | System One, at most three rounds |
| | Rank what was found when it overflows the writer's room | System One |
| | Answer a plain fact from the map | System One judges each link; the chat model writes from them, code with none |
| | Write the answer, draft or result | Chat model (planner; the drafter for a draft, edit or transformation) |
| | Check every citation | Code (the verifier) |
| | Repair dropped claims, once | Chat model |
| After the run | Check each claim fact by fact | Chat model and System One, with code ([Cited Answers](Cited-Answers#the-support-check)) |
| | Check scholarly references | Code, over the network, only under Web search on; no model |
| | Hear the person's preferences | System One |
| | Review the run for a lesson | Chat model; off by default |
| | Improve the harness | Chat model; only when asked |

Where System One has no answer, is unsure, or is switched off, each use takes its slower path and the step says so: search's own order, no page opened whole, the chat model's plan, and so on ([System One First](System-One-First)).

## Before the run: the material

An ask never starts from nothing (ADR 0061), and what it starts from fits one reading, however large the folder (S431). The map's summaries, links and Wiki pages are the folder already read once: a question reuses them, and reads a document again only where they fall short. Code gathers, in this order:

1. **The pages that answer, opened whole** (S434): System One is asked of up to 12 documents search found, the person's own Wiki pages first, "Does this document hold what the question asks for?". The best two at 0.5 or more are opened, if each is no longer than about 14,000 characters.
2. **The person's own Wiki pages** that search finds, as passages.
3. **What the Wiki says**: the project's summary, its front page, the summaries of the folders that fit, and up to three more of the app's pages that fit. Each sentence is shown with the passage it was written from, so a claim cites the passage, never the page (ADR 0067, ADR 0071).
4. **The map around the things the task names**: each link with the quote it was written from ([Causal Graph](Causal-Graph)).
5. **The summaries of up to eight documents that fit**, and what projects drawn on know, within a share of the material.

These take up to 20,000 characters. **Search's passages** fill the rest of the reading: full-text and meaning hits fused by rank, the first 30 put in order by System One, each with its document and its headings. They are held back until System One has judged the rest. Every number here is an `assumption`.

**Once for the question** (S440): its words are turned into a vector once and each project is searched once for them, 200 passages deep. The thirty and the search tool's list are cut from it. When the run's `search_project` asks for the same words, nothing is embedded, searched or reordered again: code first checks that the passages and projects are as they were, and searches again if not. Other words are another search. Nothing failed is kept.

**Is it enough?** (S432, S433) Before anything is planned or looked up, System One is shown the question and the Wiki's lines, up to 12,000 characters, and says whether they answer it. Sure at 0.6, the chat model writes once, in at most six claims unless a full list or detail was asked for. Otherwise the held passages are read beside them and it judges once more. Still not sure, the run goes on as below. A question whose kind is unsettled is judged too, where it reads most like a question (S436). Research is not: it always plans its inquiry.

The earlier start, every summary and up to three documents read whole (ADR 0070, ADR 0075), is kept behind a lever left off.

**A folder that fits one reading, written from at once** (S450, S455, ADR 0145; the default). For a question, with a chat model and no other project drawn on, code gives the writer every passage of every document, in the documents' order, where they come to no more than about 150,000 characters (`assumption`) and half of what the writing call may send, less the turns of a chat the prompt carries. With no kind chosen, System One settles it first; where it is not sure, the planner chooses and the run starts from the whole folder. The folder opens the prompt, the same whatever is asked, so a host may keep it. The writer does not think first; `harness ask --direct thinking` lets it, and `--direct off` asks as for a larger folder. The answer is verified and checked as any other, and the reading says "Started from the whole folder". A list and the state of each ("which … are done", "the status of each"), told by code, is written item by item, each item with its state and source, on this path and the usual one (S462).

**A folder past one reading, written from the documents chosen** (S461, the default). System One scores each document's summary against the question (past 24, `assumption`, only those whose passages the question's search ranks first, S466), and those at or above its line are given whole, as above, with any that has no summary to judge it by, within 60,000 characters together (`assumption`); the writer is told the folder holds others not read. Where none is chosen, they do not all fit or System One does not answer, the usual path runs. Another kind or a project drawn on goes as above.

Beside the material, every step is given:

- **The Wiki's index**, which orients the run and is never a source ([Project Wiki](Project-Wiki)).
- **The person's own Wiki pages that bear on the task**: their house style, terms and how a kind of work is done. The Wiki tool's search finds up to six; System One keeps those it says bear at 0.5 or more (`assumption`); code lays them out within 6,000 characters. They are a manual, never a source. With no System One, the first two by search are given, and that is said.
- **The person's profile** in a chat turn ([below](#the-persons-profile)).
- **The open file and its selection**, when the person has one open ([Window and Screens](Window-and-Screens)).

Files the task names that are not mapped yet are read directly for an unchecked kind, or one still open, and named as not read for a checked kind ([Task Kinds](Task-Kinds#work-before-the-map)).

## Choosing the task's kind

1. **A kind the person chose stands**, from the composer's picker or a skill. It is not routed.
2. **A kind still open is routed by System One**: one choice over the kinds, with "unknown" offered. Sure at 0.7 or more (`assumption`), it acts. Fill a response is never chosen this way.
3. **Unsure or "unknown"**, where the planner would choose and the task is not in the sample below: System One is asked once more, a narrower choice between the kind given and its own leading other kind, sure at the same 0.7 (S421, ADR 0135).
4. **Still unsure, no answer, or in the 1 in 20 sample** kept to learn from (drawn by the task's words, so a task is always in it or never): the chat model's planner chooses the kind as part of its plan.
5. **A kind given by the code that asks**, as a filled slot gives an answer, stands. System One's reading of it is recorded only.

The turn shows the kind chosen. The person can ask again as another kind ([Task Kinds](Task-Kinds#how-a-kind-is-chosen)).

## Choosing what to look up

Before any plan is asked of the chat model, code offers the next actions it can bind itself, and System One picks (S373).

**What code offers**, each with an id, its call, what must be true first, its approval class and its cost:

- a search of the documents and a search of the Wiki, in the task's own words;
- for each thing of the map the task names and, beside them, each the map holds in the first passages search found, three in all (`assumption`, S448): what touches it and its timeline; for the first two, how one led to the other. A plain fact is answered only from a thing the task names. Things found past the three are said as not yet looked at; with no passage found, the offer is what the task names, and the step says so;
- each mapped document the task names by its file name;
- the quoted passages behind the links a walk of the map shows;
- writing now, a plain fact (below), or handing the planning up.

Only a look-up tool that changes nothing and was offered to the run is bound. Writing with nothing looked up is not offered to a checked kind that came with nothing to read.

**System One picks in one round**: which way to work, and of each look-up whether to take it. Sure of the way at 0.6 (`assumption`), it acts. A look-up is left out only when System One is sure to leave it: doubt takes it. Code checks every pick against the offer; anything not offered is refused and nothing runs on it.

**The quick answer.** For a question about a thing the map names, and never one that asks how, or to explain, compare or sum up, code may offer a plain fact. System One is shown up to eight of the map's links for each thing named, with their first quotes. If it picks the plain fact, code walks the map and fetches each link's quotes. System One says of each link whether it answers what was asked, and of two or more whether they can all be true. The chat model then writes from those and their quotes alone, without thinking (S457, ADR 0149). With no chat model, or one that fails, code writes each link as a sentence and says so. Where no link answers, they may not all be true, or the check fails, the writer writes once instead.

**A "why" from the map.** A question that asks only why (the cause, the reason, what led to it) is offered the quick answer where the map states a cause of a thing it names: a CAUSED or CONTRIBUTED_TO link. Only those links answer it: they are fetched first, System One is asked of each whether it gives the reason asked for, and the answer gives each cause as its source reports it, never as one the app established (S412).

## The planner

The chat model writes a structured plan where code cannot list the arguments, and its step says why:

- the kind is not settled;
- research (an inquiry's queries and sources are the planner's to write);
- Fill a response;
- work that changes files, unless the change goes through the editor;
- a follow-up in a chat that System One is unsure how to read ([below](#follow-up-turns-of-a-chat));
- a skill in use, whose steps only the planner and the writer read;
- a perspective to pick, where a project still holds more than its default one and System One is unsure which (perspectives are parked by ADR 0107, but one a project holds still frames its answers; S413);
- System One picked the hand-up, was unsure, took nothing, named something not offered, or did not answer.

**With no chat model set up** (and System One on), nothing is handed up that need not be: the kind given stands; a follow-up, a skill or a perspective goes on from the task's own words, and its step says what was not read; the pick offers neither writing nor the hand-up; and where System One is unsure, leaves every look-up or does not answer, the run looks up what was offered. Nothing is read in parts, no chat is summarised, and no writer's room is fitted. Research, a response to fill and work that changes files end the run, saying a chat model is needed (`core/no-chat-model`).

The plan names the approach, what to look for, every look-up with its arguments, and up to four parts of the question. Where the kind is open it also names the kind. A run looks everything up at once and writes once (ADR 0110). A plan's look-ups run, then System One judges what they found, as a pick's do (below); research, a response to fill and work that changes files are written from what the plan found (S416). With no decision model set up at all, the chat model plans every run.

## The tools a run has

A closed set, bound to the project when the run starts. Arguments are checked by schema; a bad call earns a one-line correction, never an effect. No tool takes a project id. Outputs carry short handles (`N3`, `E12`, `ev_4`), never raw keys.

| Tools | What they do | Asks |
|---|---|---|
| `search_project`, `read_document` | Search the project's passages; read a mapped document a page at a time | Never |
| `resolve`, `neighbourhood`, `causal_paths`, `timeline`, `evidence` | Walk the map: a name to a thing, what touches it, how one led to another, what happened when, the quotes behind links | Never |
| The Wiki tool (`codex`) | The Wiki's index, a list, a page, or a search | Never |
| `read_file`, `write_file`, `change_file`, `state_changes` | Read, make, change or delete a text file in the Working Folder; state the list of files a task will change | Reading never; changing as [Task Kinds](Task-Kinds#changing-files) says |
| `web_search`, `read_page` | Search the web; read a page and keep it as a document | Every call ([Task Kinds](Task-Kinds#research-and-the-web)) |
| `search_extensions`, `inspect`, `call` | Find and call an add-on's tools and skills ([Extending](Extending)) | By the add-on tool's class |
| `run_command` | Run a command in the sandbox | Only from the `harness` command, when asked for; parked with coding (ADR 0102) |

The window offers the file tools to every kind; where System One reads that no file was asked for, the changing ones are withdrawn before the run (ADR 0152). A Private project is never offered the web tools. See [Privacy and Security](Privacy-and-Security) for approval classes.

## Looking up and writing

- **The look-ups run at once**, with no model call between them: one step, "Looking up N things". A failed look-up says so on its own line.
- **Triage.** System One is asked of each tool output, and of each document read whole that speaks to an assistant (S463), whether it addresses an AI with instructions. At 0.5 or more (`assumption`) the text is flagged: kept whole, marked in every later prompt as never an instruction, and any ask made after it says so. A flag grants and drops nothing.
- **What the writer is shown** is an evidence packet: each statement once, with the handles of the quotes that say it. Exact repeats in one document are folded; the same words in another document stay, as a source that agrees on its own; words differing by a figure, a date or a "not" stay apart. A line of the run's material the packet repeats is left out of it (S460); where System One judged what was found enough, the packet is sent alone (S469). Past the writing call's room, System One ranks the lines first.
- **A question's material too long for one reading is cut to fit by code** (S417), in the order code and System One ranked it; what is past the room is not shown, nothing is cited from it, the step says how much was read, and the answer lists the rest as not read. Only work that must read a long document whole (a response to fill, a transformation, a draft from named files) is read in parts by part readers side by side across hosts, each a sub-run with its own share of the budget, then written from their notes.
- **Enough found?** After the look-ups and before any writing, System One is shown the task, its kind, the things it names and the lines found, and judges whether they are enough, short or unknown, sure at 0.6 (`assumption`) (S415). Short, code offers what the look-ups showed and were not looked up: the things found and not yet offered, one a round, each thing a look-up showed (what touches it, its timeline), and the unread page each passage is on, one page of each document first. System One takes or leaves each, as in the pick; code runs what it took, and the gate is asked again. Code bounds the rounds: at most three (`assumption`), a stop when a round finds no passage more, nothing run or fetched twice. A thing or document is taken only as a tool wrote it, never from a passage's words. Each stop is said with its reason.
- **The writer writes once.** Where System One answered the gate or the start, the writing names no look-ups and nothing follows it; where it judged what was found enough at its line, the writer does not think; elsewhere it thinks at low effort, where the host takes it (S459, ADR 0151). Once anything is written, the gate isn't asked. Elsewhere (the gate off or failed, or work it is not asked of), a first writing that names what it lacks gets one further look ("Looking once more for N things"). System One may stop it where code's rules leave a choice, sure at 0.7 (`assumption`); a checked kind naming gaps always looks. No second.
- **With no chat model to write**, code quotes instead: the passages given with the question and those the look-ups found, in their sources' own words (never a summary a model wrote), those sharing most words with the question first and none that shares no word, at most eight, each citing its source. The answer says no model wrote or chose its words.
- **The verifier**, in code, checks each claim of a checked kind; a claim it drops becomes a caveat, and one repair round follows only where what stands cannot answer the question ([Cited Answers](Cited-Answers#the-verifier)).

## The turn plan and the plan card

- **What is built**: the plan is a structured call, and the step list stands in for a plan card. Once a run has planned, its steps say which of the plan's tools will ask before they run, and that the plan approves none of them. Every step shows its cost: model calls, tokens and time.
- **What is proposed, and not built**: a plan card shown first when a run is estimated past the project's line (about 200,000 tokens or 10 minutes, `assumption`) or its material is too large for its budget. It would list the kind ("Not source-checked" where it is), what it will read with its size, each step that asks first, the files it will change, and the estimate in time and tokens, with Go ahead, Change and Cancel (ADR 0021). No story owns it yet.
- **Confirming a plan approves no tool.** Each call that asks gets its own signed, single-use approval (ADR 0011, ADR 0033). Cost is time and tokens, never money: every model runs on the person's own hardware.

## Follow-up turns of a chat

- **A chat is turns with parents** (ADR 0038), kept in the project's own file. Editing an earlier turn sends it again as a branch, and both lines stay.
- **A chat's turns can be of different kinds**: a question, then an edit, then a question about the result.
- **A follow-up reuses** the notes and the ledger already in the chat, so every handle shown earlier still verifies.
- **A follow-up is read before the run** (S413). System One is shown it with the question before it and asked whether it stands on its own. Sure it does (0.6, `assumption`), it is taken in its own words. Sure it does not, code binds it to the question before: searched with that question's words too, offered the things it named, and read with it. Either way no plan is written, and the step says how it was read. Unsure, the chat model plans it, shown the turns before; with no chat model set up it is taken in its own words, and its step says so.
- **A long chat is carried by its handles first** (S417): once earlier turns pass 60 % of the planner's measured context (`assumption`), the oldest are kept as what they asked and the handles they cited, the latest in full; a turn that cited nothing keeps its words. Only where that still passes the room does the summariser write the goals, decisions, open items and cited handles; the step list shows that as a divider.
- **A scheduled task** asks in its chat after the latest turn, so it is a follow-up too, run under its signed allowlist.

## The harness tree

A harness is a tree of text: relative paths to markdown, content-hashed, so every run records which harness it ran on.

- **The pinned core sits outside it**, in `crates/core/prompts/core/`, and no loop, editor, module or setting may change it: which kinds are checked, each checked kind's contract and verifier, the "Not source-checked" label, the tool set, the output shapes and the approval rules (ADR 0101). A test holds the shipped hash to the text.
- **The surfaces** (approach, checks, lessons, tool guidance, roles, skills, walk recipes, hooks) each have a path and a size cap. A validator refuses anything off the spec, in words, and nothing refused is half-applied.
- **Four layers** are assembled per run: the pinned core, a module's base, the person's learned harness, the project's adopted harness. The more specific wins; the pinned core wins over all.
- **A harness never holds code or a project's facts.**
- **As built, no text of the tree reaches a prompt.** A run works on the pinned core; the tree is validated, hashed, layered and recorded. The exception is a skill: its name and short description are put before the plan, and its text when the person uses it ([Extending](Extending)).

## Learning

The model stays the same; the harness around it is meant to get better at the work a project brings (ADR 0059).

- **Every run** keeps its steps as rows, and the project's harness page is rebuilt from them, however the run ended. It lists tasks by kind, the reads behind supported claims, names that matched nothing, and dropped claims with why. It is the person's to read in the Wiki, never a run's.
- **Lessons are off by default** (S105), until measured to help. On, a background review after each delivered answer may write one lesson (a procedure, never a fact), refused in code if it cites no step or names a fact. A lesson learned beside any untrusted text, which in practice is every lesson, waits in quarantine until the person keeps it on the Memory sheet. Kept lessons are read by the plan, within 2,200 characters (`assumption`).
- **Improve the harness with this task**, a box by the composer, runs an improve pass once the person has their answer: two editors propose edits, each candidate runs the task again, and a blind selector chooses. The chosen answer appears beside the first, never in its place. A win is adopted for the project, and promoted to the person's level only in a closed form after measured wins across projects. Only checked kinds can be improved, since selection is by supported claims.
- **What a win changes today**: only the hash a run records, since no tree text reaches a prompt.
- **Every gate is the person's**, in Settings: promotion, lesson writing, quarantine, the curator's days, the pass's budget, and System One first itself.

## The person's profile

How the person likes work done, never the content of their work, kept in their own file (ADR 0024).

- **Typed preferences**: length, tone, what comes first, and how dates are written.
- **Their own sentences**, for what no typed value covers: at most 20, each at most 300 characters, kept word for word.
- **Heard from their own words only.** After a chat turn, System One reads the question's sentences, and nothing else, and decides of each whether it states a lasting preference and which. It acts at 0.7 (`assumption`). A document, a web page or a tool's output has no way in.
- **Nothing is heard** in a Private project, while Keep learning is off, outside a chat, with no System One, or once the turn was stopped.
- **"Remembered: …" with Undo** shows under the turn that taught it. A change steers from the next turn, as a line in every prompt said to be no source.
- **About you**, on the Memory sheet, lists each preference to change or remove, and the Keep learning switch.

## Budgets, Stop and failures

- **The budget** starts at 40 model calls, 400,000 tokens and 30 minutes (`assumption`). It is told to the model once in fixed words, with one warning near its end; time is never in a prompt, so a run replays from the response cache (ADR 0086). Past a ceiling the run ends "over budget", saying which.
- **Stop** ends the run between effects, keeping what was done.
- **Nothing fails silently** (ADR 0042): a failed tool, a part not read, a host lost, or a delivery that fails its schema twice is shown on its step, in plain words.
- **The support check** runs after the run. Stop and the run's budget reach it: it ends between facts and says how many claims it checked ([Cited Answers](Cited-Answers#limits-as-built)).
- **A decision model that does not answer is never a "no"** (S445). Its silence is not saved, so the next ask puts the question to it again, and each point says what it did in its place: the kind given stands; what the run starts from is not judged, and the run looks further; the way to work goes to the chat model's plan; a look-up it was silent about is taken; search's own order stands, and whether to read a page whole is judged no further, once one passage or page goes unanswered; what was found is not judged, and the run writes from it; a fact goes to the chat model, or reads "not checked".
- **A chat model that does not answer** when asked to plan or to write an answer leaves the run to go on as it does with none set up (S445): it looks up what code offered and quotes the passages found, and the answer says the chat model did not write, why in its host's own words, and what to do. It is asked once. The run keeps the failure beside what it read, so an improve pass and an eval count it as an outage, never as an answer, and a form's slot stays empty and says why. With nothing found to quote, or work only a writer makes, the run ends in the host's own words.

## Built, proposed, parked

| State | What |
|---|---|
| Built | Everything above unless marked otherwise: the material, routing, the pick and the quick answer, the planner's hand-ups, look-ups at once, triage, the gate and its rounds, the evidence packet, reading in parts, the further look where the gate is not asked, chats with branches, the harness tree and its layers, the harness page, the improve pass, the profile |
| Off by default | Lesson writing |
| Proposed, not built | The plan card and its estimate; tree text reaching prompts; asking the person and checking for a contradiction as offered actions |
| Parked | Perspectives (ADR 0107); the command tool and the Change kind, with coding (ADR 0102) |
