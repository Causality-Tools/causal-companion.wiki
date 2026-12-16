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
- **Checked against the code first.** The review read the public `dev` branch, not a pinned commit. Each finding
  was checked at the tip on 14 December 2026 (`ddabc7d0`) and holds ([System One first](System-One-First#where-the-code-falls-short)).
  A finding found fixed later is shown by a functional path test, never built twice. Existing modules are
  extended, not written again.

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

1. **Model identity and capabilities.** List the model hosts' actual endpoints, model ids, immutable model
   identities, protocols, permissions and effective decision and Locate abilities. Check one made-up choice, a
   yes or no, a score, a Locate over non-ASCII text, and one generation by the chat model. No timing target,
   repeats or downloads. Pin the models to their roles in the existing host registry. A missing capability fails
   visibly; the chat model never stands in for a typed decision.
2. **Effective defaults.** Audit what the `harness` command, the window and migrated projects actually run, not
   only what exists. `Levers::default` (`crates/app/src/lib.rs`) turns on the provisional pick, further look,
   routing and triage, but leaves the reader at `Order`, which defers nothing. The intended profile must reach
   the actual map and run, and run reports show the effective policy. Keep one coarse rollback switch, not a
   second harness.
3. **Permission apart from inference.** `asked_for_in_the_task` (`crates/app/src/work.rs`) uses a named-file test
   and a file-intent decision at 0.5. Not a shown exploit, but a safety-sensitive path: a classifier may suggest
   intent, never grant authority. Require the exact operation and the exact target, authorised by the person or a
   scoped approval; otherwise ask. Test mixed instructions (read A, edit B), negation, ambiguous names, deletion
   against edits, and hostile source text. Approval signatures, the sandbox and backups stay; egress and project
   trust are never weakened.
4. **README, set-up and `harness` help** name the models actually supported, the role pins, endpoints and
   protocols, the reader modes and what happens when something is missing. Remove claims that Flash is the only
   model used, or that decisions are optional or in shadow. Check the command syntax in the code, never guess it.

All four are built, in arc I1: `harness host check` (S400); the settings and models each map and answer ran with
(S401); a change to a file granted only by the person's own words, bound by code (S402, ADR 0132); the README and
help (S404). Arc I2 makes `Defer` the reader's default.

## Mapping and reading

### A. Extractive and discriminative first

As built in arc I2, a map finds candidate things by rule (`cc-extract/src/found.rs`: names, dates, amounts and
the clauses either side of a word of time) and System One types them. **Causes are System One's alone** (S426): it is
asked of each statement of a document what came of it, with no word of cause needed and across paragraphs
([how](Reading-a-Folder#causes)). Focus then classifies who, when and where. The chat model reads only the passages
left over. Focus keeps its caps of 24 passages a map and 10 first pairs a passage, and 400 characters' proximity. Locate answers a specific description but not a list, so it is used for a link's words, not to find
candidates. Not yet built: candidates from the graph's aliases.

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

The reader supports `Order` and `Defer`; its queue (`cc-extract/src/reader/queue.rs`) has coverage floors, a
stable low-priority sample, a deferred share and a weighted curiosity heuristic. `Defer` is the default since
arc I2: a part the skim scores low throughout gets no things, focus or reading in that map, stays indexed and is
kept, and the map's report counts the passages indexed, skimmed, looked at, put off, waiting and failed.

- **Bounded deferred reading becomes the normal profile** once these tests pass. Indexing, an explicit report of
  incomplete coverage, and a manual full read all stay. Unread text is never absence of evidence.
- **First-pass cards stay text-only**, apart from novelty scores that depend on the graph. Refresh what becomes
  relevant, already read or deferred, without invalidating the whole folder when the graph changes. Reprioritise
  on new entities, contradictions, categories and questions. A question's own reading can reach any deferred
  text, not only mapped facts.
- **Keep the simple heuristic**; no research-grade optimiser before the inversion is done. Test fairness,
  persistence, cancelling, resuming, caps and recovery of low-priority evidence: a rare, decisive exception in a
  low-ranked section is still found by a targeted question.

### C. The living ontology

Categories (`cc-extract/src/categories.rs`) are proposed in batches of 12 passages of up to 1,500 characters,
with verbatim examples checked, and admitted as provisional; focus freezes them before it classifies. Since arc I2
discovery comes before focus in the same map, and once a category stands only focus queues unknowns. A new, high-impact one-off stays visible even when it does
not earn a permanent type. Each category carries a definition, a parent, domain and range, a direction, positive
and negative examples, provenance, status and version. Subsumption is checked by meaning, not only by verbatim
evidence; a specialised relation is not causal by default, and no transitivity is inferred from a name. A new
category never discards an existing assertion or forces a false parent. Only the candidates a changed definition
touches are classified again. A newly admitted type is usable in the same pass, old candidates can be revisited,
and removing or merging a category retracts or redirects what was derived from it. Open proposals are shown, and
the backlog is worked fairly under the caps.

## System One owns the agent's loop

Today the core (`offer.rs`, `run.rs`) has bounded first picks, a plain-fact path from the graph and look-up
selection. Since arc I3, System One judges what was found before any writing; short, code rebuilds the offer
from what the look-ups found, for at most three rounds, and a plan the chat model wrote returns to the same
judgement. The further look after writing stays only where that judgement is not asked or fails. Since arc I3 a run starts with no chat model where System One is on, and a question naming no thing
the map resolves is offered the things in the passages search found; `task_candidates` still offers at most
three things and three documents.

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

- **The support check.** It has the chat model split facts and judge every one System One did not confidently
  reject: a reasonable safeguard, but a costly step. Start from typed atomic claims and evidence handles, check
  numbers, dates and entities in code, and have System One classify support, contradiction and insufficiency.
  Ambiguous or nuanced claims still go to the chat model. A model's peak probability is not calibrated truth.
  Unsupported statements stay marked; an invented citation or a missing check is never counted as verified; no
  line is relaxed before the final evaluation.
- **Batch and pace.** The core asks the way-of-working decision and each look-up apart, and focus works passage by
  passage and pair by pair. Bundle questions on the same state, keep ids stable, cap concurrency at the hosts'
  actual capacity, and reuse the host lanes and the cache. Never replace a millisecond look-up with a model call
  about whether to do it. Add light spans for queue wait, inference, retrieval, the database and the reason for a
  fallback; no performance campaigns.
- **Cache identity.** `relevance_for` reads by passage and question hash only, though a model name is stored.
  Where it is used, include the model's revision or digest, the question's version and the context that matters,
  or invalidate on a provider change. Check every derived cache (focus, proposals, the skim) the same way,
  including a change of Locate ability or quantisation alone. Never confuse a cache of immutable source with
  assessments that depend on the graph.
- **Caps and the backlog.** A map the app starts on its own skips categories, focus and joining. Optional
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
- **Found by the team's own assessment**: Stop does not reach the support check, and its calls sit outside the
  run's budget; a contradiction answer for a passage tried in the second search is thrown away; the question is
  embedded several times in one ask; Stop does not reach a Locate request waiting in a host's queue.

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

## When the milestone is met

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
