Every backlog story that is Proposed or Active in E28, the inversion, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). Arc I5, proven, is built (S463 to S465): the inversion is complete, and E28 has no open story.


## E30 Near the frontier

Arcs N1 to N3 are built ([Backlog](Backlog#first-near-the-frontier-e30)). Arc N4, lists without the wait, is agreed (the product owner, 20 December 2026): on a folder past one reading a cold list question waited 21 s for its first word, about 15 s of it System One scoring every document's summary, one call each.

### S466 · Score fewer documents
**MoSCoW-Must** · `assumption` · Needs: S461 · Active

As a person asking about a large folder, I want the documents that may answer chosen quickly, so that the first word comes soon.

**Acceptance criteria**
- [ ] Code ranks the folder's documents by their best passage in the search the question already makes, by words and meaning; System One scores only the first 24 (`assumption`); the rest are said as not scored, and a document with no summary is still read.
- [ ] On the large invented folder a cold list question's first word comes in under 10 s, and on three asks the nearness is not clearly lower.

### S467 · A shorter state to score
**MoSCoW-Should** · `assumption` · Needs: S466 · Active

As a person asking about a large folder, I want each document scored from less text, so that scoring is quicker still.

**Acceptance criteria**
- [ ] Each summary is cut to its first 600 characters for scoring (`assumption`), the question first, so the host keeps what repeats.
- [ ] Kept only where the arc's measure shows it quicker and the nearness not clearly lower.

### S468 · The checks before the run, together
**MoSCoW-Must** · Needs: S461, S464 · Active

As a person asking, I want what System One reads before the run read at once, so that none waits on another.

**Acceptance criteria**
- [ ] The task's kind, whether a file was asked for, and the documents' scores are asked together, not one after another; the trace shows them overlapping.
- [ ] Every path test passes unchanged.

### S469 · The evidence packet alone
**MoSCoW-Should** · `assumption` · Needs: S460 · Active

As a person asking on the usual path, I want the writer sent only what answers, so that it writes sooner.

**Acceptance criteria**
- [ ] Where System One judged what was found enough, the writer is sent the evidence packet alone, not the run's material beside it.
- [ ] The writing call is measurably smaller, and on three asks the nearness is not clearly lower.

### S453 · "Check sources": the full check asked for from an answer
**MoSCoW-Should** · `assumption` · Needs: S456 · Proposed

As a person who must rely on an answer, I want to ask for the full check on it, so that I decide when the slower check is worth its wait.

**Acceptance criteria**
- [ ] An answer checked the quick way offers "Check sources"; the full check then runs on it, and its marks, corrections and words replace the quick check's.
- [ ] A project or a kind of task can be set to check in full every time.
- [ ] Failure states: no chat model for the checker role says so, and the quick check's result stands.
