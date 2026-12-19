Every backlog story that is Proposed or Active in E28, the inversion, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). No story of the inversion is open: arc I5's stories are written here once the product owner agrees them.

## E30 Near the frontier

Arc N1, straight to the answer, is built (S450, S451, S452, S454). Arcs N1, straight to the answer, and N2, the chat model writes from little, are built. Arc N3, lists answered quickly, is under way ([Backlog](Backlog#first-near-the-frontier-e30)): on the usual path a list across the folder waited 111 s for its first word, 81 s of it the writer thinking over three times the folder's text; on the direct path, under a second.

### S453 · "Check sources": the full check asked for from an answer
**MoSCoW-Should** · `assumption` · Needs: S456 · Proposed

As a person who must rely on an answer, I want to ask for the full check on it, so that I decide when the slower check is worth its wait.

**Acceptance criteria**
- [ ] An answer checked the quick way offers "Check sources"; the full check then runs on it, and its marks, corrections and words replace the quick check's.
- [ ] A project or a kind of task can be set to check in full every time.
- [ ] Failure states: no chat model for the checker role says so, and the quick check's result stands.

### S459 · The writer thinks only where it pays
**MoSCoW-Must** · `assumption` · Needs: S458 · Active

As a person asking a question of a large folder, I want the answer to start soon, so that the Companion is usable for everyday questions.

**Acceptance criteria**
- [ ] Where System One judged the material enough (the start or the gate), the writer writes with no thinking; elsewhere it thinks at low effort.
- [ ] A lever, `write-think`, sets it on the scoreboard: `judged` (the default), `low`, or `host` (the host's own effort).
- [ ] What the writer did shows where the run is explained: thought, or wrote at once.

### S460 · The writer is sent one copy of what was found
**MoSCoW-Must** · `assumption` · Needs: S458 · Active

As a person waiting for an answer, I want the writer to read only what it needs, so that it starts sooner and loses nothing.

**Acceptance criteria**
- [ ] The writing call carries what the look-ups found once: the evidence packet or the passages, not both, chosen by the scoreboard's `material` lever.
- [ ] The writing call's size on the list question is at most half of what it was (56,000 characters).
- [ ] Failure states: material the packet cannot lay out still reaches the writer as passages.

### S461 · A folder past one reading answered from its chosen documents, whole
**MoSCoW-Must** · `assumption` · Needs: S455, S459 · Active

As a person with a large folder, I want a question answered as quickly as on a small one, so that the folder's size does not decide the wait.

**Acceptance criteria**
- [ ] Where the folder does not fit one reading, System One chooses the documents the question bears on, and they are written from whole, at once, as the direct path writes a folder, up to a room set from the measure.
- [ ] Where the chosen documents do not fit the room, the usual path runs, as now.
- [ ] The scoreboard gains an invented folder past one reading and list questions over it, with references written by the assistant.
- [ ] Failure states: System One not answering leaves the usual path.

### S462 · A list written item by item
**MoSCoW-Should** · `assumption` · Needs: S455 · Active

As a person asking what was agreed and whether each thing was done, I want every item and its state, so that nothing agreed is lost from the answer.

**Acceptance criteria**
- [ ] A question that asks after several things and the state of each is written item by item, each with its state and source, on the direct path and on the usual one.
- [ ] One answer in the window shows one writing step, not three.
