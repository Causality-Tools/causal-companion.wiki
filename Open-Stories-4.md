Every backlog story that is Proposed or Active in E28, the inversion, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3 is built in part (S411, S412, S414 to S416, S418, S419, S421, S431 to S436); S413, S417 and S420 finish it. Arc I4, checks and caches, is S440, S397 and S441 to S449, agreed on 19 December 2026 and built in that order. Arc I5's stories are written here once the product owner agrees them.

### S420 · A decision role can be pinned
**MoSCoW-Could** · Needs: S399 · Active: b0056840, fb779202. Left: the Hosts screen.

As a person with two hosts serving System One, I want to say which model makes each kind of decision, so that a run asks the one I chose.

**Acceptance criteria**
- [x] `harness host pin` and `unpin` take `decision`, `decision-fallback` and `locate`, only to a listed decision model; the README says how.
- [ ] The Hosts screen pins them too.
- [x] A pinned decision model is the one asked; an unpinned role is routed as before (the first model found serving it).

### S413 · System One makes the plan's two bounded choices
**MoSCoW-Should** · `assumption` · Needs: S411 · State: Proposed

As a person in a chat, I want "and why did that happen?" answered without a plan being written first, so that a follow-up is as quick as the question before it.

**Acceptance criteria**
- [ ] A follow-up that refers back ("that", "it", "and why?") is bound by code to the things and evidence of the turn before, and offered that turn's thing: answered with no `plan` call (path test, a chat model that refuses).
- [ ] System One says whether a follow-up stands on its own, at a line (`assumption`: 0.6); unsure, the planner as today.
- [ ] A project still holding more than its default perspective has one picked by System One with no `plan` call.
- [ ] Failure: nothing in the turn before binds. The planner plans as today where a chat model is set up; with none, the run goes on from the task's own words and says so.

**Specified by:** [Asking](Asking#follow-up-turns-of-a-chat), [Call-site ledger](Call-Site-Ledger) (`plan`).

### S417 · The writer's room fitted by code
**MoSCoW-Could** · Needs: S415 · State: Proposed

As a person asking of a long reading, I want what the writer reads fitted to its room by code, so that no extra model call reads a part apart or sums up my chat.

**Acceptance criteria**
- [ ] A reading longer than the writer's room is ranked and cut to fit by code and System One: one writing call, no `read-part` (path test).
- [ ] A part is read apart only where a long document must be read whole.
- [ ] A long chat carries its earlier turns by evidence handle; `compact-history` is asked only once the prose that must be carried passes the room.
- [ ] Failure: System One away. The lines are cut in search's order, and the step says so.

**Specified by:** [Asking](Asking#looking-up-and-writing), [Call-site ledger](Call-Site-Ledger) (`read-part`, `compact-history`).

### S440 · The question is embedded once and searched once
**MoSCoW-Must** · Needs: S136 · State: Proposed

As a person asking, I want my question turned into a vector once and the folder searched once, so that an ask does no work twice.

**Acceptance criteria**
- [ ] Within one ask, the same text is embedded once for the same model, counted at the model worker's stub; a question cut to the search's 200 characters is another text.
- [ ] Each channel (words, meaning) is searched once per project for the same text, at the deepest depth the ask needs; the search tool is handed the prepared passages and searches nothing again.
- [ ] The thirty System One reorders and the tool's two hundred are the lists they were before: tested with more than 200 hits, a passage found in both channels only past 50 deep, and paging.
- [ ] A prepared passage is checked again against the project's access and its source before it is shown; changed, the search runs again.
- [ ] Failures, each as before: no embedding model (words alone, said), a failed reordering (search's order, said), a project drawn on that is away (named).

**Specified by:** [Asking](Asking#before-the-run-the-material), [The inversion](The-Inversion#completing-the-inversion).

### S397 · Cache identity proven, and a miss says what changed
**MoSCoW-Must** · Needs: S394 · State: Proposed

As a person who changes a model or a document, I want only what depends on the change asked again, so that a saved reply is never stale and never wasted.

**Acceptance criteria**
- [ ] F13, one thing changed at a time: the model's digest, its precision, its Locate ability, a question's wording, a passage's text, the ontology. Each asks again only what depends on it (the skim, things, causes, focus, the reordering, the fact check); nothing else.
- [ ] A change of display setting asks nothing again.
- [ ] A Private project's saved replies never answer another project.
- [ ] The saved vector's key tells a question from a passage.
- [ ] A reply that timed out or was too long is never saved as a "no".
- [ ] A call that misses the cache says which part of its request changed.

**Specified by:** [Reading a folder](Reading-a-Folder#what-is-kept-and-what-is-asked-again), [The inversion](The-Inversion#completing-the-inversion).

### S441 · Claims code wrote are checked as typed facts
**MoSCoW-Must** · `assumption` · Needs: S435 · State: Proposed

As a person reading a checked answer, I want its plain facts checked by code and System One, so that the check is quick and does not lean on the model that wrote the answer.

**Acceptance criteria**
- [ ] A claim code wrote from the map is one fact as written, and a claim of one short sentence is not sent to be split: no `split-claims` call for either (path test).
- [ ] Numbers, dates and names in a fact are compared in code with the passage it cites, by character, accents and emoji included (F12).
- [ ] F18: with a chat model that refuses, a supported and a contradicted atomic claim are both settled by code and System One.
- [ ] A fact System One is unsure of goes to the chat model; with none answering it reads "not checked", never verified.
- [ ] Failure: System One away. Nothing is cleared or ruled out by it, and the answer says which claims were not checked.

**Specified by:** [Cited answers](Cited-Answers), [Call-site ledger](Call-Site-Ledger) (`split-claims`, `judge-fact`), ADR 0142.

### S442 · An unsupported claim is kept as a caveat
**MoSCoW-Should** · Needs: S441 · State: Proposed

As a person reading an answer, I want a claim its sources do not state marked, not rewritten by another call, so that the answer arrives sooner and hides nothing.

**Acceptance criteria**
- [ ] An answer with claims left unsupported keeps them, marked, with no `repair` call, where the claims that stand still answer the question.
- [ ] A repair is asked only when what stands cannot answer it, and its reason is recorded on the step.
- [ ] Failure: nothing stands. The answer says its sources do not state it, as today.

**Specified by:** [Cited answers](Cited-Answers), [Call-site ledger](Call-Site-Ledger) (`repair`, `correct-claim`).

### S443 · Stop and the budget reach the support check
**MoSCoW-Must** · State: Proposed

As a person who presses Stop, I want the fact check to stop too, so that I am not kept waiting for a check I no longer want.

**Acceptance criteria**
- [ ] Stop ends the support check between facts; the answer shows how many claims were checked, and the rest read "not checked".
- [ ] The check's calls count in the run's budget; past a ceiling it ends the same way, naming the ceiling.
- [ ] Stop reaches a Locate request still waiting in its host's queue.

**Specified by:** [Asking](Asking#budgets-stop-and-failures), [The inversion](The-Inversion#completing-the-inversion).

### S444 · A contradiction found in the second search is kept
**MoSCoW-Must** · State: Proposed

As a person reading a checked answer, I want a passage that contradicts a claim kept wherever it was found, so that no contradiction is thrown away.

**Acceptance criteria**
- [ ] A fact whose first passages say nothing and whose second search finds a passage that denies it is marked contradicted, citing that passage (test).
- [ ] Failure: the second search fails. The fact reads "not checked", never supported.

**Specified by:** [Cited answers](Cited-Answers), [The inversion](The-Inversion#completing-the-inversion).

### S445 · System One away is never a "no"
**MoSCoW-Must** · Needs: S411 · State: Proposed

As a person whose decision model stops answering, I want every step to say so and carry on in a limited way, so that silence is never read as a judgement.

**Acceptance criteria**
- [ ] F11, at each point an ask consults System One (the task's kind, the pick, the reordering, enough-or-short, the fact check): a failure or a timeout is no false negative, is never saved, and the step names the limited mode it took.
- [ ] With a chat model set up but away or refusing, prose nobody can write is the passages found, quoted, as it is with none set up.
- [ ] In a map, an outage does not spend the tries focus has for a passage.

**Specified by:** [Asking](Asking#budgets-stop-and-failures), [Reading a folder](Reading-a-Folder#failures).

### S446 · The command and the window alike, with one coverage statement
**MoSCoW-Must** · Needs: S410 · State: Proposed

As a person, I want one plain statement of how far the folder has been read, the same in the window and the command, so that I know what an answer could and could not have drawn on.

**Acceptance criteria**
- [ ] One statement, from shared code: documents and passages indexed, embedded, skimmed, read closely, put off (with why), failed and unreadable, each with its unit. A passage not read counts as none of the read ones.
- [ ] `harness project reading` and the window show the same statement for the same project (test over both).
- [ ] F15: the same ask from the command and from the window runs the same core with the same effective settings, and reports the same coverage and sources.
- [ ] Failures: no embedding model (embedded reads 0, search by words alone); no System One (nothing skimmed, said).

**Specified by:** [Reading a folder](Reading-a-Folder#the-skim), [Window and screens](Window-and-Screens).

### S447 · The rest of the file and project boundaries
**MoSCoW-Must** · Needs: S402 · State: Proposed

As a person with more than one project and folder, I want every crossing of a boundary refused, so that nothing a document or a model says can reach past the folders I gave.

**Acceptance criteria**
- [ ] F14, each as a path test that fails closed and names what was refused: a run told to read one file and change another; a name that fits two files; text inside a document that asks for an action; a host not trusted for a Private project.
- [ ] A case found open is closed in this story, with its test.

**Specified by:** [Privacy and security](Privacy-and-Security).

### S448 · A wider first offer
**MoSCoW-Should** · `assumption` · Needs: S414 · State: Proposed

As a person whose question words things differently from the documents, I want the things search's passages hold offered beside those my question names, so that a lead is not lost because one name matched.

**Acceptance criteria**
- [ ] The things found in search's first passages, and by a known alias, join those the task names as candidates, each kept once; before, a name that matched kept them out (a tested choice of S414, reversed here).
- [ ] The offer stays small (three things, `assumption`); the rest are kept, named as not yet looked at, and can be offered after an observation.
- [ ] A paraphrased question over two links is offered an action that was not on offer before (path test); candidates left are never counted as looked at.
- [ ] Failure: search finds nothing. The offer is as today, and says so.

**Specified by:** [Asking](Asking#choosing-what-to-look-up), [System One first](System-One-First#still-open) (deviation 7).

### S449 · Light spans on each step
**MoSCoW-Could** · State: Proposed

As a person wondering where an answer's time went, I want each step's time told apart, so that a slow step can be found without a benchmark.

**Acceptance criteria**
- [ ] A step's trace carries its wait in the host's queue, its inference, its retrieval, its time in the database and, where one was taken, a fallback's reason.
- [ ] No text of a source and no key is in a span.

**Specified by:** [The inversion](The-Inversion#completing-the-inversion).
