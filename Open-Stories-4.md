Every backlog story that is Proposed or Active in E28, the inversion, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). No story of the inversion is open: arc I5's stories are written here once the product owner agrees them.

## E30 Near the frontier

Arc N1, straight to the answer, is built (S450, S451, S452, S454). Arc N2, the chat model writes, from little, is under way ([Backlog](Backlog#first-near-the-frontier-e30)): the direct path is the default (S455, built), and its three other stories are below.

### S456 · Only what System One leaves open goes to the chat model's check
**MoSCoW-Must** · `assumption` · Needs: S451 · Active

As a person waiting for an answer, I want its facts checked by code and System One first and the chat model asked only about what they leave open, so that the check is quick and a claim nobody could judge is not shown as a failed one.

**Acceptance criteria**
- [ ] By default a longer claim is split into its sentences by code, and each fact is checked by code, then System One; the chat model judges only a fact System One was not sure of or did not answer on. Nothing is corrected.
- [ ] A claim with a fact whose check could not be finished (no chat model to judge it, its call failed, the check was stopped or the run reached its ceiling) is open: a state of its own, with why, never shown as stated and never as a failed check.
- [ ] An open claim is not counted as marked in the window's headline, does not revert a promoted form in learning, and is a measure of its own on the scoreboard. It is still left out of a document written from an answer's supported claims.
- [ ] The full check, in which the chat model splits, judges and corrects, stays behind `--check full` and the `full-check` lever.
- [ ] Failure states: with no System One the chat model checks as before; with neither, the check says it did not run.

### S457 · The chat model writes every answer where one is set up
**MoSCoW-Must** · `assumption` · Needs: S450 · Proposed

As a person asking a plain fact, I want it answered in a sentence that answers it, so that I am not given links of the map to read as an answer.

**Acceptance criteria**
- [ ] With a chat model set up, a plain fact or a stated cause the map answers is written by the chat model from the links System One judged to answer it and the passages they quote, and nothing else of the folder.
- [ ] With no chat model, code writes it from the links as before.
- [ ] The earlier way, code writing it where a chat model is there too, stays behind a lever left off.
- [ ] Failure states: a chat model that does not answer when asked to write leaves code to write from the links, and the answer says so.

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
