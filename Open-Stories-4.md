Every backlog story that is Proposed or Active in E28, the inversion, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). Arc I5, proven, is agreed (the product owner, 20 December 2026): S463 to S465.

### S463 · Every F test on the shipping defaults
**MoSCoW-Must** · Needs: S455 to S462 · Active

As the product owner, I want the inversion's tests to run the product as people run it, so that a pass proves the shipped path and not one only tests take.

**Acceptance criteria**
- [ ] Each of F01 to F20 runs on the product's normal defaults; a test that needs another setting says which and why.
- [ ] What fails on the defaults is fixed in the product, never by a setting only tests use.

### S464 · The command and the window alike, live
**MoSCoW-Must** · Needs: S463 · Active

As a person asking in the window, I want the same path the command takes, so that an answer is written once and as quickly.

**Acceptance criteria**
- [ ] One live smoke on the approved hosts: the same question from the command and from the window takes the same decision-led path, with one writing call each (F15, F20).
- [ ] The window's repeated writing calls are found and fixed; a map resumed beside an ask does not fail the project's file.

### S465 · The directive's report, and the milestone
**MoSCoW-Must** · Needs: S463, S464 · Active

As the product owner, I want the report the directive asks for, so that I can see the inversion complete or what is not.

**Acceptance criteria**
- [ ] A matrix of implemented, tested and remaining; the commits; the call-site ledger; which paths still need the chat model, and why.
- [ ] Deviations 3, 6 and 7 marked met, or reported incomplete with what is left; The inversion and System One first say where the milestone stands.

## E30 Near the frontier

Arc N1, straight to the answer, is built (S450, S451, S452, S454). Arcs N1, straight to the answer, and N2, the chat model writes from little, are built. Arc N3, lists answered quickly, is under way ([Backlog](Backlog#first-near-the-frontier-e30)): on the usual path a list across the folder waited 111 s for its first word, 81 s of it the writer thinking over three times the folder's text; on the direct path, under a second. S459, the writer thinks only where it pays, S460, what was found sent once, S461, a large folder answered from its chosen documents, and S462, a list written item by item, are built; the arc's measure is owed.

### S453 · "Check sources": the full check asked for from an answer
**MoSCoW-Should** · `assumption` · Needs: S456 · Proposed

As a person who must rely on an answer, I want to ask for the full check on it, so that I decide when the slower check is worth its wait.

**Acceptance criteria**
- [ ] An answer checked the quick way offers "Check sources"; the full check then runs on it, and its marks, corrections and words replace the quick check's.
- [ ] A project or a kind of task can be set to check in full every time.
- [ ] Failure states: no chat model for the checker role says so, and the quick check's result stands.
