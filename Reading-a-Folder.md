How Causal Companion reads a project's folders into a [causal graph](Causal-Graph) and a [Wiki](Project-Wiki): a **map**. This page goes through a map step by step as it is built, and says which tier does each step: code, System One or the chat model ([System One first](System-One-First)).

## In short

- **A map does only what is quick, and depth comes at question time** (ADR 0153, arc F1, on the code's `fast_prep` branch): it reads the files, indexes the passages, makes a card for each document and writes the graph and the Wiki from the cards ([below](#the-fast-map)). The deep map, every document read in depth, is parked behind the `deep-map` lever; the steps below are its. A map shows its progress and can be stopped.
- **Each step goes to the lowest tier that can do it** (ADR 0125). Code parses, chunks, finds candidate things, plans, checks and writes. System One makes the bounded decisions: the skim, document types, what each candidate is, focus, Locate and joining. The chat model does the open-ended work: reading what code and System One leave over, summaries, category proposals, chapter digests and Wiki overviews.
- **Where System One is set up but does not answer, nothing goes to the chat model in its place.**
- **A map never changes a source file.** What it learns goes into the project's own file and the Wiki's folder.
- **A later map reads only what changed**, and a call asked before is answered from the response cache (ADR 0131).
- **Nothing is set aside for good** (ADR 0126). What a cap or Stop leaves is kept and taken up by the next map.

## The fast map

The default since arc F1 (ADR 0153; built, not yet measured). After the files are read, cut into passages and
embedded (steps 1 to 3 below), the map:

1. **Cards** (S473): a card for each document, by code, with no model: its kind and title, headings, an email's
   sender, recipients and subject, the dates, names, amounts and files it names, its key phrases and its key
   sentences, quoted. Made again only when a document of the folder changes.
2. **Labels, beside the topics** (S474, S475): System One says, eight cards at once, whether each holds
   decisions, actions, dates, causes and problems, and what each name on it is; meanwhile code groups the
   documents into topics by meaning and finds those near each other, and an email the one it replies to.
3. **The graph** (S476): each person, organisation and place System One typed, and each date and amount, with its
   place in the document as evidence, under the card's own part.
4. **The living Wiki** (S477): pages written by code from the cards ([Project Wiki](Project-Wiki)).

The report gives each step's time; with no System One the cards stand unlabelled, said. A question's
documents are read in depth by System One beside its answer, never delaying it, and marked only once read through (S479);
what is found joins the graph and the Wiki's pages (S480); with nothing asked, `harness deepen` reads the most
linked documents in depth, a batch at a time, any question stopping it (S481).

## The steps of the deep map

Each step waits for the one before, but two (S426): in a map the person starts, steps 10 and 11, which are the chat model's, run beside step 13, which is System One's. Steps 4, 6, 7 and 13 ask System One about up to eight passages side by side (`assumption`), and what they find is written in the passages' order. A Stop gives up the requests still out; none that was answered is asked again. The window's progress line and `harness map` name the step being worked.

| # | Step | Tier | What it does |
|---|---|---|---|
| 1 | Find and parse | Code, in the parser worker | Walks the folders, hashes each file and parses the new or changed ones |
| 2 | Passages | Code | Cuts each document's text into passages and indexes them for search by words |
| 3 | Embed | The in-app embedding model | One vector per passage, for search by meaning |
| 4 | Skim | System One | A card for each passage, which orders the reading and puts off what it scores low ([below](#the-skim)) |
| 5 | Document types | System One | Suggests a type for each file, where the project holds types |
| 6 | Things | Code, then System One | Code finds candidate things in each passage; System One says what each is ([below](#things)) |
| 7 | Causes, then who, when and where | System One, with code | What led to what, as each document states it, asked of its statements ([below](#causes)); then what each person, organisation, place and date is to a statement ([below](#who-when-and-where)) |
| 8 | Estimate | Code | The files and characters left for the chat model to read, the time and the tokens. Shown, never waited on |
| 9 | Extract what is left over | The chat model, then code | Reads only the parts holding a passage steps 6 and 7 found too little in. Code checks what comes back and links the same person or organisation named twice |
| 10 | Summarise documents | The chat model | A summary of each document, each sentence resting on a quote |
| 11 | Summarise folders | The chat model | Each folder from its documents' and subfolders' summaries, up to the whole project |
| 12 | Categories | The chat model proposes, code admits | The folder's own narrower kinds of link, offered to focus in the same map ([Causal graph](Causal-Graph#categories-that-grow-with-the-folder)) |
| 13 | Focus | System One, with code | The links the folder's own categories name, and what stands between two names: what each passage states about pairs of things, and where it says it ([Causal graph](Causal-Graph#proposals-and-links)) |
| 14 | Join events | System One | The same event told in two documents becomes one ([Causal graph](Causal-Graph#joining-the-same-events)) |
| 15 | Across projects | System One | The same person or organisation in two Shared projects ([Causal graph](Causal-Graph#across-shared-projects)) |
| 16 | Write the Wiki | Code, with the chat model for digests and overviews | Each document's pages as it is read, then chapters' digests, the Wiki's pages, the front page and the index ([Project Wiki](Project-Wiki#what-a-map-writes)) |

The map's report ends with how far the passages have come: how many are indexed, skimmed, looked at for things
and links, put off, waiting and failed.

Some maps run fewer steps:

- **Neither a chat model nor System One set up**: the map ends after step 3, before the skim.
- **System One with no chat model**: the map runs; what is left over for reading, the summaries, the categories and the Wiki's prose wait for a chat model, said.
- **A chat model with no System One**: nothing is skimmed and the chat model reads every part, as step 9 describes.
- **A map the app starts on its own**, when a mapped project is opened, reads new and changed files (steps 1 to 10 and 13) and writes the pages, its chat reading held to the month's budget ([below](#budgets-and-caps)); it takes up a share of what is put off or waiting, and with nothing new asks no model.
- **System One first switched off**: the chat model reads every part, and things, causes, categories, focus and joining are skipped.

## Finding and parsing files

- **The walk** goes through each of the project's folders up to 16 levels deep. It skips hidden files, Office lock files (`~$report.docx`), `Thumbs.db` and `desktop.ini`, dependency and build folders (`node_modules`, `target`, `vendor` and the like) and any `Backups` folder. It skips the app's own pages in the project's Wiki, but reads the pages the person wrote there (ADR 0123, [Project Wiki](Project-Wiki#the-persons-own-pages-are-documents)).
- **Links**: in the Working Folder a link to a file or folder kept elsewhere is followed one level. A link inside a linked folder is never followed, nor one that leads back into the folder.
- **Each file is hashed** (SHA-256). An unchanged file is skipped unless its format's reader is newer than the one that read it.
- **The parser worker**: every file is parsed in a worker process, the app's own program started under a sandbox policy that lets it read that one file, write nothing and reach no network. It is ended after 30 seconds or when its answer passes its cap, and the next file is read. Where the worker fails its own check, files are read in the app, and the map says so ([Privacy and security](Privacy-and-Security)).
- **Caps**: 100 MB a file, 200 pages, 1,000,000 characters and 4,000 passages a document. A file over a cap is read in part or not at all, and the map's report says so. Nothing is cut silently.
- **The document's own date and status** are read where it gives them: a `Date`, `Last updated` or `Modified` field near its top, an email's date, a `Status:` field in its first lines.
- **The Working Document**, the Word file the project names as the person's draft, is read as their draft and never mapped as a source.

### Formats

| Format | Read by | What is kept |
|---|---|---|
| PDF | `oxidize-pdf`, pinned | Each page's text in its content order, a page a page, so a citation names its page |
| Word (`.docx`) | The `office` crate | Markdown with headings, numbering, lists and tables. Tracked changes and comments are placed in the text and listed, so a claim can cite one ([Office documents](Office-Documents)) |
| PowerPoint (`.pptx`) | The `office` crate | Slide by slide, a slide a page |
| Excel (`.xlsx`, `.xlsm`) | `calamine` | Each sheet a page, as a table with column letters and row numbers, so a span names its cell (`Costs!C14`). Formulas read as their saved values; a hidden sheet is read and says so |
| Email (`.eml`) | `mail-parser` | From, To, Date and Subject, then the plain-text body |
| Web page (`.html`, `.htm`) | The `ingest` crate | Text only: scripts, styles and comments dropped. Nothing is run or fetched |
| Meeting transcript (`.vtt`) | The `ingest` crate | An utterance a line, with its time and speaker, so a citation names its moment (`00:14:32, Sam`) |
| Text (`.txt`, `.text`, `.md`, `.markdown`, `.log`) | The standard library | As written |

- **Each format's reader has a version**, stored with each document it reads. A newer reader reads its files again at the next map, and the map says so.
- **Not read**: scans (pages with no text layer), source code, CSV, Outlook `.msg`, legacy Office files (`.doc`, `.ppt`, `.xls`) and picture files. A file not read is listed with why. Reading scans is parked behind the `ocr` feature, which only a macOS build can switch on and no default build does. Coding is parked (ADR 0102).

## Passages

- **A passage (a chunk) is a verbatim slice** of a document's text, with its character offsets and page.
- **At most 1,600 characters.** A passage ends after a blank line where it can, else after a sentence, else at a space, and is not cut shorter than 400 characters when a better break lies further on. Passages do not overlap.
- **Every passage is indexed by its words** (SQLite FTS5), so search by words covers the whole folder from the start.

## Embedding

- **Each passage is embedded** in the app's model worker: a sandboxed process with no network. The model is Qwen3-Embedding-0.6B, run on every core of the CPU (S472), downloaded once with the person's yes ([Models and hosts](Models-and-Hosts)).
- **Vectors are kept by the passage's text and the model**, so a folder mapped twice is not embedded twice.
- **With no embedding model downloaded** the step is skipped, and search works by words alone.

## The skim

System One reads every passage once and keeps a **skim card** for it (ADR 0126).

- **One request a passage**, a bundle of yes-or-no and level questions answerable from the passage alone: is it worth the graph, does it state an event or a cause, how important is it, is it on its document's subject, does it need its neighbours or a careful reading, and does it record each link type. On a later map, where the graph holds facts it names: is it new, might it contradict, does it close a gap.
- **By default the skim puts low parts off** (the reader `defer`). A part the skim scores low throughout gets no things, focus or reading in that map. It stays indexed by words and meaning, so a question still finds it, and is kept for a later map. Floors are kept: each document's opening and closing, each top-level section's start, a 1-in-20 sample of the low parts, a tenth of each reading for what was put off. `harness map --reader order` looks at every part, the low ones last. `assumption`: the lines a card is read at.
- **The cards also choose** which passages the focus step looks at and which go to the categories' request.
- **A card is kept** under the model, the questions and the form of what it was asked about, never the extraction prompt or the lines. A new line re-reads the kept cards and asks nothing (S396).
- **No System One set up**: nothing is skimmed and the folder is read in its own order. **System One set up but not answering**: what it has not skimmed is put off, said, and read at a later map. Nothing goes to the chat model in its place.

**Where the reading stands** is one statement wherever it shows (`harness project reading`, the end of a map, under every answer), each count with its unit: documents read, in part and unreadable; passages indexed, embedded, skimmed and read closely; and those not read, once each as put off (with why), failed or waiting. A passage is read closely once System One has looked at it for things and causes, or the chat model has read its part. `assumption`: a passage another build of the decision model read still counts as read.

## Document types

A document type is a kind of document the person defines: a name, how to recognise it, its fields, how it is summarised and the template it is written in (ADR 0012). Types live in the person's library and are copied into each project.

- **System One suggests a type for each file**: one choice among the project's types, or none, from the file's path and its first 600 characters. It runs only where the project holds types.
- **The person's choice outranks it.** The suggestion is shown and acts on nothing (shadow) until 40 of the person's corrections give it a calibrated line.
- **As built, a type does not change how a map reads.** A type's own summary instructions are not used by the map yet.

## Things

Before any chat reading, code finds the candidate things of each passage and System One says what each one is.

- **Code finds candidates by rule**: dates and amounts by their patterns; names as runs of capitalised words; and the clauses either side of a word of time ("after", "before", "following"), each a candidate event. At most 24 a passage (`assumption`).
- **System One says what each is**, in one request a passage: an event, a person, an organisation, a place, a claim, an issue, a task, or no thing of its own. Kept at 0.6 (`assumption`). Dates and amounts are typed by rule.
- **Each thing is kept with its exact words** as evidence, under the passage and the version it was found under, so a changed or deleted source takes it back. An event takes its document's date.
- **Each passage once** under a version (the rules, the questions, the ontology and the model): one looked at is not asked again; a failed request is tried again at the next map, three times at most; a Stop, or a request that failed as the decision model went away, is no try. Up to 400 passages a map (`assumption`). A new version looks again, and its finding replaces the old one's; a passage that leaves the folders and comes back is looked at again.
- **Never a link.** A word of time makes candidates, never a link: coming first in time is never a cause.

## Causes

System One finds what led to what by itself; the chat model plays no part (ADR 0137). It cannot list a page's causes, so the question is turned round (`crates/extract/src/causes.rs`):

1. **Code cuts the text into statements** (`statements.rs`): a sentence, or a clause of one where "because", "so", "which led to", a semicolon or "and" before a clause of its own parts two. A table's row is one statement, read with its columns' names. The statements go to System One **as one numbered page**, so many short questions share one reading of it.
2. **System One says what each statement is**, and whether it holds a cause of its own. A label, a greeting, a line that only points to others ("there were two reasons") and a rule are left out.
3. **Of each statement: did anything here happen because of it, and if so, which numbers?** Each event, state or decision that nothing led to is then asked the other way, for its reason.
4. **A cause and its result inside one statement** ("the strike delayed the deliveries") are chosen from its phrases, cut by code. What came of that statement then hangs from its result, so a chain of causes is one chain.
5. **Each candidate is checked**, even one System One thought faint (a check is short, and the page is already read), its two statements quoted, by one choice that also says how the text puts it: a cause, one reason of several, the other way round, only a sign, only before or after, someone's claim, a risk, or wrong. Where System One is unsure it is asked a second time with each answer explained, and the mean of the two stands.

- **A document is read in stretches** of 4,000 characters, each reading 800 of the last again, not by passage: minutes give a decision in one paragraph and its reasons in the next.
- **Code's link policy** writes a link or keeps a proposal ([Causal graph](Causal-Graph#proposals-and-links)). A claim, a risk and a cause said to be wrong are proposals for the person to check, never links.
- **Only what a written cause joins becomes a thing of the map**, written with its link or not at all. A proposal keeps its two ends' names itself, so nothing this step finds stands in the map alone. The window lists the causes that wait for the person above the graph ([Causal graph](Causal-Graph#causes-that-wait-for-the-person)); `harness project proposals` lists every proposal.
- **Each stretch once** under its text and a version, as for things; a failed one is tried three times at most. The likeliest first by the skim, up to 200,000 characters a map (`assumption`: about half an hour on a host that reads a shared page once); the rest wait for the next map, and the map says so.
- **The method was proven** on invented documents whose answers were written by readers told nothing of it; sixteen of them are the step's permanent test, replayed with System One's own recorded answers: 150 of their 194 causes are found and none a document denies is written, and it fails if that gets worse (`crates/extract/tests/causes.rs`).

### Who, when and where

With a stretch's causes read, System One says what each name in it is to its statement (S427, `crates/extract/src/who.rs`), on the same numbered page:

- **Code knows the names**: the people, organisations, places and dates the things step found, and the statement each stands in. A log's date is read with every entry of its row.
- **One short choice a name.** A person or organisation decided it, did it or took part, said it, or is only named. A place is where it happened, or not. A date is when it happened or is due, or a date it was moved from.
- **Code joins the name to what its statement already is in the map**: the statement whole, or the phrase of it a cause was found in. A statement that is not in the map yet is written as a thing with this link, or not at all; a label or a greeting never is.
- **The link policy decides**, as for causes. Who said a thing is kept apart from who did it.
- Each stretch is done once under its text and a version, up to 400,000 characters a map (`assumption`).

## Extraction

The chat model reads only what code and System One leave over: the parts holding a passage the skim found likely to state a relationship, in which they found fewer than two things and System One no statement that reports anything. A part they mapped is recorded as done, asked of no model; a part holding a passage they have not yet looked at waits, never read in System One's place, and so does what is left over where no chat model is set up. With System One first off, or none set up, every part is read, those code mapped before among them ([Causal graph](Causal-Graph)).

- **In parts.** A part is a run of whole passages up to 12,000 characters. Each part after the first starts with the last passage of the part before, so a sentence across the seam is read whole.
- **One combined pass by default**: each part is asked once for its things and links, each link with a reason and a quote. Two passes (things, then the links between them) are a switch kept with the project and off by default (ADR 0030).
- **Under a schema** (ADR 0054). The reply is structured output whose kinds of thing and link come from the project's ontology. The model never invents a type: anything outside the ontology is dropped and counted.
- **Side by side.** Documents and their parts are read at once across the model hosts, as many as each host's measured slots allow.
- **Code checks every reply.** Each drop is counted on the document's extraction page with its reason: refused by the schema, a link without a reason, a dangling end, a link to itself, a duplicate, a quote not found in the text, a link whose ends are kinds its type does not join.
- **Retries.** A reply that misses its schema is asked again once. A reply cut at its cap is asked again once without thinking. A part over 4,000 characters that answers empty, or whose reply is still cut, is asked again in two halves. A part that still fails leaves the document "mapped in part", and it is read again at the next map.
- **After each document, code links one person or organisation named two ways** ([Causal graph](Causal-Graph#people-and-organisations)).
- **A new reading replaces the old** (ADR 0073). Each thing and link records the part that wrote it, so what an older reading alone wrote is taken back.

## Focus: the closer reading

After the things, the causes, what is left over and the categories' step, System One looks closely at the passages the skim marked as stating a relationship: up to 24 passages a map (`assumption`). It links what stands between two named things and the project's own categories, never a cause: those are [found first](#causes), and who, when and where with them.

- **Code offers the candidates**: pairs of things named near each other in the passage; two happenings only where a word of time stands between them.
- **System One answers bounded questions**: is a relationship stated, absent, not clear or denied; which one link the pair's kinds allow; which way it runs; how the source puts it; who says it. **All of a passage's pairs are asked together**, about three requests a passage. Nothing is written until every pair is answered, so a failed request leaves the passage whole for another try. A request that got no answer at all (the host unreachable, silent, failing on its own side, or its connection broken), in a map where the decision model answered nothing, is an outage and no try of the passage's own: it waits, and the step says the model did not answer (S445).
- **Locate** (System One) finds the words that state it, and code checks them against the source. Where no host serves Locate, a reading's span naming both ends stands in, or else the one sentence of the passage that names both, found by code.
- **Code's link policy** writes a link or keeps a proposal.

[Proposals and links](Causal-Graph#proposals-and-links) has the detail. A passage not reached waits for the next map, said.

## Summaries

- **Each document is summarised** by the chat model, in parts of up to 40,000 characters: about one sentence for each 1,500 characters, from 3 to 20, spread over every section. Each sentence rests on a quote; code finds each quote in the text and drops a sentence whose quote it cannot find (ADR 0071). The summary shows on the document's source page in the Wiki.
- **Each folder is summarised bottom up** (ADR 0067), from its documents' and subfolders' summaries, up to the whole project: three to eight sentences, each naming the summary sentences it rests on.
- **Asked again only when needed**: a document's summary when the document or the prompt changes, a folder's when what it holds changed. A summary that fails is noted and tried at the next map.

## What is kept and what is asked again

A map does no work twice that it can keep.

| What | Done again only when |
|---|---|
| Parsing | The file's hash changes, or its format's reader is newer |
| Embedding | The passage's text or the embedding model changes |
| A skim card | The passage, the questions, the form of what is asked or the model's build changes. On a later map the three novelty questions are asked again once the graph has changed |
| A document's extraction | Its text, the ontology, the extraction prompt or the passes change, or a part of it failed |
| A summary | The document or the prompt changes; a folder's, when its input changes |
| Things; causes; who, when and where | The text of the passage or stretch, the rules or the questions, the ontology or the model's build changes |
| A category request | A new passage is waiting for one; a passage is put once |
| Focus | The passage's text, the ontology or the model's build changes, or a new category fits it |
| A joining judgement | The judge's own part of the rule changes ([Causal graph](Causal-Graph#joining-the-same-events)) |
| A chapter digest, a Wiki overview | The chapter's text, or the page's facts, change |

**The response cache answers the rest** (ADR 0081, ADR 0131): the same input to the same model gets the same answer, kept 60 days by default ([The response cache](Models-and-Hosts#the-response-cache)).

- Each step remembers the key of its last call about each passage, pair or page, as hashes, so a call that misses the cache says why (S394).
- **The model's build is its name, its digest and its precision** (S397). Each project keeps the builds of the decision model it has met. Another digest, or the same digest at another precision, has every decision step look again; what the folder held stays in the map until the new build has looked. A part a host does not give is not a change, and is filled in once learned. A folder mapped before builds were kept stands on the first build met (`assumption`), so it is not asked again.
- **A step that looks again sends its request, and the response cache answers it where the request is the one sent before.** So another ontology has the steps look again, and only those whose questions changed reach the host; the first build back again is answered from what was saved.
- **A host found to serve Locate asks nothing again** (`assumption`): the evidence of passages already read is not placed again. Nor does a display setting.
- **A request that got no answer is never kept as one**: its passage waits, counted as waiting, and is asked about again.

## Stop

- **Stop ends a map at the next safe point.** A chat call checks it while it waits; System One's requests check it too, a Locate request among them (S443): one still waiting on its host is never sent, and the passage it was for waits for the next map.
- **What was stored is kept.** A document read stays read; a part not reached stays owed and is read at the next map.
- **The Wiki is still written.** A stopped map writes the pages it can with their facts, each page whose overview waits saying the map was stopped first, and ends saying how many of the planned pages are written.

## Budgets and caps

- **The month's budget** (ADR 0113) holds the extraction a map the app starts on its own may spend: 2,000,000 tokens a month for each project until the person sets another figure in Settings (`assumption`); 0 reads nothing unasked. Parsing, embedding and the skim are outside it, and a map the person starts counts against nothing. Once it is reached, the document being read is finished and the rest wait, listed with "Map them now".
- **Caps on each step** (`assumption`s): causes are read from 200,000 characters a map, and who, when and where from 400,000; focus looks at 24 passages a map; joining judges 200 pairs a map, and so does the step across projects; the categories' request takes 12 passages, admits 6 new categories a map and 24 in all; the Wiki writes at most 20 pages for things. What a cap leaves waits for the next map, and the map says so.
- **Call limits**: a chat call is given up after 30 minutes, a System One request after 60 seconds. A call given up is listed, and the map goes on.

## Failures

Each failure is named to the person, never silent (ADR 0042).

| Failure | What the person sees |
|---|---|
| A format the app does not read | "Couldn't open", with the format; the file stays on the list |
| A parser crashes or passes a cap | "Read in part" or "couldn't open", with why; the next file is read |
| A file locked with a password | "Couldn't open: it is locked with a password" |
| A PDF page with no text layer | "The app does not read scans yet"; the rest of the file is mapped |
| A newer reader cannot read a file an older one read | The older reading is kept, and the file is named |
| A part fails extraction | The document is "mapped in part", with which parts and why |
| A model host stops answering | The steps on that host stop; what was stored is kept, and the next map goes on |
| A file vanishes or the folder moves | The document is marked missing and its evidence kept |

## Built, not built and parked

- **Built**: every step above, from the window and `harness map`; the fast map and question-time depth on `fast_prep`, not yet the window's idle depth (S481).
- **Not built**: a type's summary instructions in the map; candidates from aliases; CSV.
- **Parked**: scans (the `ocr` feature); source code and repositories as projects (ADR 0102).

Next: [Causal graph](Causal-Graph) for what a map writes, [Project Wiki](Project-Wiki) for the pages it leaves, [Asking](Asking) for how a question reads the result.
