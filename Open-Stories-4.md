Every backlog story that is Proposed or Active in E28, the inversion, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). No story of the inversion is open: arc I5's stories are written here once the product owner agrees them.

## E30 Near the frontier

Arc N1, straight to the answer, is built (S450, S451, S452, S454). Arc N2, the chat model writes, from little, is under way ([Backlog](Backlog#first-near-the-frontier-e30)): the direct path is the default (S455) and so is the quick check, with a state of its own for a claim whose check was not finished (S456); its two other stories are below.

### S458 · What goes into the chat model is measured and kept small
**MoSCoW-Must** · `assumption` · Needs: S452, S455 · Proposed

As the product owner, I want to see how much each path sends the chat model and what that costs in waiting, so that each path sends no more than its answer needs.

**Acceptance criteria**
- [ ] The scoreboard reports the prompt tokens of the call that writes, and of every chat call of a run, as costs compared between arms.
- [ ] The wait to the first word on a folder read for the first time is measured at three folder sizes on the tested hosts, and the direct path's size limit is set from it.
- [ ] The usual path's writing call sends no more than the measure shows its answer needs; what is cut is named with its saving.
- [ ] Failure states: a host that gives no token count reads as not counted, never as zero.

### S453 · "Check sources": the full check asked for from an answer
**MoSCoW-Should** · `assumption` · Needs: S456 · Proposed

As a person who must rely on an answer, I want to ask for the full check on it, so that I decide when the slower check is worth its wait.

**Acceptance criteria**
- [ ] An answer checked the quick way offers "Check sources"; the full check then runs on it, and its marks, corrections and words replace the quick check's.
- [ ] A project or a kind of task can be set to check in full every time.
- [ ] Failure states: no chat model for the checker role says so, and the quick check's result stands.
