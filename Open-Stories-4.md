Every backlog story that is Proposed or Active in E28, the inversion, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). No story of the inversion is open: arc I5's stories are written here once the product owner agrees them.

## E30 Near the frontier

Arc N1, straight to the answer ([Backlog](Backlog#first-near-the-frontier-e30)). The direct path (S450) is built, behind a switch left off until the scoreboard has judged it.

### S451 · Lighter checks by default: the chat model's fact check and correction only when asked
**MoSCoW-Must** · `assumption` · Needs: S441, S442 · Proposed

As a person waiting for an answer, I want it checked by what is quick, and the slow check only when I ask for it, so that I read a checked answer seconds after it is written (ADR 0147).

**Acceptance criteria**
- [ ] By default the support check asks the chat model nothing: code checks figures, dates and names, System One judges each claim, and a claim not stated is kept, marked.
- [ ] A fact System One is not sure of reads as not confirmed, in its own words, never as stated and never as a failure of the check.
- [ ] With the full check asked for (`harness ask --full-check`, and the lever in `harness eval`), the check runs as before: split, the chat model's judgement, one correction.
- [ ] With no System One the chat model still checks, as before.
- [ ] Path tests: a default ask whose checker refuses every call ends checked; the full check makes the checker's calls.
- [ ] Failure states: System One silent on a fact reads "not checked", with why.

### S452 · A scoreboard: how near a frontier model's answer, and how long the wait
**MoSCoW-Must** · `assumption` · Needs: S126, S449 · Proposed

As the product owner, I want one table that says how near each answer is to a frontier model's and how long I waited for it, so that every change to the harness is kept or dropped on a measure (ADR 0146).

**Acceptance criteria**
- [ ] Ten invented tasks over the demo folder, each with a reference answer made once, outside the app, and the quotes it rests on, loaded by `harness eval --set`.
- [ ] The report gives, a task and overall: the reference's sentences found, the traps avoided, the wait to the first word and the wait to done.
- [ ] `direct` and `full-check` are levers of an arm, so a paired run compares them.
- [ ] Run once on the tested hosts; the figures are kept out of the wiki until read with the product owner.
- [ ] Failure states: a key whose quote is not in its file is refused, by name.

### S453 · "Check sources": the full check asked for from an answer
**MoSCoW-Should** · `assumption` · Needs: S451 · Proposed

As a person who must rely on an answer, I want to ask for the full check on it, so that I decide when the slower check is worth its wait.

**Acceptance criteria**
- [ ] An answer checked the light way offers "Check sources"; the full check then runs on it, and its marks, corrections and words replace the light check's.
- [ ] A project or a kind of task can be set to check in full every time.
- [ ] Failure states: no chat model for the checker role says so, and the light check's result stands.
