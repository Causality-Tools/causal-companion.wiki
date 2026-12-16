Every backlog story that is Proposed or Active in E28, the inversion, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3 is built in part (S411, S412, S414 to S416, S418, S419, S421). The next stories are written here once the product owner agrees them.

### S420 · A decision role can be pinned
**MoSCoW-Could** · Needs: S399 · Active: b0056840, fb779202. Left: the Hosts screen.

As a person with two hosts serving System One, I want to say which model makes each kind of decision, so that a run asks the one I chose.

**Acceptance criteria**
- [x] `harness host pin` and `unpin` take `decision`, `decision-fallback` and `locate`, only to a listed decision model; the README says how.
- [ ] The Hosts screen pins them too.
- [x] A pinned decision model is the one asked; an unpinned role is routed as before (the first model found serving it).

### S431 · A question starts from what fits it, in one reading
**MoSCoW-Must** · Needs: none · Active (ADR 0141).

As a person asking about a large folder, I want the run to start from the few summaries that fit my question, so that a short question is not answered by reading about every document.

**Acceptance criteria**
- [ ] A run starts from the project's summary, then those of the documents search finds for the question and of their folders; never every document's.
- [ ] What it starts from fits one reading, so it is never read in parts.
- [ ] No document is read whole before the run, and System One is not asked of each one.
- [ ] The old start is kept behind a lever left off, and "How this answer was made" says what the run started from.

### S432 · A question is answered from the Wiki and the map first
**MoSCoW-Must** · Needs: S431 · Active (ADR 0141).

As a person with a mapped folder, I want a quick question answered from the Wiki and the map already made, so that the answer does not wait for the documents to be read again.

**Acceptance criteria**
- [ ] The run starts from the person's own Wiki pages that fit, then the app's Wiki pages and the map's links, each with the passage behind it.
- [ ] System One judges whether they answer the question. Sure that they do, the chat model writes once, with no plan and nothing looked up.
- [ ] A follow-up in a chat takes the same way; unsure, short or unanswered, it goes on as before, and the step says so.
- [ ] Every claim cites a passage, never a page the app wrote.
- [ ] A plain fact the map holds is still answered with no chat model.

### S433 · Search's passages answer what the Wiki does not
**MoSCoW-Must** · Needs: S432 · Active (ADR 0141).

As a person whose question the Wiki does not cover, I want the best passages read next, so that the run looks further only when it must.

**Acceptance criteria**
- [ ] Short of an answer, the run reads search's best passages beside the Wiki, within the same reading, and System One judges again.
- [ ] Sure they are enough, the chat model writes once. Otherwise the run picks look-ups and judges them, as before.
