Every backlog story that is Proposed or Active in E28, the inversion, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3 is built in part (S411, S412, S414 to S416, S418, S419, S421, S431 to S436). The next stories are written here once the product owner agrees them.

### S420 · A decision role can be pinned
**MoSCoW-Could** · Needs: S399 · Active: b0056840, fb779202. Left: the Hosts screen.

As a person with two hosts serving System One, I want to say which model makes each kind of decision, so that a run asks the one I chose.

**Acceptance criteria**
- [x] `harness host pin` and `unpin` take `decision`, `decision-fallback` and `locate`, only to a listed decision model; the README says how.
- [ ] The Hosts screen pins them too.
- [x] A pinned decision model is the one asked; an unpinned role is routed as before (the first model found serving it).
