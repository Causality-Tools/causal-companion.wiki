What Causal Companion does, as built, end to end: a **map** reads a folder into a causal graph and a Wiki, and
an **ask** answers a question from them with cited sources. Each step names who does it and links to the page
with the detail.

> **As built, not the target.** An external review found the main paths still generative-first;
> [the inversion](The-Inversion) changes the map and the ask described here ([System One first](System-One-First)).

![A map and an ask, step by step, each step coloured by who does it: code, System One, the chat model or the embedding model](images/harness-flow.png)

The diagram's source is [harness-flow.drawio](images/harness-flow.drawio), for draw.io.

## The parts in one look

- **One desktop app.** All logic is Rust, in one Tauri process; the window is React and holds view state only.
  The `harness` command runs the same crates without a window ([Architecture](Architecture)).
- **A project** is one or more folders, one of them the Working Folder, with what the app knows of them kept in
  one encrypted SQLite file.
- **Three tiers do the work**: code where it can; System One, a decision model, for every bounded decision;
  the chat model for open-ended work and prose ([System One first](System-One-First)).
- **Models run on model hosts** (Ollama, SGLang or vLLM) that the person adds, on this computer, on the person's own network or tailnet, or over HTTPS; the embedding model runs
  inside the app ([Models and hosts](Models-and-Hosts)).
- **One way out.** Every call to a model host or the web leaves through the egress gateway and is logged
  ([Privacy and security](Privacy-and-Security)).

The examples below use the sample folder in the code repository, `samples/demo-folder`: 13 short, invented
documents about a small maritime museum that postpones an exhibition.

## Mapping a folder

A map turns the files into material a question can use: passages, a graph of things and links, summaries and
the Wiki ([Reading a folder](Reading-a-Folder)).

1. **Read the files** (code). Each new or changed file is parsed to text in the parser worker, a sandboxed copy
   of the app with no network. It reads text, Markdown, Word, PDF, Excel, PowerPoint, email, web pages and
   meeting transcripts (`.vtt`). The text is cut into passages of at most 1,600 characters and indexed by its words. An
   unchanged file is skipped.
2. **Embed by meaning** (the embedding model, in the app). Each new passage becomes a vector. Until the model
   is downloaded, with the person's yes, search is by words alone.
3. **Skim** (System One). One request a passage asks a bundle of questions: what it is about, how causal and
   how important it looks, whether it states a relationship no link type names. Its answers are kept as the
   passage's skim card. By default the cards only order the reading that follows; nothing is set aside.
4. **Read closely** (the chat model). Each document is read in parts of up to 12,000 characters, in the
   skim's order, side by side across the hosts. The reply lists things (people, organisations, events and
   other kinds) and the links between them, each with a quote and a reason. Code keeps only what holds: a quote
   that is not in the source, or a link whose ends do not hold, is left out and counted. What an older reading
   of a changed document wrote is taken back. One person named two ways is joined by safe rules.
5. **Summarise** (the chat model). Each changed document, each sentence resting on a quoted passage; then each
   folder, bottom up.
6. **The folder's own kinds of link** (the chat model, then code). Passages that state a relationship no link
   type names go to the chat model in one request; code admits or refuses each category it proposes
   ([Causal graph](Causal-Graph)).
7. **Links by decision** (System One, then code). First the causes: code cuts each document into statements, and
   System One is asked of each what came of it. Then who, when and where: for pairs of things near each other in a passage, System One
   says whether a relationship is stated and which link the pair's kinds allow, and Locate finds the exact
   words where a host serves it. Code's link policy writes a link or keeps a proposal with its reason.
8. **Join the same events** (code, then System One). Code finds likely pairs from an index of names; System One
   judges each. A pair it is unsure of stays two and is listed for the person.
9. **Across projects** (System One). The same person or organisation in the person's other Shared projects.
10. **Write the Wiki** (code, then the chat model). A page for each source, pages for things and themes, every
    link and event placed in its chapter, and the index. The chat model writes a digest of each chapter whose
    text changed, and page overviews ([Project Wiki](Project-Wiki)).

The map then says what it did, how long it took and where the reading stands, in counts and never in a
document's words. `harness project reading` says the same at any time. A map the app starts on its own reads
only what is new or changed and skips steps 6 to 9. Stop ends a map; what it did not read waits for the next.

## Asking a question

An ask works from what the map built. The example: "What led to the delay, and who decided it?"

1. **Choose what to read whole** (System One). Each document's summary is scored for the question; the best
   three that score high enough are read whole.
2. **Search, then rerank** (code, then System One). Search by words and by meaning, fused by rank; System One
   reorders the first 30 and the best are kept.
3. **Gather the material** (code). The project's and folders' summaries, each document's summary with the
   passage behind each sentence, the documents read whole, the passages found, and the person's own Wiki pages
   that System One finds bear on the task ([Cited answers](Cited-Answers)).
4. **The run begins.** The run is the agent core, which does no I/O: it asks for each model call or look-up as
   an effect, and the host performs it. So every run can be replayed as a test ([Architecture](Architecture)).
5. **The kind of task** (code, then System One). A kind given by a skill or the person stands; otherwise System
   One routes it, and when unsure the planner picks. The kind sets the rules: an answer is source-checked
   ([Task kinds](Task-Kinds)).
6. **Pick, or plan.** Where System One is sure of the way, it picks the look-ups from those code offers and no
   plan is written. Otherwise the chat model writes a plan, and the step says why.
7. **Look everything up at once** (code). The look-ups run together over the project's passages, documents,
   map and Wiki. System One marks any fetched text that addresses an AI; the text is kept whole and the answer
   says so.
8. **Write, and verify.** A plain fact the map holds is written by code from its quoted links, with no model
   writing. Otherwise the chat model writes from a packet of the evidence found. Code then checks that every
   claim cites a passage the run was shown; a claim that does not is repaired once or dropped. System One says
   whether a first writing that names a gap should look once more.
9. **Check each fact** (the support check). Each claim is split into its facts. Each fact's figures are checked
   by code, then System One and the chat model judge whether its passages state it.
10. **Re-cite, then correct.** A fact not stated is looked for in other passages of the documents its claim
    cites, and the passage that states it is cited. Otherwise the claim is corrected once by the chat model,
    checked again, and marked if it still fails.

The answer shows its claims with numbered sources, any caveats, and "How this answer was made": the checks,
the sources of each claim, what was read and which models answered. It says Done only once its claims are
checked, and is saved as the project's last answer ([Asking](Asking)).

## Other kinds of work

Drafts, edits, transformations, file work and plain chat run through the same loop, but are not
source-checked: no verifier or support check runs, and the result says "Not source-checked". Every result,
checked or not, shows what it drew on. The kinds are on [Task kinds](Task-Kinds); Word files, decks and
workbooks on [Office documents](Office-Documents); the window on [Window and screens](Window-and-Screens).
Each page says what of it is built.

## When System One is not there

- **One setting turns it off** for every project: **System One first**, in Settings under Harness, or
  `harness system-one first off`. A map then reads every part with the chat model and skips the folder's own
  categories, links by decision and joining; a question takes its slower paths. Nothing is lost from the
  sources or the map.
- **A decision service that stops answering** pauses a map's step: nothing goes to the chat model in its place,
  and what is unread waits. In an ask, each use takes its slower path, and the step says so.
