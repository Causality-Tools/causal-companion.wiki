Every backlog story that is Proposed or Active in E28, the inversion, E29, a folder useful at once, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). Arc I5, proven, is built (S463 to S465): the inversion is complete, and E28 has no open story.

## E29 A folder useful at once

Arc F1, fast prep, is agreed (the product owner, 20 December 2026; ADR 0153): a usable map of a folder in under 5 minutes, depth at question time. Built on the code's `fast_prep` branch, all of it before anything is measured, then a phase of refinement ([Where the time goes](Where-the-Time-Goes)). What leaves the map is switched off behind one setting, never deleted. All twelve stories are built (S470 to S481), not yet measured; S481 leaves the window's idle trigger, which needs a thread of its own, as the window's other work waits behind its map jobs.

## E30 Near the frontier

Arcs N1 to N3 are built ([Backlog](Backlog#first-near-the-frontier-e30)). Arc N4, lists without the wait, is built (S466 to S469); its measure was dropped for arc F1 (the product owner, 20 December 2026).

### S453 · "Check sources": the full check asked for from an answer
**MoSCoW-Should** · `assumption` · Needs: S456 · Proposed

As a person who must rely on an answer, I want to ask for the full check on it, so that I decide when the slower check is worth its wait.

**Acceptance criteria**
- [ ] An answer checked the quick way offers "Check sources"; the full check then runs on it, and its marks, corrections and words replace the quick check's.
- [ ] A project or a kind of task can be set to check in full every time.
- [ ] Failure states: no chat model for the checker role says so, and the quick check's result stands.
