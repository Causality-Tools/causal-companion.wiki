Every backlog story that is Proposed or Active in E28, the inversion, E29, a folder useful at once, and E30, near the frontier, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

Arc I1, trace, check and ledger, is built (S398 to S404), and arc I2, mapping and reading inverted (S405 to S410, S426 to S428). Arc I3, System One owns the loop, is built (S411 to S421, S431 to S436). Arc I4, checks and caches, is built (S397, S440 to S449). Arc I5, proven, is built (S463 to S465): the inversion is complete, and E28 has no open story.

## E29 A folder useful at once

Arc F1, fast prep, is agreed (the product owner, 20 December 2026; ADR 0153): a usable map of a folder in under 5 minutes, depth at question time. Built on the code's `fast_prep` branch, all of it before anything is measured, then a phase of refinement ([Where the time goes](Where-the-Time-Goes)). What leaves the map is switched off behind one setting, never deleted.

### S470 · Where the time goes: the page and its diagrams
**MoSCoW-Must** · Proposed

As the product owner, I want to see how a map, a question and our way of working run, and which rules slow them, so that nothing about the work is invisible to me.

**Acceptance criteria**
- [ ] A page holds mermaid flows of a map and a question today and with fast prep, and of how we work, with the times measured so far.
- [ ] It lists the rules that slowed us, each with what it cost and what changes.

### S471 · The map's steps timed, and side by side where they can be
**MoSCoW-Must** · Needs: S473 · Proposed

As a person mapping a folder, I want the map to take only as long as its slowest step needs, so that it is ready in minutes.

**Acceptance criteria**
- [ ] The map's report says how long each step took.
- [ ] Steps that need nothing of each other run side by side: System One's labels beside the code's topics.
- [ ] One setting puts the map-time deep reading back as it was (parked, not removed).

### S472 · Indexing by meaning at full speed
**MoSCoW-Must** · `assumption` · Proposed

As a person mapping a folder, I want its passages indexed by meaning in about a minute, so that the quick step is quick.

**Acceptance criteria**
- [ ] The in-app embedding model uses the processor's cores, not four threads, and takes passages in batches.
- [ ] `assumption`: indexing is what took most of the 29 minutes before the reading began; the step times (S471) show it.

### S473 · A card for every document, by code
**MoSCoW-Must** · Proposed

As a person asking about a folder, I want each document described at map time without a model, so that the app knows where to look.

**Acceptance criteria**
- [ ] Each document's card holds its kind, dates, people and organisations (email headers and signatures included), amounts, files it names, headings, key phrases and its key sentences, chosen by meaning.
- [ ] A card is made again only when its document changes.

### S474 · System One labels each card
**MoSCoW-Must** · Needs: S473 · Proposed

As a person asking about a folder, I want each document's topic and what it holds known before I ask, so that a question goes to the right documents.

**Acceptance criteria**
- [ ] One System One call per card, eight at once, gives its topic and whether it holds decisions, actions, dates and causes.
- [ ] Failure states: with no System One, the card stands without its labels and the map says so.

### S475 · Topics, by meaning
**MoSCoW-Should** · Needs: S473 · Proposed

As a person asking about a folder, I want its documents grouped into topics, so that a broad question finds each part of the folder.

**Acceptance criteria**
- [ ] Documents are grouped by their meaning, each group named by its key phrases, by code.

### S476 · The graph from the cards
**MoSCoW-Must** · Needs: S473, S475 · Proposed

As a person asking about a folder, I want the people, dates and topics a question names to lead to the documents that mention them.

**Acceptance criteria**
- [ ] The graph links each document to the people, organisations, dates and topics on its card, to its most similar documents, and to the email it replies to.
- [ ] Each link names the passage it came from.

### S477 · The living Wiki, extracted
**MoSCoW-Must** · Needs: S476 · Proposed

As a person opening a folder, I want a Wiki of its key information at once, so that I can see what it holds before I ask.

**Acceptance criteria**
- [ ] The project's Wiki gains a home page, a page per topic and per person or organisation, a timeline and a card per document, written by code from the map.
- [ ] Every line is quoted from or links to its source; none is written by a model.

### S478 · Choosing from the cards
**MoSCoW-Must** · Needs: S474, S476 · Proposed

As a person asking a list question of a large folder, I want the documents chosen from what the map knows, so that no summary is needed first.

**Acceptance criteria**
- [ ] System One scores a document from its card where it has no summary.
- [ ] The names and dates in a question lead through the graph to their documents, beside the search.

### S479 · Depth at question time
**MoSCoW-Must** · Needs: S478 · Proposed

As a person asking a question, I want the chosen documents read in depth while I wait, and only those, so that a deep answer costs no map.

**Acceptance criteria**
- [ ] The deep readers run on the chosen documents only, side by side, during the question.
- [ ] A document already read in depth is not read again.

### S480 · What a question found is written back
**MoSCoW-Must** · Needs: S479 · Proposed

As a person asking again, I want what an earlier question found kept, so that the next one starts from it.

**Acceptance criteria**
- [ ] What the depth found joins the graph, and the living Wiki's pages of its documents, topics and people show it, linked to its sources.

### S481 · Deepening in the background
**MoSCoW-Could** · Needs: S479 · Proposed

As a person who leaves the app open, I want it to read the folder in depth while I do not ask, so that later questions are quicker.

**Acceptance criteria**
- [ ] With nothing asked, the most linked documents not yet read in depth are read, one batch at a time.
- [ ] A question stops it at once; it never holds up a map or a question.

## E30 Near the frontier

Arcs N1 to N3 are built ([Backlog](Backlog#first-near-the-frontier-e30)). Arc N4, lists without the wait, is built (S466 to S469); its measure was dropped for arc F1 (the product owner, 20 December 2026).

### S453 · "Check sources": the full check asked for from an answer
**MoSCoW-Should** · `assumption` · Needs: S456 · Proposed

As a person who must rely on an answer, I want to ask for the full check on it, so that I decide when the slower check is worth its wait.

**Acceptance criteria**
- [ ] An answer checked the quick way offers "Check sources"; the full check then runs on it, and its marks, corrections and words replace the quick check's.
- [ ] A project or a kind of task can be set to check in full every time.
- [ ] Failure states: no chat model for the checker role says so, and the quick check's result stands.
