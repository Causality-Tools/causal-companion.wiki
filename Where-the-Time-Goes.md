Where a map's and a question's time goes, how the work on Causal Companion runs, and the rules that slow both, with what changes. Written on 20 December 2026, when the product owner stopped a map of a 71-document invented folder at half an hour as unusable and set the target: **a usable map in under 5 minutes, depth at question time** (ADR 0153). The arc that builds it is F1 "Fast prep" ([Backlog](Backlog#then-a-folder-useful-at-once-e29)), built (S470 to S481), measured (the same folder maps in 82 s), refined, and merged into `dev`.

## A map today

Every step waits for the whole of the step before it, and most of them send every document to a model before anyone has asked anything.

```mermaid
flowchart TD
    F[Read the files: text, headings, pages by OCR] --> P[Passages, indexed by words and by meaning]
    P --> C[Choosing: System One sets passages aside, suggests each document's type]
    C --> R[Reading: System One, and the chat model where it must, reads every document into the graph]
    R --> S[Summarising: the chat model writes each document's summary, then each folder's]
    S --> J[Joining: kinds of link, links by decision, the same events across documents]
    J --> W[Wiki: sources, chapters, digests, overviews, the pages, written by the chat model]
    W --> Q([First question can use all of it])
```

| Step | 71 invented documents, 20 December | Kind of work |
|---|---|---|
| Files and passages, indexed by meaning | 29 min; 37 s in the fast map (S472: every core, optimised parsers) | Code, and the in-app embedding model (four threads before S472, every core since) |
| Choosing, reading, summarising, joining, Wiki | Stopped after 10 min; arc N3's map of the same folder took about 25 min in all | System One and the chat model, on every document |

**The fast map, measured** (20 December, a fresh data folder, the same 71 documents): **82 s in all**. The files read
in 4.4 s, indexed by meaning in 33 s, the cards in 0.4 s, System One's labels in 38 s (71 requests, eight at once),
topics, graph and Wiki in under a second together. No chat call.

## A question today

```mermaid
flowchart TD
    Q[Question] --> K[System One: what kind, is a file wanted]
    K --> D{Fits one reading?}
    D -- yes --> DW[Direct: the chat model reads every document whole]
    D -- no --> CW[Chosen: System One scores each document's summary, the chosen given whole]
    CW -- none chosen --> U[Usual: one search, the graph's walks, System One judges what was found enough]
    U --> PK[The evidence packet]
    DW --> WR[The chat model writes, the first word streamed]
    CW --> WR
    PK --> WR
    WR --> CH[Checked against the sources]
```

A list question on the same folder, cold, in arc N3: the first word at 21 s, done at 41 s on the chosen path, of which about 15 s was System One scoring 69 summaries; 82 s and 130 s on the usual path. Arc N4 cut the scoring to search's first 24 documents; its measure was dropped for this arc.
On the fast map the same question was done at 40 s cold, but from one document: the one that says what was done
ranked 38th in search, so it was never scored, and with every card scored, cards cleared System One's line far less
often than summaries had. Three asks covered fewer of the reference's rows than arc N3's (4 of 8 against 6.3).
Built since, behind `question-cards` (on): first up to 96 cards scored, each led by the sentences that share the
question's words; now 40, taken in turn from search and the question's words (S482). With 96, on ten questions over the same folder, three asks each against it off, key lines made rose from 14.7 to 18.7 of
30, but a cold ask's first word came at 14.5 s against 4.7 s, and the list question's rows only part way back (5.0).
With 40 (arc F2), key lines made rose to 20.7, unsupported claims fell from 4.7 to 2.3 a set, the list question
covered 6.7 of 8 rows, and a cold first word came at 10.7 s on average (7 of 10 questions under 10 s): System One's
five rounds of scoring take about 5.4 s of it. Depth, handed its documents as the run begins, shares System One with
the question's own decisions; on a busy host it slowed the first word of two questions and the check of four asks
in sixty, one to 50 s.

## Fast prep

The map does only what is quick and says where to look; depth comes once a question says where, and what it finds is kept.

```mermaid
flowchart TD
    subgraph Map[The map, under 5 minutes]
        F2[Read the files] --> P2[Passages, by words and by meaning, on every core]
        P2 --> CD[A card for each document, by code: kind, dates, people, organisations, amounts, files named, headings, key phrases, key sentences]
        CD --> L[System One labels each card: topic; holds decisions, actions, dates, causes. Eight at once]
        CD --> T[Topics: documents grouped by meaning, named by their key phrases]
        L --> G[The graph from the cards: documents to people, dates and topics; similar documents; replies; date order]
        T --> G
        G --> LW[The living Wiki, extracted: home, topics, people, timeline, a card for each document. Every line quoted and linked]
    end
    subgraph Ask[A question]
        Q2[Question] --> K2[System One: what kind, is a file wanted]
        K2 --> FW[Where to look: search, plus the names and dates in the question through the graph]
        FW --> CH2[System One chooses from the cards]
        CH2 --> WR2[The chat model writes, from the chosen documents read whole]
        CH2 --> DR[Beside it: System One reads the chosen in depth, facts, causes, who and when; dropped once the answer is done]
        DR --> WB[Kept: what depth found joins the graph and the living Wiki]
    end
    Map --> Ask
    WB -. the next question starts from it .-> FW
    Idle[When nobody asks: the most linked documents read in depth, stopped by any question] -.-> G
```

What leaves the map is switched off behind one setting, never deleted: the readers of every document, the chat model's summaries, joining, chapters and the written Wiki. The same readers run at question time on the documents chosen, and when nothing is asked: `harness deepen` does it now, the window not yet (S481).

## How we work

```mermaid
flowchart TD
    A[The product owner sets the aim] --> P[An arc proposed on screen]
    P --> Y{Agreed?}
    Y -- no --> P
    Y -- yes --> WS[Its stories written in the Wiki]
    WS --> B[A story built: code, its own tests, one commit]
    B --> N{Stories left?}
    N -- yes --> B
    N -- no --> G[Format, then the gate: about 9 min]
    G --> RV[An independent review; its fixes committed]
    RV --> M[The measure: a fresh data folder, a full map, cold asks, the scoreboard]
    M --> RP[A report, the Wiki brought up to date, two privacy checks]
    RP --> PO[The product owner reads, decides, pushes]
    PO --> A
```

Where the waiting was, until now: the measure. Every cold timing needed a fresh data folder, so a full map of 25 to 30 minutes came before each measure, and a scoreboard of three asks per arm another half hour or more. The reports the product owner reads were in a local folder, out of sight; pages like this one are where the state shows from now on.

## The rules that slowed us

| Rule | Where it came from | What it cost | From now on |
|---|---|---|---|
| The whole folder read into the graph at map time | Never decided as such: the inversion moved each map-time model call to System One, but kept every call | Most of a map's 25 to 30 minutes | Dropped: depth at question time (ADR 0153) |
| Measure every change on three asks before it is a default | ADR 0088, 0096, 0144 | An hour or more per arc, each behind a full map | Build the whole arc, then measure once, then refine |
| A cold timing needs a fresh data folder | The response cache is never cleared | A full map before every cold measure | Unchanged, and cheap once a map is under 5 minutes |
| Every choice an ADR, a proposal and a page | ADR 0077, How we work | Slow decisions that the product owner could not see | Kept, with a page like this one per arc, its diagrams first |
| Tests only at an arc's end | ADR 0128 | Little | Kept |
| A bounded decision never goes to the chat model | ADR 0125 | Little: System One is the quick tier | Kept: the labels and the choosing are System One's |
