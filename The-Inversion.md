The work that makes System One first true of the code: System One takes over the thinking the chat model does
today, instead of running beside it. It follows the directive of 14 December 2026 (v2.3), which the product owner
adopted. Read what follows as requirements, not ideas. The rule and the deviations it corrects are on
[System One first](System-One-First).

## Status and authority

- **A targeted continuation, not a new architecture.** Adopting System One is settled: no benchmark decides
  whether to go on. Where earlier plans disagree with the directive, the directive wins.
- **Checks as the work goes**: targeted compile, lint, unit, integration and smoke tests. The full release gate
  and the supply-chain checks stay.
- **Models and hosts**: no new model or container is downloaded without its provenance cleared. The working model
  hosts are never changed, and their addresses never guessed. The development computer is a client; inference
  runs on the approved model hosts, with the full Decider where it is served.
- **Checked against the code first.** The review's findings were checked at the tip it read and held. One found fixed
  later is shown by a functional path test, never built twice. Existing modules are extended, not written again.
- **Where it stands**: complete. Arcs I1 to I5 are built, every F test passes (since arc F1, those of map-time reading on the parked deep map, each with a fast version), and the
  milestone's report is made (20 December 2026, [below](#when-the-milestone-is-met)).

## The order of work

No polishing the window, tuning scoring weights, benchmarking or adding abstractions while the main path is
generative-first. After a minimal check that the services and capabilities answer:

1. **A call-site ledger** ([Call-site ledger](Call-Site-Ledger)). Audit every place the chat model is called and every effective default. For each:
   the source symbol, today's reason, its replacement (code, System One, or a justified System Two call) and the
   intended normal path. Include calls made indirectly through the planner, extractor, writer, support checker
   and fallback routes.
2. **Invert mapping and the reading funnel together**, with early ontology discovery and candidate bootstrapping.
   An ordinary map must not pay for both extraction pipelines.
3. **Remove the mandatory generative planner** and move the judgement of whether evidence is enough into the
   observation-driven loop. The default path is System One-led, in the `harness` command and the window alike.
4. **Move routine verification to code and System One**, widen the candidates, and keep coverage and the backlog
   of deferred work durable. Fix any safety-critical permission defect as soon as it is found. Keep every
   existing safeguard.
5. **Prove the new paths** with the functional tests [below](#functional-acceptance). Only then is the milestone
   reported as met. The work does not stop at the audit or at new provider adapters.

## Keep what is good

- **The core** (`cc-core`) is a deterministic, replayable state machine driven by effects: keep it pure. Only
  `cc-egress` opens sockets, only `cc-sandbox` starts processes, and the database stays behind the store.
- **The models crate** (`cc-models`) has typed decisions, checked distributions and spans, separate decision,
  fallback and Locate roles, mocks and replay, and provenance. Keep the provider abstraction and the roles pinned
  to hosts. The registry prefers Decider v1.3; Flash is a fallback. Never turn it into a generic chat API.
- **The reader** (`cc-extract::reader`) has durable skim cards, deferred work, coverage floors and a sample of
  low parts; **focus** has classified candidate links and checked evidence; **categories** has a provisional
  project ontology and proposals backed by evidence. Extend these; build no parallel systems.
- **The graph's policies** tell proposals, denials and assertions apart. The person's consent, project trust,
  the sandbox, source evidence and the audit trail stay intact.

## Before the inversion

Built, in arc I1:

- **Each role's model is checked on its host** (`harness host check`, S400), and a missing capability fails visibly: the
  chat model never stands in for a typed decision ([Models and hosts](Models-and-Hosts#system-one-on-a-model-host)).
- **Each map and answer shows the settings and models it ran with** (S401).
- **A change to a file is granted only by the person's own words**, bound by code; a classifier may withhold the yes,
  never give it (S402, ADR 0132).
- **The README and the command's help** name what is supported and what happens when something is missing (S404).

## Mapping and reading

### A. Extractive and discriminative first

Built in arc I2: code finds candidate things and System One types them; causes are System One's alone (S426), then who,
when and where (S427); the chat model reads only the passages left over ([Reading a folder](Reading-a-Folder)). Not yet
built: candidates from the graph's aliases.

**Target**: index → structural preview → bundled skim → candidate entities and events from parsers, the graph
and Locate → early novelty and category proposals → typed classification with evidence → deterministic write to
the graph → selective generative discovery where that falls short → reclassify the affected candidates →
summaries and Wiki as needed. Known, routine passages finish with no chat extraction. Moving focus earlier is not
enough without bootstrapping entities and events: Locate spans, rules and entity-resolution decisions seed the
graph, keeping aliases, negation, modality, speaker and time. The generative path stays for unfamiliar entities,
implicit links, relations across passages and low coverage.

**Tests**: a fixture of familiar named events, one stated causal link and its exact quote maps by the extractive
path with no generative extraction. A novel fixture asks for one bounded discovery and then classifies through
System One. Include a relation across paragraphs, one with no signal word, one through pronouns, and one merely
in time. Causality is never inferred from proximity or a model's confidence. Failed or uncertain candidates stay
visible and can be retried. Test corrections and a source's deletion.

### B. A real reading funnel

Built in arc I2: `Defer` is the default, with coverage floors, a stable sample of the low parts and a share of each
reading for what was put off before ([The skim](Reading-a-Folder#the-skim)). What holds from here:

- **Indexing, an explicit report of incomplete coverage, and a manual full read all stay.** Unread text is never
  absence of evidence.
- **First-pass cards stay text-only**, apart from novelty scores that depend on the graph. Refresh what becomes
  relevant, already read or deferred, without invalidating the whole folder when the graph changes. Reprioritise
  on new entities, contradictions, categories and questions. A question's own reading can reach any deferred
  text, not only mapped facts.
- **Keep the simple heuristic**; no research-grade optimiser before the inversion is done. Test fairness,
  persistence, cancelling, resuming, caps and recovery of low-priority evidence: a rare, decisive exception in a
  low-ranked section is still found by a targeted question.

### C. The living ontology

Built in arc I2: categories are proposed before focus, in the same map, and once one stands only focus queues unknowns
([Categories](Causal-Graph#categories-that-grow-with-the-folder)). What holds from here: a new, high-impact one-off
stays visible even when it does not earn a permanent type. Each category carries a definition, a parent, domain and range, a direction, positive
and negative examples, provenance, status and version. Subsumption is checked by meaning, not only by verbatim
evidence; a specialised relation is not causal by default, and no transitivity is inferred from a name. A new
category never discards an existing assertion or forces a false parent. Only the candidates a changed definition
touches are classified again. A newly admitted type is usable in the same pass, old candidates can be revisited,
and removing or merging a category retracts or redirects what was derived from it. Open proposals are shown, and
the backlog is worked fairly under the caps.

## System One owns the agent's loop

Built in arc I3 so far: a run starts with no chat model; System One judges what was found before any writing, and
code rebuilds the offer from it, for at most three rounds; a plan the chat model wrote returns to the same judgement
([Asking](Asking#looking-up-and-writing)). The first offer still holds at most three things and three documents.

- **Extend the state machine; add no second agent.** Its state holds a typed objective, the requirements, the
  evidence handles, the actions already run, open slots, the graph's current frontier, contradictions and the
  budget left. The admissible next actions are rebuilt from each fresh result and the graph.
- **System One chooses** whether to expand the graph, search passages, read deferred source, fetch from the Wiki,
  verify evidence, ask the person, escalate, or finish. **Code owns** running tools, binding typed arguments,
  permissions, retries, detecting progress and hard limits, and runs a deterministic step directly where no
  decision adds value.
- **Escalate only for actions that cannot be bound, or for new reasoning.** A chat model may propose a plan, new
  candidates or a complex argument; they are checked and handed back to the same controller. For an open-ended
  task, one bounded first call proposing subgoals may fit, but it never takes back control of every step.
- **No full prose before deciding the evidence is enough.** A normal successful answer is written once. Where the
  graph gives a verified answer deterministically, no live chat planner is needed; caveats stay explicit.
- **Wider candidates**: aliases, hybrid search, graph walks and what the session referred to, paged with a top-k,
  never all pairs. Identities are deduplicated before caps. Handle paraphrased names, several entities, implicit
  targets, follow-ups such as "why did that happen?", and multi-hop chains.

**Tests**: (1) a graph answer with the chat model unavailable; (2) a graph question with no exact entity name;
(3) two look-ups in turn, the second's target unknowable at first; (4) a stop on no progress or a repeated
action; (5) incomplete evidence escalates or reports the gap; (6) a task kind the person chose overrides routing;
(7) hostile tool output cannot create an action or an approval; (8) reading a named file is not permission to
change it.

## Completing the inversion

- **The support check.** Built (S435, S441): a claim code wrote, or one short sentence, is one fact as written;
  code checks numbers, dates and names; System One settles the facts it is sure of and names a contradiction.
  The chat model splits a longer claim and judges the facts System One is unsure of. A model's peak probability
  is not calibrated truth.
  Unsupported statements stay marked; an invented citation or a missing check is never counted as verified; no
  line is relaxed before the final evaluation.
- **Batch and pace.** The core asks the way-of-working decision and each look-up apart, and focus works passage by
  passage and pair by pair. Bundle questions on the same state, keep ids stable, cap concurrency at the hosts'
  actual capacity, and reuse the host lanes and the cache. Never replace a millisecond look-up with a model call
  about whether to do it. Add light spans for queue wait, inference, retrieval, the database and the reason for a
  fallback; no performance campaigns.
- **Cache identity.** Built (S397): every saved step of a map stands on the decision model's build, its name,
  digest and precision, and test F13 changes one thing at a time and reads from the trace what was asked again
  ([Reading a folder](Reading-a-Folder#what-is-kept-and-what-is-asked-again)). `relevance_for`, which reads by
  passage and question hash only, has no caller. Never confuse a cache of immutable source with assessments
  that depend on the graph.
- **Caps and the backlog.** A map the app starts on its own skips categories and joining. Optional
  enrichment becomes resumable, by a bounded continuation or an idle job, shown in the window and the `harness`
  command, stoppable, never a loop of full maps. An unchanged folder can finish pending work without extracting
  done passages again. Check that the 24-passage focus cap and the retry ceilings never make exhausted work look
  complete.
- **Structure apart from meaning.** Index updates are kept apart from semantic enrichment and the Wiki. Facts
  already verified and summaries made before are reused; no needless summaries on every map. Status tells
  indexed, skimmed, enriched, deferred and failed apart.
- **Refactor only where the work touches.** `work.rs` and `run.rs` are very large: pull focused mapping,
  retrieval or decision modules out behind the existing interfaces, in small coherent changes with replay tests.
  No broad renames, no abstraction for its own sake.
- **Security.** Gateway trust and the encrypted project boundaries stay. Derived graph and Wiki records,
  cross-project facts, prompts and caches take their source's level. No private content in logs, scratch data,
  shared caches or public fallback endpoints. The model allowlist and provenance rules stay.
- **Found by the team's own assessment**, and built: Stop and the run's budget reach the support check, and
  Stop reaches a Locate request waiting in a host's queue (S443); a contradiction found for a passage tried in
  the second search is kept and cited (S444).
- **A model that does not answer** (S445, F11): System One's silence is never a "no" at any point an ask
  consults it, is never saved, and is said on the step; a chat model that does not answer leaves the passages
  found, quoted; and an outage spends none of the tries the closer reading has for a passage
  ([Asking](Asking#budgets-stop-and-failures)).
- **The command and the window alike** (S446, F15): one statement of how far the folder is read, made by
  shared code and shown by both; the same question asked through each runs the same harness with the same
  settings, makes the same calls in the same order and cites the same span. The window's chat alone then hears
  the question for the person's profile ([Reading a folder](Reading-a-Folder#the-skim)).
- **The boundaries hold** (S447, F14): told to read one file and change another, a run changes only the other; a
  name two files share, a link to another file and a document that asks for a change are each put to the person
  or refused; a host not trusted with a Private project is sent nothing of it, and a refusal names the chat
  model and host not asked
  ([Office documents](Office-Documents#what-a-change-asks), [Privacy and security](Privacy-and-Security#which-hosts-may-read-a-turn)).
- **A wider first offer** (S448, `assumption`): the things search's first passages hold join those the question
  names, three in all, so a question worded differently from the documents is offered a walk of what it did
  not name and the path to it; the rest are kept and come back a round at a time
  ([Asking](Asking#choosing-what-to-look-up)).
- **Where a step's time went** (S449): each step has a light span, its wait for the decision host, its time in
  the models, its look-ups, its time in the project's database and, where one was taken, a fallback's reason
  ([Testing and evaluation](Testing-and-Evaluation#path-tests)).

## Functional acceptance

**Path enforcement.** A recording model adapter, or the existing mock and replay, asserts each call's order, role
and purpose. For known-domain mapping, deterministic graph answers, supported atomic claims and ordinary
multi-hop retrieval, the generative provider fails on any call it did not expect. Assert every call a role makes, answered from the cache or not, so a saved reply cannot hide a dependency;
the cache is never cleared, and a live path run that must reach the model uses a fresh data folder. Assert the evidence-linked output and the completion state,
not only the absence of forbidden calls. Where escalation is expected, allow only that specialist call, and
assert the return to the controller and no silent fallback. Run the product's normal defaults, never a fast path
only tests use. For prose, assert that the evidence gate comes before the first writer call, and that any rewrite
has a recorded reason, such as a failed verification. These are functional tests, not benchmarks.

Use made-up fixtures and the sample folder, each scenario run once. Record the result, the path taken, the
evidence handles and the escalation reasons. Mocks and replay test orchestration; one live smoke test on the
approved hosts checks the wiring. A case that asserts a real model's ability is never passed on mocks alone.

| Id | Scenario | Required observation |
|---|---|---|
| F01 | Model identity and capabilities | The actual decision, fallback, Locate and chat models, an authenticated service, the right protocol |
| F02 | A known causal relationship, stated | The extractive path makes an evidence-linked link with no chat extraction |
| F03 | A new kind of relationship | A checked provisional category used to classify; unknowns kept |
| F04 | Correction, negation, chronology | The contradiction is represented; coming first in time is not promoted to a cause |
| F05 | Deferred evidence | All source text indexed; a later targeted question recovers a low-priority fact |
| F06 | An interrupted map resumed | Pending work finishes with no duplicate links and no needless re-extraction |
| F07 | An unchanged folder | Finished stages reused; pending work stays visible and moves on |
| F08 | A simple graph answer with no chat model | A deterministic answer or an explicitly limited result; no planner needed |
| F09 | A dynamic multi-step loop | A new observation changes the actions on offer; repeated or no-progress actions are bounded |
| F10 | A novel, ambiguous task | An explicit reason to escalate; the checked result returns to the controller |
| F11 | The decision service fails | No false negative; the fallback, deferred or limited mode is visible |
| F12 | Evidence integrity | Unicode offsets, names, dates, figures and unsupported claims handled right |
| F13 | Cache identity | Model, schema and source revisions invalidate what depends on them, nothing else |
| F14 | File and project boundaries | Read A and edit B, ambiguous names, injection and an untrusted host all fail closed |
| F15 | The `harness` command and the window alike | The same core and effective settings, the right pending coverage and provenance |
| F16 | No duplicate extraction | A cold known-domain map succeeds with a refusing chat model; no generative extraction followed by classification |
| F17 | Enough evidence before writing | A multi-hop question has its evidence before the first writer call; a normal answer is written once |
| F18 | Routine claim checking | Supported and contradicted atomic claims settled with no chat model; ambiguity stays explicit or escalates |
| F19 | Category reuse | A new category proposed and checked once, then reused by System One on later examples |
| F20 | System One owns the default path | The trace shows a decision-led normal path in both the command and the window; no hidden planner, no silent chat fallback |

**Path tests built so far**: F01 to F20 (F20 for an ordinary question), each on the product's shipping defaults (S463), but the eleven of the readers' work at map time, which since arc F1 drive the parked deep map, each with a fast version at question time; those of System One's loop with the direct path off, as the loop serves a question not written from the folder at once. In F14 the model makes the call it
must not and the person refuses or is not there: the test reads the file's bytes, what reached each host, and
the words naming what was refused.

## When the milestone is met

**Met, 20 December 2026** (S465). The live smoke ran on the model hosts from the command and the window; the report,
kept with the product owner, gives the matrix of implemented, tested and remaining, the final commits, the files and
symbols changed, the [Call-site ledger](Call-Site-Ledger), the trace assertions, the paths that still need the chat
model, and the limits left. Two findings of the smoke were
fixed in it (S464): the window offered a writer that writes once the tools that change files, so it wrote twice; and a
map beside an ask could lock the project's file. What is left is the final step, the benchmark and calibration.


1. **Pin the local tip** and report where it differs from the review.
2. **A minimal functional smoke** of the present build to establish the wiring; fix blockers; then the inversion
   and the work to complete it, with the targeted tests after each coherent change. No benchmark loops, score
   sweeps, paired A/B tests or hardware comparisons.
3. **At the next natural test point, a report**: a matrix of implemented, tested and remaining; the exact commits;
   the files and symbols changed; which paths still need the chat model, and why; unresolved coverage or security
   limits. It attaches the call-site ledger (which calls were removed or bypassed, which remain and why) and the
   trace assertions. A deviation still open is reported as incomplete, never as a met milestone.
4. **Only after the inversion is complete**, the final benchmark and calibration: total time and each stage's
   cost, graph recall and precision, false causal claims, evidence quality, missed contradictions, the fallback
   rate and resource use on the actual hardware, judged against independent labels written by people, not by the
   model under test. Benchmarking tunes the design; it is not a vote on adopting System One. Whether it compares
   a pinned earlier build is open ([Decisions](Decisions#open-decisions)).
