Every backlog story that is Proposed or Active in E28, the inversion, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

### Arc I1 · Trace, check and ledger

### S403 · The call-site ledger
**MoSCoW-Must** · Needs: S398 · State: Proposed

As the product owner, I want every place the chat model is called listed with why it is called today and what replaces it, so that the inversion's progress is seen call by call.

**Acceptance criteria**
- [ ] A wiki page lists each chat purpose: its source symbol, today's reason, its replacement (code, System One, or a justified call to the chat model), the intended normal path, and the arc that moves it. Calls made through the planner, the extractor, the writer, the support check and fallbacks are included.
- [ ] A check anyone can run compares the purposes the code lists with the page's rows: none missing, none extra.
- [ ] The page holds symbols and reasons only: no timings, counts of recorded runs, or anything from a real folder.
- [ ] Failure states: a purpose added in code with no row fails the check, naming it.

**Specified by:** [The inversion](The-Inversion#the-order-of-work) (1).

### S404 · The README, the set-up and the `harness` help made true
**MoSCoW-Must** · Needs: S400 · State: Proposed

As a person setting up the app, I want the README, the set-up and the help to name the models and behaviour the code actually has, so that I am not set up for the wrong ones.

**Acceptance criteria**
- [ ] They name Decider v1.3 as the decision model and Flash as its fallback, the chat model, how roles are pinned, the protocols, the reader's modes, and what happens when an ability is missing.
- [ ] No claim remains that Flash is the only decision model, or that decisions are optional or in shadow.
- [ ] The help's example host name is a made-up one.
- [ ] Code comments that cite the old spec's paths point at this wiki's pages; a test finds none left.
- [ ] Every `harness` command line in the README parses.
- [ ] Failure states: a README command that no longer parses fails that test, naming the line.

**Specified by:** [The inversion](The-Inversion#before-the-inversion) (4).
