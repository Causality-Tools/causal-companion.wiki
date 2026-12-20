Causal Companion is a **System One-first causal harness, supported by a generative model**. It is not a
generative-first harness made quicker by a decision model. This is committed, not an experiment whose adoption
waits on a benchmark (ADR 0125, and the directive of 14 December 2026, v2.3). It is a means to the product's
aim, near frontier levels of intelligence and speed with sovereign AI ([Goals](Goals#the-aim), ADR 0144): code
and a decision model make a map and an answer quick, and the chat model is kept for what needs it. This page states the rule, shows
where the code falls short of it today, and says how the work will be judged. The work itself is on
[The inversion](The-Inversion).

## Where things stand

**The inversion is complete** (arcs I1 to I5, 20 December 2026). Every one of its tests, F01 to F20, passes on the
product's shipping defaults (S463), and a live smoke on the model hosts took the same path from the `harness`
command and the window, writing each answer once (S464). The seven deviations are corrected, below. On the code's
`fast_prep` branch (arc F1) a map is the fast map: the tests that prove the readers' work at map time drive the parked
deep map, and each has a fast version proving the same work done in depth at question time, the chat model refusing
every call (F02 to F07, and F13's six).

- **A map**: code and System One find the things, the causes, and who, when and where; the chat model reads only what
  they leave over, and writes the summaries ([Reading a folder](Reading-a-Folder)).
- **An ask**: System One reads the kind, a follow-up and whether a file was asked for; with no chat model a fact or a
  "why" the map states is answered from it. A question over a folder that fits one reading, or over the documents
  System One chooses, is written by the chat model in one call from all of it (ADR 0145, measured quicker and nearer
  the reference); System One's own loop (pick, look-ups, judging what was found) serves the rest
  ([Asking](Asking)).
- **The checks**: code checks figures, dates and names and System One settles the facts it is sure of; the chat model
  judges only what they leave open.
- **Where the chat model is still called**, and why, is the [Call-site ledger](Call-Site-Ledger): writing prose, a
  plan where System One hands a task up, reading a long document in parts, and the facts System One is unsure of.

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

The review named seven deviations, all now corrected. Their numbers are kept, since stories and commits cite them.

### Corrected

- **1. Graph extraction was generative first** (arc I2). Code and System One find things and links first
  ([Things](Reading-a-Folder#things), [Causes](Reading-a-Folder#causes)).
- **2. The skim reduced no work** (arc I2). The reader puts low parts off by default
  ([The skim](Reading-a-Folder#the-skim)).
- **4. Writing came before deciding** (arc I3). System One judges what was found first
  ([Looking up and writing](Asking#looking-up-and-writing)). The further look after writing stays only where that
  judgement is not asked or fails.
- **5. New categories came after generative reading** (arc I2). They are proposed before focus, and used in the same map
  ([Categories](Causal-Graph#categories-that-grow-with-the-folder)).
- **3. An ordinary question needed the chat model** (arcs I3, I5). A run starts with no chat model; a fact or a "why"
  the map states is answered from it, and prose it cannot write is the passages found, quoted (F08). The planner plans only where System One hands a task
  up, as the [Call-site ledger](Call-Site-Ledger) says.
- **6. Verification leaned on the chat model** (S435, S441; the default since S456, ADR 0148). Code and System One check each fact; the chat model judges
  only what they leave open (F18).
- **7. Narrow, fixed candidates** (arc I4, S448). The first offer joins what search finds to what the question names;
  the rest stay visible, offered a round at a time (F09).

**The common root is addition, not substitution.** The design is not complete because decision models exist, are
called or appear in a trace. It is complete when they have taken over the thinking that generative inference did,
except where an explicit specialist is needed.

**The skim's relevance cache** (`relevance_for` in `crates/extract/src/reader.rs`) is keyed by passage and question
only, but no normal path reads it any more.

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
