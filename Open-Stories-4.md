Every backlog story that is Proposed or Active in E28, the inversion, E29, a folder useful at once, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). Arc I5, proven, is built (S463 to S465): the inversion is complete, and E28 has no open story.

## E29 A folder useful at once

Arc F1, fast prep, is agreed (the product owner, 20 December 2026; ADR 0153): a usable map of a folder in under 5 minutes, depth at question time. Built in full, then measured and refined, and merged into `dev` ([Where the time goes](Where-the-Time-Goes)). What leaves the map is switched off behind one setting, never deleted. All twelve stories are built (S470 to S481) and measured; S481 leaves the window's idle trigger, which needs a thread of its own, as the window's other work waits behind its map jobs.

Arc F2, chosen quickly and cited right, is agreed (the product owner, 20 December 2026): what arc F1's measure left, its
three stories built in one go and measured at its end.

### S482 · Cards chosen quickly: two rankings in turn
**MoSCoW-Must** · `assumption` · Needs: S478 · Built (`b4d203d9`); owed: its measure, with the arc

As a person asking a large folder, I want a cold answer's first word within 10 seconds without losing the document that
says what was done, so that a question is quick and still right.

**Acceptance criteria**
- [x] On the fast map, where more cards stand than are scored, the cards System One scores are taken in turn from
  search's ranking and from code's ranking by the question's words in each document's best sentence, those the question
  names first; 40 at most (`assumption`: five rounds of eight), not 96.
- [x] A document search ranks past the cut, whose sentence shares the question's words, is scored (a path test).
- [ ] Measured with the arc: the ten scoreboard questions over the 71-document invented folder, three asks against
  `question-cards=off`: a cold first word under 10 s, key lines made not below arc F1's 18.7 of 30.

### S483 · A claim cited to the passage that states it
**MoSCoW-Must** · Needs: S456 · Built (`c3d6bfa6`); owed: its measure, with the arc

As a person relying on a checked answer, I want a true claim cited to the passage that states it, so that a fact from a
second document is not marked unsupported for citing the first.

**Acceptance criteria**
- [x] Where the check finds a claim's fact not stated by the passages it cites, it looks in the other passages the run
  was shown, as the check does, and cites the one that states it; the claim is then stated, with both sources.
- [x] Nothing the run was not shown is cited; a fact no shown passage states is marked as now.
- [x] A path test: an action from minutes and its doing from a log, cited only to the minutes, ends cited to both and
  stated, the chat model refusing every call.

### S484 · The command says what the fast map has read
**MoSCoW-Should** · Needs: S471, S479 · Built (`2acff18b`)

As a person mapping from the command line, I want its help and its reading statement to say what the fast map and depth
have done, so that I am not told every passage waits to be read.

**Acceptance criteria**
- [x] `harness map --help` says what the fast map does and that depth comes with a question; the deep map is named as
  the `deep-map` lever's.
- [x] On a fast-mapped project, where the reading is stated (an ask's end, `harness project reading`), it says how many
  documents are carded and how many read in depth, the rest waiting for a question.

### S485 · The deep map as an option
**MoSCoW-Could** · `assumption` · Needs: S471 · Proposed

As a person who wants a folder read through before asking, I want to choose the deep map, so that every document is
read for its things and causes before the first question, knowing how long that takes. Not for now (the product owner,
20 December 2026): the deep map stays parked behind the `deep-map` lever until this is taken up.

**Acceptance criteria**
- [ ] The deep map is one choice beside the map, off by default; the fast map stays the map a person gets (ADR 0153).
- [ ] Before it starts, the choice says how long the folder's deep map is likely to take.
- [ ] Measured against the fast map on the scoreboard's questions before it is offered.

## E30 Near the frontier

Arcs N1 to N3 are built ([Backlog](Backlog#first-near-the-frontier-e30)). Arc N4, lists without the wait, is built (S466 to S469); its measure was dropped for arc F1 (the product owner, 20 December 2026).

### S453 · "Check sources": the full check asked for from an answer
**MoSCoW-Should** · `assumption` · Needs: S456 · Proposed

As a person who must rely on an answer, I want to ask for the full check on it, so that I decide when the slower check is worth its wait.

**Acceptance criteria**
- [ ] An answer checked the quick way offers "Check sources"; the full check then runs on it, and its marks, corrections and words replace the quick check's.
- [ ] A project or a kind of task can be set to check in full every time.
- [ ] Failure states: no chat model for the checker role says so, and the quick check's result stands.
