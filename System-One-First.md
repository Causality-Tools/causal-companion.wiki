Causal Companion is a **System One-first causal harness, supported by a generative model**. It is not a
generative-first harness made quicker by a decision model. This is committed, not an experiment whose adoption
waits on a benchmark (ADR 0125, and the directive of 14 December 2026, v2.3). This page states the rule, shows
where the code falls short of it today, and says how the work will be judged. The work itself is on
[The inversion](The-Inversion).

## Where things stand

- **The code does not yet meet the rule everywhere.** An external review of the code (directive v2.3, 14
  December 2026, at `ddabc7d0`) found that System One was added beside the chat model's work instead of taking
  it over; see [below](#where-the-code-falls-short).
- **A map now meets it** (arc I2): code and System One find things and classify their links before any chat
  reading, the reader defers by default, and categories are found before focus. Deviations 1, 2 and 5 are
  corrected.
- **An ask partly does** (arc I3, its first stories): it starts with no chat model where System One is on, a
  "why" the map states a cause for is answered from the map, and each decision is traced under its step.
- **The agent's loop, the checks and the caches do not yet** (deviations 3 in part, 4, 6 and 7). The milestone
  corrects the default paths; it does not add System One features beside the old ones
  ([The inversion](The-Inversion)).

## The rule

| Role | Who | What it does |
|---|---|---|
| **System Zero executes** | Code: deterministic Rust | Rules, cheap look-ups, building candidates, typed state, permission checks, running tools, checking evidence, storing, and limits that stop a run. Neither model is used where ordinary code suffices |
| **System One directs** | The decision model: Decider v1.3, 27B | Selects, ranks, classifies, assesses evidence, decides where attention goes, and directs the agent's loop. It reads extractively through Locate (the exact words that answer) where a host serves it. The smaller Decider Flash is an explicit fallback, never the default |
| **The causal graph remembers** | The graph, the Wiki and the project's ontology | Evidence, causal assertions, entities, uncertainties, open gaps and earlier observations, kept outside the prompts and read to inform each decision; the run's working state, typed |
| **System Two invents** | The chat model (Qwen 4 in the team's setup) | A specialist, called for genuinely new reasoning: a concept or category the ontology lacks, a plan or argument that cannot be bound from existing candidates, ambiguous evidence, and prose. It is not the executive of the loop; after a bounded piece of discovery it hands control back to the same System One-led controller |

**System One first means deterministic first where possible, discriminative first where judgement is needed,
and generative only where its capability is needed.** A person who asks for creative prose or new analysis can
need generation. That never justifies a mandatory generative planner, or generated reasoning repeated on routine
steps. No System One score is proof of causation or of truth.

### The rules the work follows

1. **Invert the paths; do not add beside them.** A call the inversion replaces is removed from the normal path,
   or bypassed, not wrapped in a classifier before or after it. Old extraction and planning code stays only as a
   bounded, explicit specialist or a rollback path. There are never two production harnesses to maintain.
2. **Every generative call that remains has a documented purpose, trigger and reason** why code or System One
   cannot do the job, in mapping, reading, planning, the loop, verification and the writing. A call that only
   repeats finished work is a defect; a justified specialist call is not.
3. **Routine ingestion in a known domain completes with no generative extraction**, and a simple question the
   graph answers completes with no generative planner or writer where a deterministic answer fits. This is
   tested with a chat model that refuses every call, not only with a healthy one.
4. **System One chooses the next admissible action after each observation**, including whether the evidence is
   enough, before any prose is written. The chat model may propose new candidates, never run them or grant a
   permission. No draft is generated only to find out what to look into.
5. **Skimming spares unneeded deep reading.** Everything is indexed; deferred work is kept and reported; what was
   put off can be found and read when the question or the knowledge changes. Unread text is never evidence of
   absence.
6. **An unfamiliar subject is met by skimming samples**, letting the chat model propose missing categories once
   where justified, checking them, and having System One classify at scale. A genuine unknown may stay unknown.
   Generative extraction over the whole folder is never a prerequisite for discovery.
7. **No silent fallback to the chat model, no hidden mandatory planner, and no switch needed** to get the
   intended design in a normal set-up. Where a decision or Locate capability is missing, the app says which, and
   uses a recorded, approved fallback, puts the work off, or returns a limited result. Evidence quality,
   permission boundaries and source coverage are kept.
8. **Instrument which path ran and why it escalated now; benchmark later.** Functional path tests are required.
   Timing comparisons, repeated runs, model sweeps and hardware comparisons wait. Adopting System One is settled.

One coarse switch, **System One first**, in Settings under Harness or `harness system-one first off`, stays as a
rollback, not as a second harness to maintain.

### The decision interface

One interface serves every use, in `crates/models/src/systemone.rs`.

- **A request** is a `state` (the text the decision is about) and up to 64 named questions: `noul` (yes or
  no), `choice` (options with descriptions), `score` (2 to 10 levels) and `locate` (the exact span).
- **Every reply is checked** before anything reads it: only the ids asked, only options offered, finite
  probabilities that sum to 1, spans inside the text and equal to it. A reply that fails is an error, never
  a "no".
- **An input too long is answered "too long"**, never cut; the use takes its slower path.
- **A decision model that stops answering** is not asked for a short while, so later requests fail at once
  instead of waiting out their time.


## Where the code falls short

Found by the directive's review and confirmed in the code at `ddabc7d0`. Line numbers move; the symbols are the
entry points.

| Deviation | Today | Correction | Proof |
|---|---|---|---|
| **1. Graph extraction is generative first** | Corrected (arc I2): code finds candidates (`found::find`), System One types them and focus classifies their links before the chat model's reading (`extract_document_planned`), which reads only the parts left over | Build candidates from structural parsing, the graph and Locate first, and classify them directly. Only unresolved cases go to generative discovery, then are classified again | A cold fixture of known relations makes evidence-backed things and links with the chat model off; the trace shows no generative extractor |
| **2. The skim reduces no work** | Corrected (arc I2): the reader's default is `ReaderMode::Defer` (`Levers::default` in `crates/app/src/lib.rs`); a low part gets no things, focus or reading in that map, and stays indexed | Bounded `Defer` becomes the standard adaptive policy once coverage is tested. Indexing is kept apart from understanding, and deferred work is kept | A low-ranked passage is not read closely in the first map, stays searchable, and is found by a later targeted question |
| **3. An ordinary question needs the chat model** | Partly corrected (arc I3): with System One on, a run starts with no chat model; a plain fact or a "why" the map states is answered from it, and prose it cannot write is the passages found, quoted (`unwritten` in `crates/core/src/run.rs`). The planner still plans where the pick cannot act (`planner_must_plan`) | No planner needed for questions code and System One can answer; generative capability is bound only at a justified escalation | With the chat model unreachable or refusing, a known graph question returns the fact and its source, not an error or an invented answer |
| **4. Writing before deciding** | Corrected (arc I3): after the look-ups, a pick's or a plan's, System One judges whether what was found is enough before any writing (`gate_step` in `crates/core/src/run.rs`); short, code rebuilds the offer from what was found (`observed_offer`), for at most three rounds, and the writer writes once. The further look after writing (`further_step`) stays only where the gate is not asked or fails: research, a response to fill, file changes, the gate off, or no System One to answer it | A typed objective, its open requirements and the evidence found are kept; System One judges whether the evidence is enough before a writer is called, and the actions on offer are rebuilt after each observation | A two-hop question finds a new target, fetches it and passes the evidence gate before the first writer call; a normal answer is written once |
| **5. New categories come after generative reading** | Corrected (arc I2): `categories::grow` runs before focus, which is offered a category in the map that admits it; once one stands, only focus queues unknowns | An early skim for subject and novelty, bounded category proposals where needed, checked, then classified by System One; later unknowns are queued | A new-domain fixture runs one bounded discovery stage and applies the new category to later examples with no generative extraction for each |
| **6. Verification still leans on the chat model** | The support check (`crates/app/src/support.rs`) screens with System One but has the chat model split claims and judge every fact System One did not rule out | Typed claims where possible, exact checks, and System One classifying support for routine cases; the chat model only for nuanced or ambiguous claims, or splitting free text | Known supported and contradicted atomic claims are checked with the chat checker off; uncertain claims are never marked verified |
| **7. Narrow, fixed candidates** | `task_candidates` offers at most three things and three documents (a fallback scan of 200 links, by name and word; for a question naming no thing the map resolves, those in the first five passages search found, since arc I3); focus takes 24 passages a map, 16 things and 10 pairs a passage, within 400 characters | Graph walks, aliases, hybrid search and resumable candidates; the actions allowed are rebuilt from what was observed | A paraphrased multi-hop question finds an action that was not on offer before; unfinished candidates stay visible, never counted as examined |

**The common root is addition, not substitution.** The design is not complete because decision models exist, are
called or appear in a trace. It is complete when they have taken over the thinking that generative inference did,
except where an explicit specialist is needed.

Two more findings hold at the tip and are on [The inversion](The-Inversion#before-the-inversion):

- **Whether a task may change a file** rests partly on a file-intent decision at 0.5 (`asked_for_in_the_task`
  in `crates/app/src/work.rs`). A classifier may suggest intent; it never grants authority.
- **The skim's relevance cache**, where it is used, is keyed by passage and question only (`relevance_for` in
  `crates/extract/src/reader.rs`), so a change of model does not invalidate it.

## The target, in five traces

These are required behaviour, not predicted performance.

- **A. Ordinary causal ingestion.** A source says "The exhibition was postponed because the safety inspection
  failed." Code indexes it and builds candidate spans with evidence through Locate. System One identifies the
  events, resolves them against known entities and classifies the stated causal link. Code checks the offsets
  and stores the reported causal assertion with its provenance. No chat extraction, no category call for a known
  category, no generated summary needed to map. This records a reported explanation, not proven causation.
- **B. An unfamiliar relationship.** The skim finds material on a new technical process the ontology does not
  fit. The chat model sees representative evidence and proposes a bounded set of categories, each with a
  definition and examples. Code checks and versions them; System One applies the accepted ones to later
  candidate pairs. Ambiguous or one-off relationships stay visible. The chat model never invents the same
  category again for each passage.
- **C. A routine question of the graph.** "Why was the exhibition postponed?" Code resolves the known entity and
  fetches the causal assertion and its source. System One may judge relevance or adequacy where judgement is
  needed. Code returns a cited, qualified answer. No generative planner or writer. If the evidence is absent,
  nothing is invented.
- **D. A multi-step investigation.** "What contributed to the delay?" System One picks a retrieval action; code
  runs it; the observation names a supplier the investigation did not know. Code offers new admissible actions;
  System One picks the supplier look-up and judges the new evidence; the loop goes on until the objective is
  met, or a limit or an uncertainty is reached. Only then is prose written, if needed. With no useful candidate,
  the chat model is asked, explicitly, for hypotheses or a bounded plan; its proposals are checked and the same
  loop resumes.
- **E. Genuine novelty or ambiguity.** Sources disagree on whether an event caused an outcome. System One can
  find the conflict and the gap; the chat model can propose other explanations or the evidence that is missing.
  Code keeps the competing assertions with their provenance, and the controller can look for more sources.
  Neither model's confidence establishes causality. The answer reports the disagreement as unresolved.

## How the work is judged

- **By execution path, not by a share of calls or a benchmark.** For a known, supported fixture, a generative
  call that should have gone fails the test even when the answer is right. For a genuinely new fixture,
  justified, bounded generation is expected.
- **Traces record** the model role chosen, the action, the purpose of each call, the reason for any escalation
  and the evidence handles, with secrets and source text left out. Calls are counted once, only for functional
  assertions. Built so far: `--trace` on a `harness` command lists every model call it made, in order, with its
  tier, role, purpose and model, whether the cache or the host answered, and for a chat call the standing reason
  it goes to the chat model; a chat request that names no purpose does not compile (S398). Each purpose has its row on
  the [call-site ledger](Call-Site-Ledger), checked by `cargo xtask ledger` (S403). Evidence handles are still to
  come.
- **The tests**, F01 to F20, are on [The inversion](The-Inversion#functional-acceptance). Benchmarks and
  calibration come only after they pass.

## Today, step by step

The code as built: the starting point of the inversion, not the target. Each step's tier is the one it
uses now.

### A map today

A map reads a folder into the causal graph and the Wiki ([Reading a folder](Reading-a-Folder)). The steps run
in this order.

| Step | Tier | What happens |
|---|---|---|
| Parse and cut into passages | Code | Each new or changed file is parsed in a sandboxed worker and cut into passages of at most 1,600 characters, indexed by their words |
| Embed | In-app embedding model | Each new passage becomes a vector, for search by meaning |
| Skim | System One | One request a passage, a bundle of yes-or-no and level questions: how causal, how important, what it is about, whether it states a relationship no link type names, one question for each link type. The passage's skim card is kept |
| Document type | System One | Which of the project's document types a file is, only when the project holds types. A suggestion only |
| Things | Code, then System One | Code finds candidates in each passage: names, dates, amounts, and the clauses either side of a word of time. System One says what each is, in one request a passage. Each is kept with its exact words. A passage the reader puts off is not looked at |
| Causes | Code, then System One | Code cuts each document into statements. System One says what each is, then, of each, which of the others came of it, then checks each candidate and how the text puts it. Code's link policy writes a link or keeps a proposal |
| Who, when and where | Code, then System One | Code knows the names in each statement. System One says what each is to it: decided, did, said or only named; where it happened; when it happened or is due. The same policy writes the link |
| Close reading of what is left over | The chat model | Only the parts (up to 12,000 characters) holding a passage the skim found likely to state a relationship, in which code and System One found fewer than two things and no statement that reports anything. A part not yet looked at waits; nothing is read in System One's place |
| Same person or organisation, within a project | Code | Joined by safe rules on names; a name that fits several people is listed for the person |
| Summaries | The chat model | Each changed document, each sentence resting on a quoted passage; then each folder, bottom up |
| The folder's own categories | The chat model, then code | One request a map with passages that state a relationship no type names; code admits or refuses each category proposed. Offered to focus in the same map; once one stands, only focus queues a passage |
| Focus: links by decision | System One, then code | For each pair of things near each other in a passage, all asked together: is a relationship stated, and which link the pair's kinds allow. Code's link policy writes a link or keeps a proposal with its reason. With no Locate, a link stands on a reading's span or the passage's one sentence naming both ends |
| Locate | System One | The exact words that state a link, where a host serves Locate; code checks the span against the source |
| Same events | Code, then System One | Code finds candidate pairs from an index of names and linked things; System One judges them, many pairs a request. At 0.8 or more they are joined; an unsure pair stays two and is listed |
| Same person or organisation, across Shared projects | System One | 0.9 or more joined, 0.4 or less different, between listed for the person |
| The Wiki | Code, then the chat model | Code writes the pages, places links and events in chapters and builds the index; the chat model writes each changed chapter's digest and page overviews |

A map the app starts on its own reads what is new or changed, finds things and classifies links, and skips
categories, joining and the step across projects. With System One first off, or no decision model set up, a map
reads every part with the chat model and skips things, categories, focus and joining. The map's report counts
the passages indexed, skimmed, looked at, put off, waiting and failed.

### An ask today

An ask answers a question from the project's material ([Asking](Asking), [Cited answers](Cited-Answers)).

| Step | Tier | What happens |
|---|---|---|
| **Before the run** | | |
| Which documents to read whole | System One | One request for each summarised document: does it hold what the question asks for? The best three at 0.2 or more are read whole |
| Search, then rerank | Code, then System One | Words and meaning fused by rank; System One reorders the first 30 |
| The person's own Wiki pages | System One | Which of their pages bear on the task, kept at 0.5 |
| Does the task ask for a file? | Code, then System One | Only when a file is open and an editing kind applies |
| A skill's checklist | The chat model | Once, at a skill's first use |
| **The run** | | |
| Earlier turns | The chat model | Summarised once the history passes 60 % of the planner's context |
| The kind of task | Code, then System One | A kind given stands. Otherwise System One routes at 0.7; unsure, the planner picks ([Task kinds](Task-Kinds)) |
| The pick | System One | Chooses a way among those code offers (look up, write, plain fact, hand up) at 0.6, then takes or leaves each look-up offered |
| The plan | The chat model | Only where the pick cannot act (listed below the table) |
| Look-ups | Code | Run all at once over the passages, documents, map and Wiki |
| Triage | System One | Marks fetched text that addresses an AI, at 0.5; the text is kept whole and the answer says so |
| Enough found? | System One, then code | Before any writing: enough, short or unknown, at 0.6. Short, code offers what the found lines name and was not looked up, System One takes, code runs it and asks again, at most three rounds |
| Web results, and the writer's lines | System One | Web results put in order; the writer's lines ranked only when they overflow its room |
| The quick answer | Code and System One | For a plain fact the map holds: System One says whether each quoted link answers and whether they can all be true; code writes the answer, with no model writing |
| A "why" from the map | Code and System One | A question that asks only why, of a thing the map holds a stated cause for (CAUSED, CONTRIBUTED_TO): answered as the quick answer is, from those links alone, as reported causes |
| The writer | The chat model | Writes the answer from a packet of the evidence found. With no chat model set up (and System One on), the passages found are quoted with their sources instead, saying no model wrote them |
| The verifier | Code | Every claim must cite a passage the run was shown |
| Look further, or stop? | System One | Only where the gate was not asked or failed. Stops at 0.7; code's rules overrule it |
| The repair round | The chat model | Only when the verifier drops a claim |
| **After the run, for a checked kind** | | |
| Split each claim into facts | The chat model | Short sentences, one fact each |
| Figures | Code | Each figure in a fact must be in its passages |
| Pre-check each fact | System One | Under 0.2, the fact is not stated |
| Judge each fact | The chat model | Every fact System One did not rule out: stated or not |
| Do the sources say otherwise? | System One | At 0.7, a fact not stated is marked as contradicted; this changes only its words |
| Look elsewhere in the cited documents | Code | Up to two more passages per fact not stated, each through the same chain |
| Correct once, then mark | The chat model | A failing claim is rewritten or withdrawn, checked again, and marked if it still fails |
| Preferences heard | System One | In a chat turn, which of the person's sentences state how they like work done |

The chat model plans in place of the pick when the kind is unsettled; for research, filling a response and
work that changes files; when a project offers a choice of perspective; for any follow-up in a chat; and when
a skill is in use (`planner_must_plan` in `crates/core/src/run.rs`). With no chat model set up, only research,
filling a response and changing files end the run there, saying they need one; the rest go on from the task's own
words ([Asking](Asking#the-planner)). Each decision a run asks is traced and kept under its step: the route, the route asked again,
the pick, a take, a rank (`decision_purpose`).
