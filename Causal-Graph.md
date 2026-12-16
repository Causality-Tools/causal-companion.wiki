What the causal graph holds and how a map builds it: the kinds of thing and link, how a relationship becomes a link, the categories a folder grows, chapters, and how the same event, person or organisation told twice becomes one. [Reading a folder](Reading-a-Folder) says when each step runs.

## In short

- **The graph is half of the app's own knowledge of a project; the [Wiki](Project-Wiki) is the other half** (ADR 0100). It holds what the person's material says and how it connects, outside the model's small window.
- **It serves every kind of task.** A draft or an edit reads it to do the work well; a checked answer cites its evidence, a verbatim span of a source ([Cited answers](Cited-Answers), [Task kinds](Task-Kinds)).
- **A closed ontology** (ADR 0003): ten base kinds of thing and fourteen base kinds of link, owned by the core. Modules add namespaced overlays. The model never invents a type.
- **Every link has a reason**, and every link a model wrote has evidence. The store refuses a link without them.
- **Code decides what becomes a link.** System One classifies; a fixed policy in code writes the link or keeps it as a proposal.
- **The same thing told twice becomes one**: people and organisations by code rules, events by System One. What is unsure is listed for the person, never joined.
- **Each project's graph lives in its own file.** No query joins two projects. Shared projects also feed a person-wide graph in the person's file.

## Kinds of thing

| Kind | Apex | Notes |
|---|---|---|
| `DOCUMENT` | `ASSET` | Parent of every [document type](Reading-a-Folder#document-types) |
| `PERSON`, `ORGANISATION` | `IDENTITY` | |
| `EVENT` | `EVENT` | The causal hub, dated where the source dates it |
| `AMOUNT`, `DATE` | `VALUE` | |
| `CLAIM`, `ISSUE` | `PROPOSITION` | A claim is asserted, an issue is in question |
| `TASK` | `OBJECT` | Its status changes, so it is not an event |
| `PLACE` | `LOCATION` | |

- **A thing's id is its kind and its normalised name**, within the project, so two documents naming "Helen Okafor" land on one thing.
- **An event carries its date** where the source gives one, and whether the date was stated or inferred.

## Kinds of link

| Link | Joins | Family |
|---|---|---|
| `CAUSED`, `CONTRIBUTED_TO` | An event, claim, issue or task to another | Causal |
| `PRECEDED` | An event, claim, issue or task to another | Temporal |
| `ON_DATE` | An event, claim, issue, task or document to a date | Temporal |
| `DECIDED` | A person or organisation to an event, claim, issue, task or document | Structural |
| `PARTICIPATED_IN` | A person or organisation to anything | Structural |
| `PART_OF` | Any kind to any kind | Structural |
| `LOCATED_AT` | Any kind to a place | Structural |
| `INVOLVES_AMOUNT` | Any kind to an amount | Structural |
| `ASSERTED` | Any kind to any kind | Evidential |
| `CONCERNS` | Any kind to any kind | Semantic |
| `MENTIONED_IN`, `SAME_AS` | Any kind to any kind | None: links of identity |
| `WEBSITE_OF` | A web address to an organisation, person or object | None: a link of identity |

The five families are causal, temporal, evidential, structural and semantic. The three links of identity have no family, and focus never classifies them or gives them a category.

- **A link joins only the kinds it means** (ADR 0074). A write that breaks its ends is refused in plain words, and extraction counts it as dropped. A date, an amount or a place is never a cause; a person acts through `DECIDED` and `PARTICIPATED_IN`.
- **"Preceded" never implies "caused".** The families are kept apart.
- **`assumption`**: the base list of links is the core's working default, to be checked against more folders.

## Module overlays

- **A module adds its own kinds**, namespaced by its id (`org.OFFER`). An overlay refines a base kind and inherits its apex; it may never redeclare a base kind. An overlay link says which kinds it joins, like a base link.
- **Modules are data, carried in the binary** ([Extending](Extending)). A project switches one on; its ontology is then the base plus the overlays of its modules, and every write is checked against that.
- **The first module is `org`**, an organisation's own knowledge: its offers and sectors, and who sells, buys, partners and competes.

## Reasons and evidence

- **The graph holds pointers, not payloads.** Text lives in the documents' tables. Evidence is a span of a source: the document, its start and end characters, the snippet and its hash. A citation opens the document at the span.
- **Every link has a non-empty reason**, refused empty by the Rust type and by the store.
- **A link a model wrote must cite evidence**; only a link a code rule made may stand without.
- **A link never joins a thing to itself.**
- **Each thing and link records the extraction part that wrote it**, so a new reading of that part takes back what the old one alone wrote (ADR 0073).
- **Only evidence grounds a checked claim.** A Wiki page orients; it is never a ground.

## Proposals and links

Three steps find links by decision. **Causes** come from a document's statements, each asked what came of it, and **who, when and where** from the names each statement holds ([Reading a folder](Reading-a-Folder#causes)); **focus** then looks at pairs of things in a passage. What any of them finds is first a **proposal**, and becomes a link only when code's policy passes it. Where the chat model reads a part left over, code checks the links it writes.

**Candidates first.** System One only chooses among what it is shown. For focus, code pairs the things a passage names within 400 characters of each other, with a signal word between them first: at most 10 pairs a passage (`assumption`), among 16 happenings and 16 other things. Two happenings are a pair only where a word of time stands between them, and no pair is offered a cause.

**Bounded questions, the passage's own text as the state, all its pairs asked together:**

1. For each pair: is a relationship stated, none, not enough to tell, or denied?
2. For a pair with something to say: which one link that its two kinds allow does the passage state (up to 8 offered), another relationship, or none? "Another relationship" sends the passage to the [categories' request](#categories-that-grow-with-the-folder), never to the nearest name.
3. For the link chosen: which way it runs, how the source puts it (asserted, supposed, denied, disputed, or only following in time) and who says it (the source, someone it names, or unclear).

**Locate** (System One) then finds the words in the passage that state the link. Code widens a span to its sentence and keeps it only when the sentence names both ends and the words are in the source at those offsets. Where no host serves Locate, a span the extraction already wrote that names both ends stands in, or else the one sentence of the passage that names both ends in full, found by code.

**The link policy** is one function in code (`crates/graph/src/proposals.rs`). A proposal becomes a link only when all of these hold:

- the ontology names the link, and it is not an identity link;
- the source asserts it (only following in time is enough for a link of time, never for a cause);
- System One is sure at 0.7, or at 0.85 for a cause (`assumption`s, to be calibrated);
- the source itself says it, not someone it reports; for a cause, clearly so;
- a checked span states it; a cause and its effect told far apart are quoted as two;
- the kinds at both ends allow it the way it runs;
- no other passage denies or disputes it.

**What a source claims is kept apart from what is established.** A denied, reported, supposed or disputed claim, or an uncertain cause, stays a proposal with its reason. Claims that conflict are both kept: a proposal is keyed by its ends, its link, its passage, its evidence and the version it was decided under. A link a reading wrote that another passage denies is held as a proposal too, until no denial stands.

### Causes that wait for the person

Above the project's graph, one line says how many causes wait to be checked, and opens as a list (S428): what may have led to what, why it waits, and the words of the document, which open it there.

- **"It is a cause" draws it on the graph as the person's answer.** **"It is not" keeps it out**, whatever a model says at a later map. Either is undone in one press.
- **An answer outlives the next map**, and an edit that only moves the words it rests on. Where the document no longer holds those words, the link goes and the answer is kept.

`harness project proposals` lists every proposal. System One never invents a candidate, and where it stops answering the step ends: nothing goes to the chat model instead.

## Categories that grow with the folder

A folder has its own kinds of relationship that the base does not name. They are grown per project (ADR 0127): the chat model proposes, code admits.

- **A category is a narrower kind of an existing link**, never a new link type. A link keeps its shared type and the category is kept beside it, so everything that reads the graph by link type still finds it. A category takes its parent's family. Nothing comes under the identity links.
- **Gathered, then proposed in one request a map, before focus.** A passage is queued when its skim card surely says it describes a relationship no link names, until the project holds a category in force; from then on only focus queues one, once it has offered the categories there are. A category admitted is offered to focus in the same map, which sorts later passages into it with no new proposal. Up to 12 waiting passages go to the chat model in one request, with the link types, the kinds and the names turned down before. "No change" is a valid answer. A passage is put once, so a map of an unchanged folder asks nothing.
- **A proposal is data in a fixed shape**: name, parent, family, definition, the kinds it joins, its direction, and examples for and against with their quotes. Never a query or a rule that runs.
- **Code admits it or refuses it**: refused if outside the shape, an unsafe name, a definition addressed to a model, a name in use or turned down before, a loop, a missing parent or kind, a family not its parent's, ends that could join nothing, or past the budget. An example counts only when its quote is found word for word.
- **Provisional or waiting.** A low-risk addition (not causal, under a base link or one of the project's own, both ends named, with an example found) stands at once as provisional. Anything else waits for the person's yes. `harness project categories` lists them; `harness project category` confirms, turns down or takes one back. `assumption`: where the line between the two falls.
- **Bounded** (`assumption`s): 24 categories a project, 6 new from one map.
- **A category changes no reading.** It is not part of what extraction or the skim is told, so nothing is read again when one is added.
- **A project's categories are its own.** A Shared project gives the person-wide graph its links under their shared types, and nothing of the category.

## Chapters

A chapter is a stable part of the project that depends on no question, so a long reading can take the project in parts that stay put as it grows.

- **Every link and every event lies in exactly one chapter**, under a handle it keeps (`c3.12`).
- **The first partition** groups events joined by cause, contribution, order or sameness into threads, and packs the threads in time order, about 25,000 characters a chapter (`assumption`). After that a new member joins the chapter of what it touches. A placed member never moves; a full chapter is continued in a new one, never split.
- **A chapter's text is derived**: one line per member, each link with its reason and the passages it quotes. It lives in its own table with a full-text index, never as a Wiki page. Its **digest**, a few sentences by the chat model, is a Wiki page, written again only when the chapter's text changes.

## Joining the same events

The same event told in two documents is joined into one by a `SAME_AS` link with both sources as evidence.

- **Code finds the candidates**: pairs of events whose names share words or that share linked things, from an index; a word or thing shared by more than 50 events pairs none. Only events are paired.
- **System One alone judges each pair**, yes or no with a probability. Pairs are asked together, up to 64 a request, each event told once on a numbered page (S427). At 0.8 or more the two are joined (`assumption`). A pair it is unsure of stays two and is listed for the person.
- **The chat model's judging is parked**: switched off in code, kept so it can be turned back on.
- **At most 200 pairs a map** (`assumption`), in passes of 64. What is left waits for the next map.
- **The joining rule is kept by judge** (S396). Each judgement records the part of the rule its judge answered under: for System One, its model and the question; for the chat model, its instructions. A pair is judged again only when its own judge's part changes, and a join the new rule no longer makes is taken out. **The line a "same" needs is in neither**: a new line re-reads the kept judgements and asks nothing.
- **A join rests on a quote of each event** as its evidence.
- **A pair the person parted is never judged again.**

## People and organisations

Whether two names in one project are the same person or organisation is decided **by code rules alone** (`crates/graph/src/identity.rs`), run after each document is read.

- **Joined by rule where it is safe**: the same name within one kind; initials or a surname alone ("Ms Okafor", "H. Okafor") where only one person in the project fits; organisation names without "Ltd" and the like; a name the source gives as another name for a thing. Each join is a `SAME_AS` link with its reason. Nothing is rewritten.
- **Unsure is listed, never joined**: a surname or initials that fit several people are listed for the person to decide.
- **A web address is never the same as its owner**: it is linked to its organisation by `WEBSITE_OF`.
- **A join can be undone**, and an undone pair is never joined again.
- **One thing, one name.** The graph's walks take a thing with every name joined to it, so a link told under two names is given once.

System One is not asked about these pairs.

## Across Shared projects

Each project is Shared unless the person marks it Private ([Privacy and security](Privacy-and-Security)). Shared projects feed a **person-wide graph** in the person's own file.

- **What it holds**: each Shared project's things, links and evidence, under the project they came from. Each map of a Shared project replaces what it gave before. Marking a project Private, or deleting it, takes out what it gave and every join that rested on it.
- **The same person or organisation in two Shared projects** is found by comparing names in code, then put to System One. At 0.9 or more the two are joined by `SAME_AS` with its reason; at 0.4 or less they are taken as different; between, the pair is listed for the person (`assumption`s). At most 200 pairs a map.
- **Two things one project holds apart are never made one** across projects.
- **An undone join or a rejected pair is remembered only as a digest**, so nothing readable of a project stays once it has left.
- **The person reviews it with `harness person-graph`.** No run reads the person-wide graph yet, and the window has no view of it.

A project can also **draw on** another project and read it live, which is separate from this graph ([Project Wiki](Project-Wiki#drawing-on-another-project)).

## Versions

What the graph was built under is recorded, so a change asks again only what it touches ([Reading a folder](Reading-a-Folder#what-is-kept-and-what-is-asked-again)).

- **The extraction version**: a hash of the prompt, the schema and the project's ontology (and of both passes, where two are switched on). Each thing and link records the part and version that wrote it. A new version reads documents again, and what the old reading alone wrote is taken back.
- **The ontology**: switching a module on or off changes it, and the next map reads again with it.
- **Categories**: every change to what is in force is a numbered version with its parent and a hash. A batch works on one frozen version, and a write under an older one is refused. A category on a link keeps the version and model that put it there; one it replaced is kept and comes back if the newer one is taken back.
- **Proposals** are keyed by the ontology version they were decided under.
- **The joining rule**, kept by judge, as above.
- **Chapters**: the partition has a version; partitioning from scratch starts a new one and gives every handle afresh.
- **The graph's record of changes**: each thing and link stored or taken back, under a number that only rises. The window's graph view grows from it while a map runs ([Window and screens](Window-and-Screens)).

## How the graph is read

A run reads the graph only through a closed set of typed walks in the `graph` crate: resolve a name, a neighbourhood, causal paths, a timeline, identity, and the evidence behind links. Each walk reads one snapshot of the graph. No query a model wrote ever runs. [Asking](Asking) says how a question uses them.

## Built and not built

- **Built**: everything above. A map runs it from the window or `harness map`. Causes that wait are checked in the window. Other proposals, categories and the person-wide graph are reviewed only from the `harness` command (`harness project proposals`, `harness project categories`, `harness person-graph`); the window shows what a map's report says of them.
- **Not built**: a run reading the person-wide graph, and a view of it in the window; a list of categories in the window (a map's report names what it added); focus finding a thing named in other words, candidates by search of meaning, or pairs across two passages.
