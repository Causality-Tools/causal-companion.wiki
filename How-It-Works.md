What Causal Companion does, as built, end to end: a **map** reads a folder into a causal graph and a Wiki, and
an **ask** answers a question from them with cited sources. Each step names who does it and links to the page
with the detail.

> **As built.** A map is led by code and System One. An ask is in part: the chat model still writes most answers
> and judges most facts ([the inversion](The-Inversion)).

![A map and an ask, step by step, each step coloured by who does it: code, System One, the chat model or the embedding model](images/harness-flow.png)

The diagram's source is [harness-flow.drawio](images/harness-flow.drawio), for draw.io. It shows every step;
the flow below shows why the steps are split as they are.

## How it reaches for the aim

The aim is near frontier levels of intelligence and speed with sovereign AI ([Goals](Goals#the-aim)). An
open-weights model alone does not give that, so the harness spends each kind of work where it is quickest and
best. The picture shows the path as built; how near it comes is not yet measured.

```mermaid
flowchart TD
    subgraph own["The person's own hardware: the desktop and their model hosts"]
        folder["A folder of the person's files"]
        map["A map, made ahead and kept up as files change<br/>Code reads and indexes. System One finds the things,<br/>the causes, and who, when and where.<br/>The chat model writes the summaries"]
        mem[("The causal graph and the Wiki<br/>what the files say, each link with its quote")]
        task(["A task: a question, a draft, an edit"])
        code["Code<br/>searches by words and by meaning, builds the candidates,<br/>offers the look-ups and runs them together"]
        s1{"System One<br/>reads the kind of task, ranks what was found,<br/>picks the look-ups and judges: is this enough?"}
        plan["The chat model plans the look-ups"]
        direct["The chat model writes from the map's links alone<br/>a plain fact or a stated cause; code writes with no chat model"]
        write["The chat model writes, once<br/>prose and new reasoning, from what was found"]
        check["Checked by kind of task<br/>code first, then System One,<br/>the chat model only where they are unsure"]
        result(["The result, with what it drew on"])
    end
    folder --> map
    map --> mem
    mem -. "read at every step" .-> code
    task --> code
    code --> s1
    s1 -- "not enough: look further" --> code
    s1 -- "unsure of the way" --> plan
    plan --> code
    s1 -- "enough, and the map states it" --> direct
    s1 -- "enough, and it needs writing" --> write
    task -- "a folder that fits one reading" --> write
    direct --> check
    write --> check
    check --> result
```

| The aim | What gives it |
|---|---|
| **Speed** | The map is made ahead, so an ask reads what is known instead of the files. Code does all that rules can. System One answers each bounded decision in one pass, many at a time. The chat model, the slowest step, writes once where writing is needed and not at all for a plain fact, though the checks may call it again. A call already made is answered from the response cache |
| **Intelligence** | The graph and the Wiki hold far more than a context window, with how things connect. System One judges whether enough was found, and looks further, before anything is written. The chat model reasons and writes where that is needed. The checks leave out what the sources do not say |
| **Sovereign** | Every model is an open-weights one on a host the person adds. One way out, logged. A Private project's documents go only to hosts trusted for it |

## The parts in one look

- **One desktop app.** All logic is Rust, in one Tauri process; the window is React and holds view state only.
  The `harness` command runs the same crates without a window ([Architecture](Architecture)).
- **A project** is one or more folders, one of them the Working Folder, with what the app knows of them kept in
  one encrypted SQLite file.
- **Three tiers do the work**: code where it can; System One, a decision model, for every bounded decision;
  the chat model for open-ended work and prose ([System One first](System-One-First)).
- **Models run on model hosts** (Ollama, SGLang or vLLM) that the person adds: the app is built for two, one a
  model ([What to run it on](Models-and-Hosts#what-to-run-it-on)). The embedding model runs inside the app.
- **One way out.** Every call to a model host or the web leaves through the egress gateway and is logged
  ([Privacy and security](Privacy-and-Security)).

The examples below use the sample folder in the code repository, `samples/demo-folder`: 13 short, invented
documents about a small maritime museum that postpones an exhibition.

## Mapping a folder

A map turns the files into material a question can use: passages, a graph of things and links, summaries and
the Wiki. The numbers are the picture's; every step in full is on [Reading a folder](Reading-a-Folder).

1. **Read the files** (code). Each new or changed file is parsed to text in the parser worker, a sandboxed copy
   of the app with no network, cut into passages of at most 1,600 characters and indexed by its words. An
   unchanged file is skipped.
2. **Embed by meaning** (the embedding model, in the app). Each new passage becomes a vector. Until the model
   is downloaded, with the person's yes, search is by words alone.
3. **Skim** (System One). One request a passage: what it is about, how causal and how important it looks. Parts
   that score low throughout are put off: still searchable, and kept for a later map.
4. **Find the things** (code, then System One). Code finds names, dates, amounts and likely events by rule;
   System One says what each one is.
5. **Find the causes, then who, when and where** (System One, with code). Code cuts each document into
   statements. System One is asked of each what came of it, then checks each candidate. Then it says what each
   person, organisation, place and date is to a statement. Code's link policy writes a link, each with its quote,
   or keeps a proposal for the person to check.
6. **Read what is left over** (the chat model, then code). Only the parts in which steps 4 and 5 found too little.
   Code keeps only what holds: a quote that is not in the source is left out and counted.
7. **The folder's own kinds of link** (the chat model, then code). Passages that state a relationship no link
   type names go to the chat model in one request; code admits or refuses each category it proposes.
8. **Links by decision** (System One, then code). For pairs of things near each other in a passage: is a
   relationship stated, and which. Never a cause, which step 5 finds.
9. **Summarise** (the chat model), beside step 8. Each changed document, each sentence resting on a quoted
   passage; then each folder, bottom up.
10. **Join the same events** (code, then System One). Code finds likely pairs; System One judges each. A pair it is
    unsure of stays two and is listed for the person. People and organisations are matched across the person's
    other Shared projects too.
11. **Write the Wiki** (code, then the chat model). A page for each source, pages for things and themes, and the
    index; the chat model writes the digests and overviews ([Project Wiki](Project-Wiki)).

The map then says what it did, how long it took and where the reading stands. Stop ends a map, and what it did
not read waits for the next. How long one takes is on
[Models and hosts](Models-and-Hosts#what-to-run-it-on).

## Asking a question

An ask works from what the map built. The example: "What led to the delay, and who decided it?" Every step in
full is on [Asking](Asking).

1. **Search, then rerank** (code, then System One). Search by words and by meaning, fused by rank; System One
   reorders the first 30.
2. **Open the page that answers** (System One). Of the pages search found, it picks the one or two that hold what
   is asked, and they are read whole.
3. **Gather the material** (code). Those pages, then what the Wiki and the map say that fits, each with the
   passage behind it. If System One is sure that answers the question, the chat model writes a short answer at
   once; if not, search's passages are added and it judges again before anything is looked up.
4. **The kind of task** (code, then System One). The run begins here. A kind given by a skill or the person
   stands; otherwise System One routes it, and when still unsure the planner picks. The kind sets the rules: an
   answer is source-checked ([Task kinds](Task-Kinds)).
5. **Pick, or plan.** Where System One is sure of the way, it picks the look-ups from those code offers and no
   plan is written. Otherwise the chat model writes a plan, and the step says why.
6. **Look everything up at once** (code). The look-ups run together over the project's passages, documents,
   map and Wiki.
7. **Enough found?** (System One, then code). Judged before anything is written. Where it is short, code offers what the
   findings name and was not looked up, System One chooses, and step 6 runs again, three more times at most.
8. **Write, and verify.** A plain fact, or a "why" the map states a cause for, is written by the chat model from
   the links that answer it and their quotes alone, a few hundred characters; by code where no chat model is set
   up. Otherwise the chat model writes, once, from a packet of the evidence found. Code then checks that every
   claim cites a passage the run was shown; a claim that does not becomes a caveat, and is repaired once only
   where the claims that stand cannot answer the question.
9. **Check each fact** (code, System One, and the chat model only where they are unsure). A claim of more than
   one sentence is cut into its sentences by code, and each is checked against the passages it cites.
10. **Re-cite, then mark.** A fact not stated is looked for in other passages of the documents its claim
    cites; still not stated, its claim is kept, marked. A claim whose check could not be finished is open, shown
    as not confirmed. The full check, asked for, also splits a claim into its facts and corrects it once
    ([Cited answers](Cited-Answers)).
11. **The answer** shows its claims with numbered sources, any caveats, and "How this answer was made". It says
    Done only once its claims are checked.

The run is the agent core, which does no I/O: it asks for each model call or look-up as an effect, and the host
performs it. So every run can be replayed as a test ([Architecture](Architecture)). With no chat model set up, an
ask still starts: where prose is needed it quotes the passages found, and says so.

**A shorter way, the default for a small folder** (S450, S455, ADR 0145): where every passage of the folder fits
one reading, steps 1 to 7 are skipped and the chat model writes from the whole folder at once. A larger folder
takes the steps above ([Asking](Asking#before-the-run-the-material)).

## Other kinds of work

Drafts, edits, transformations, file work and plain chat run through the same loop, but are not
source-checked: no verifier or support check runs, and the result says "Not source-checked". Every result,
checked or not, shows what it drew on. The kinds are on [Task kinds](Task-Kinds); Word files, decks and
workbooks on [Office documents](Office-Documents); the window on [Window and screens](Window-and-Screens).
Each page says what of it is built.

## When System One is not there

- **One setting turns it off** for every project: **System One first**, in Settings under Harness, or
  `harness system-one first off`. A map then reads every part with the chat model and skips steps 3 to 5, 7, 8
  and 10; a question takes its slower paths. Nothing is lost from the sources or the map.
- **A decision service that stops answering** pauses a map's step: nothing goes to the chat model in its place,
  and what is unread waits. In an ask, each use takes its slower path, and the step says so.
