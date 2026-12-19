The words the app, the code and this wiki use, one or two lines each, with the page that says more. A word in a
code span is the name the code uses.

## The product and the work

**Causal Companion**: A desktop app for office work on local models, for one person on their own computer
([Goals](Goals)).

**The aim**: Near frontier levels of intelligence and speed with sovereign AI: a result and a wait near those a
frontier hosted model would give, from open-weights models on hardware the person controls ([Goals](Goals#the-aim)).

**Sovereign**: Run by the person, on their own hardware: no hosted model, and no server of the product's own.

**Harness**: Everything around the models that makes them do the work: the loop, the tools, the graph and the
Wiki, the rules. Also the product as a whole.

**`harness` command**: The command-line app built on the same crates as the window, for mapping, asking,
evals and settings without a window.

**Project**: One or more folders, one of them the Working Folder, with what the app knows of them, kept in one
encrypted file.

**Working Folder**: The one folder of a project where the work lives, and the only one the agent's file tools
change.

**Working Document** (also the open file): The file of the Working Folder open at the centre of the window
([Window and screens](Window-and-Screens)).

**Shared, Private**: A project's level. Every project is Shared unless the person marks it Private; a Private
project's material goes only to hosts trusted for Private ([Privacy and security](Privacy-and-Security)).

**Draw on**: A project reading another of the person's projects live, without mapping it again.

**Task kind**: What sort of task a turn is, which sets the rules that bind it: Answer, Research, Fill a
response, Draft, Edit, Transform, Organise files, Chat ([Task kinds](Task-Kinds)).

**Checked kind, unchecked kind**: A checked kind (Answer, Research, Fill a response) cites and verifies every
claim. An unchecked kind delivers without that check and says **Not source-checked**.

**Skill**: Written know-how for a kind of work, such as answering a tender. Its scripts are never run
([Extending](Extending)).

**Module**: A data-only domain pack: kinds of thing and link, extraction framing, reference pages, document
types ([Extending](Extending)).

**Document type**: How a kind of document is recognised and read, and the template a written one takes.

**Add-on server**: A sandboxed MCP server whose tools the agent can call ([Extending](Extending)).

**Tracked change**: A change to a Word file kept as a suggestion to accept or reject; the agent's changes
arrive this way ([Office documents](Office-Documents)).

**Angle** (shown as Perspective): A point of view an answer takes, offered by a module. Parked by ADR 0107,
still on in code.

## What it knows

**Map**: As a verb, to read a folder into the graph and the Wiki ([Reading a folder](Reading-a-Folder)). As a
noun, the result, and the graph as the person sees it.

**Passage**: A short piece of a document's text, at most 1,600 characters, cut at blank lines or sentence ends.
The unit search finds and a claim cites.

**Part**: A run of whole passages, up to 12,000 characters, that the chat model reads in one call.

**Causal graph**: The things a project's documents name (people, organisations, events and other kinds) and
the links between them, each link with a reason and a quote ([Causal graph](Causal-Graph)).

**Evidence**: A span of a source's own words. The only thing a checked claim may rest on.

**Base ontology**: The kinds of thing and link every project's graph has before any module adds its own.

**Category**: A kind of link a folder adds to its ontology: proposed by the chat model, admitted or refused by
code.

**Proposal**: A link the evidence does not yet bear out, kept with its reason instead of written as a link.

**Wiki** (`codex` in code): What the project knows and how the person's work is done, in pages written by maps,
the agent and the person. A page the app wrote is never evidence; a page the person wrote is a document, cited
like any other ([Project Wiki](Project-Wiki)). Its search tool is "the Wiki tool".

**Chapter**: A stable part of the graph, small enough to read whole. Its **digest** is a Wiki page the chat
model writes.

**Index**: The Wiki page a run reads first: what the project holds, what was read and what was not.

**Know-how page**: A Wiki page saying how work is done: house style, boilerplate, standing instructions.

**Summary**: A document's summary, each sentence resting on a quoted passage; a folder's, built bottom up from
its documents'.

## Reading a folder

**Reader**: What decides which passages a map reads, in what order and how closely
([Reading a folder](Reading-a-Folder)).

**Skim**: System One's pass over every passage in a map, one request a passage. Its answers are the passage's
**skim card**.

**Statement**: A sentence of a document, or a clause of one, that System One is asked about: what came of it, and who,
when and where.

**Cause to check**: A cause System One found and was not sure enough of to draw. It waits in the window for the
person's yes or no.

**Reading** (the close reading): The chat model reading the parts that code and System One left over into things and
links, each with a quote. Also called extraction.

**Focus**: The map's step that classifies links by decision: System One says what a passage states of each pair
of things near each other, and code writes a link or keeps a proposal. Never a cause, which is found before it.

**Locate**: A System One question that returns the exact words of a text that answer it; code checks the span
against the source.

**Joining**: Deciding that two events, or two people or organisations, are the same; unsure pairs stay two and
are listed for the person.

**Put off** (deferred): Work a map leaves for a later map, kept with its reason. Nothing is set aside for good.

## Asking

**Ask**: A question put to a project; also `harness ask` ([Asking](Asking)).

**Run**: One pass of the agent loop for a task, from the material to a delivered result. The core does no I/O:
the host performs each call it asks for, so a run can be replayed.

**Turn**: One message and its answer in a chat. Every question asked in the window is a chat turn.

**Pick**: System One choosing the run's way and look-ups from those code offers, in place of a plan.

**Plan**: The chat model's typed plan of what to look up, written when the pick cannot act.

**Quick answer**: A plain fact the map holds, written by the chat model from the links that answer it and their quotes alone; by code where no chat model is set up.

**Writer**: The chat model's call that writes the answer from a packet of the evidence found.

**Verifier**: The check in code that every claim of a checked kind cites only what its run was shown
([Cited answers](Cited-Answers)).

**Support check**: After the verifier, each fact of each claim checked against its passages, by code and System One first;
a failing claim is corrected once, then marked.

**Handle**: The short name a passage, thing or link is shown under, which a claim cites.

**Triage**: System One marking fetched text that addresses an AI. It flags, and never drops the text.

**How this answer was made**: The panel beside a checked answer: its checks, the sources of each claim, what it
read, which models answered.

## Models

**Model host**: An Ollama, SGLang or vLLM server the person runs, here, on their network or over HTTPS
([Models and hosts](Models-and-Hosts)).

**Host pool**: Every model host the person added, used as one.

**Role**: A job the chat model is given: planner and answerer, part reader, extractor, summariser, checker,
drafter. The harness asks for a role, never a model by name.

**The chat model**: The model for open-ended work and prose; Qwen 4 in the team's setup. In the four roles it
is **System Two**, which invents: a specialist called for genuinely new reasoning, missing categories, complex
plans and prose, which hands control back after a bounded piece of work ([System One first](System-One-First)).

**System Zero**: Code, in the four roles: it executes rules, look-ups, candidates, permissions, tools, evidence
checks and limits, and no model is used where it suffices.

**System One**: The decision tier, between code and the chat model: a decision model answers bounded questions
about a text in one pass, with probabilities, and writes nothing ([System One first](System-One-First)).

**Decider v1.3**: The System One model, 27B, from Perplexity. `pplx-decider-flash` is its named fallback.

**Decision service**: A server of its own that serves the decision model and nothing else.

**Line**: The probability a decision must reach before it acts. Every line is fixed in code and tagged
`assumption` until measured.

**The inversion**: The work that moves the thinking the chat model does today on the main paths to code and
System One, removing the replaced calls rather than adding a decision beside them ([The inversion](The-Inversion)).

**Admissible action**: A next step code can run, with its arguments bound, offered to System One after each
observation; System One chooses among them, and the chat model may only propose new ones.

**Call-site ledger**: The list of every place the chat model is called, each with its reason, its replacement
and the normal path it should take.

**Path test**: A functional test that asserts which model role was called, in what order and why, often with a
chat model that refuses every call, so a call that should have gone fails the test even when the answer is right.

**Slower path**: What a use does when System One is unsure, says "unknown" or does not answer: a closer read,
the chat model, or the person.

**Embedding model**: Qwen3-Embedding 0.6B, inside the app, turning text into vectors for search by meaning.

**Model worker**: The sandboxed process, with no network, that runs the embedding model.

**Response cache**: Saved model replies, found by the request and the model alone, so the same call is answered
once; kept 60 days.

## Safety

**Egress gateway**: The one place every outbound call leaves through ([Privacy and security](Privacy-and-Security)).

**Outbound log** (shown as What left this computer): Every outbound call, blocked ones included.

**Trusted for Private**: Said of a model host the person lets read Private projects.

**Parser worker**: The sandboxed process, with no network, that reads a file into text.

**Approval**: The person's yes to one call that sends outward or changes something; single use (or one
task's list), and it fails closed.

**Backup**: The copy made beside a file the first time the agent changes it.

## How we work

**Epic**: A large outcome, made of stories ([Backlog](Backlog)).

**Story**: One change with checkable acceptance criteria, named by a global id such as S394. A commit names its
story.

**Arc**: An ordered set of stories with one aim, built in one go without pausing ([How we work](How-We-Work)).

**ADR**: A decision record, numbered, such as ADR 0125. A change of decision lands as a new ADR that supersedes
the old one ([Decisions](Decisions)).

**Story states**:

- **Proposed**: written and agreed, not started.
- **Active**: being built.
- **Built**: committed with its tests; not yet reviewed, or criteria still open.
- **Verified**: reviewed, and every criterion passed.
- **Parked**: kept behind a switch left off, with the ADR that parked it. Never deleted.
- **Removed**: withdrawn, with a line saying why; the id is not reused.

**`assumption`**: The tag on anything that rests on a guess not yet validated, such as a line or a cap.

**The gate**: `cargo xtask gate`, the full set of checks run once at the end of an arc
([Testing and evaluation](Testing-and-Evaluation)).
