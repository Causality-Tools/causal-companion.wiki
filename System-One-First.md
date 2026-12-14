Every step in Causal Companion goes to the lowest tier that can do it: code, then System One, then the chat
model (ADR 0125). This page states the rule, shows which tier does each step of a map and an ask today, and
says plainly where the rule holds, where it does not yet, and what is proposed.

## The rule

| Tier | Does | Never |
|---|---|---|
| **Code** | Permissions and approvals, the state of the work, parsing, search, walks of the graph, offsets, validation, rendering and every write. Where code suffices, no model is called | Guesses |
| **System One** | Every bounded decision: a yes or no, a probability, a label, a score on levels, a choice among listed items, the exact words that answer (Locate). It may say "unknown" | Invents a candidate, writes text, grants anything |
| **The chat model** | Open-ended work: reading a document into things and links, summaries, new categories, plans with no fixed set of answers, prose, and the hard cases handed up | Is asked what a lower tier can answer |

- **System One is a decision model**: Decider v1.3, 27B, on a model host
  ([Models and hosts](Models-and-Hosts#system-one-on-a-model-host)). The chat model is the one
  the person serves; the team serves Qwen 4.
- **It chooses among what code shows it.** Code finds the candidates (passages, pairs, options), offers the
  legal choices and checks the one chosen before anything acts. System One never writes to the graph or a file.
- **A decision acts on a provisional line fixed in code**, each tagged `assumption`. Below its line, or
  answered "unknown", a use takes its slower path: a closer read, the chat model, or the person.
- **Never the only check on something that matters.** A decision's confidence never authorises an action and
  never stands in for a source.
- **The direction is committed, not on trial.** Decider v1.3 and Qwen 4 are the models the team serves. The work
  now is to
  make the results better from where they stand; nothing older is compared (ADR 0130).
- **One coarse switch**: **System One first**, in Settings under Harness, or `harness system-one first off`.
  Off, no decision is asked of System One, every use takes its slower path, and nothing is lost from the
  sources or the map.

### The decision interface

One interface serves every use, in `crates/models/src/systemone.rs`.

- **A request** is a `state` (the text the decision is about) and up to 64 named questions: `noul` (yes or
  no), `choice` (options with descriptions), `score` (2 to 10 levels) and `locate` (the exact span).
- **Every reply is checked** before anything reads it: only the ids asked, only options offered, finite
  probabilities that sum to 1, spans inside the text and equal to it. A reply that fails is an error, never
  a "no".
- **An input too long is answered "too long"**, never cut; the use takes its slower path.
- **A decision model that stops answering** is not asked for a short while, so later requests fail at once
  instead of waiting out their time.

## In a map, step by step

A map reads a folder into the causal graph and the Wiki ([Reading a folder](Reading-a-Folder)). The steps run
in this order.

| Step | Tier | What happens |
|---|---|---|
| Parse and cut into passages | Code | Each new or changed file is parsed in a sandboxed worker and cut into passages of at most 1,600 characters, indexed by their words |
| Embed | In-app embedding model | Each new passage becomes a vector, for search by meaning |
| Skim | System One | One request a passage, a bundle of yes-or-no and level questions: how causal, how important, what it is about, whether it states a relationship no link type names, one question for each link type. The passage's skim card is kept |
| Document type | System One | Which of the project's document types a file is, only when the project holds types. A suggestion only |
| Close reading | The chat model | Each part (up to 12,000 characters) is read into things and links, each with a quote, in the skim's order, side by side across hosts. A part that answers empty, or runs past its reply cap, is asked again in halves |
| Same person or organisation, within a project | Code | Joined by safe rules on names; a name that fits several people is listed for the person |
| Summaries | The chat model | Each changed document, each sentence resting on a quoted passage; then each folder, bottom up |
| The folder's own categories | The chat model, then code | One request a map with passages that state a relationship no type names; code admits or refuses each category proposed |
| Focus: links by decision | System One, then code | For each pair of things near each other in a passage: is a relationship stated, and which link the pair's kinds allow. Code's link policy writes a link or keeps a proposal with its reason |
| Locate | System One | The exact words that state a link, where a host serves Locate; code checks the span against the source |
| Same events | Code, then System One | Code finds candidate pairs from an index of names and linked things; System One judges each. At 0.8 or more they are joined; an unsure pair stays two and is listed |
| Same person or organisation, across Shared projects | System One | 0.9 or more joined, 0.4 or less different, between listed for the person |
| The Wiki | Code, then the chat model | Code writes the pages, places links and events in chapters and builds the index; the chat model writes each changed chapter's digest and page overviews |

A map the app starts on its own reads what is new or changed and skips categories, focus, joining and the
step across projects. With System One first off, a map reads every part with the chat model and skips
categories, focus and joining.

## In an ask, step by step

An ask answers a question from the project's material ([Asking](Asking), [Cited answers](Cited-Answers)).

| Step | Tier | What happens |
|---|---|---|
| **Before the run** | | |
| Which documents to read whole | System One | One request for each summarised document: does it hold what the question asks for? The best three at 0.2 or more are read whole |
| Search, then rerank | Code, then System One | Words and meaning fused by rank; System One reorders the first 30 |
| The person's own Wiki pages | System One | Which of their pages bear on the task, kept at 0.5 |
| Does the task ask for a file? | Code, then System One | Only when a file is open and an editing kind applies |
| A skill's checklist | The chat model | Once, at a skill's first use |
| **The run** | | |
| Earlier turns | The chat model | Summarised once the history passes 60 % of the planner's context |
| The kind of task | Code, then System One | A kind given stands. Otherwise System One routes at 0.7; unsure, the planner picks ([Task kinds](Task-Kinds)) |
| The pick | System One | Chooses a way among those code offers (look up, write, plain fact, hand up) at 0.6, then takes or leaves each look-up offered |
| The plan | The chat model | Only where the pick cannot act (listed below the table) |
| Look-ups | Code | Run all at once over the passages, documents, map and Wiki |
| Triage | System One | Marks fetched text that addresses an AI, at 0.5; the text is kept whole and the answer says so |
| Web results, and the writer's lines | System One | Web results put in order; the writer's lines ranked only when they overflow its room |
| The quick answer | Code and System One | For a plain fact the map holds: System One says whether each quoted link answers and whether they can all be true; code writes the answer, with no model writing |
| The writer | The chat model | Writes the answer from a packet of the evidence found |
| The verifier | Code | Every claim must cite a passage the run was shown |
| Look further, or stop? | System One | Stops at 0.7; code's rules overrule it |
| The repair round | The chat model | Only when the verifier drops a claim |
| **After the run, for a checked kind** | | |
| Split each claim into facts | The chat model | Short sentences, one fact each |
| Figures | Code | Each figure in a fact must be in its passages |
| Pre-check each fact | System One | Under 0.2, the fact is not stated |
| Judge each fact | The chat model | Every fact System One did not rule out: stated or not |
| Do the sources say otherwise? | System One | At 0.7, a fact not stated is marked as contradicted; this changes only its words |
| Look elsewhere in the cited documents | Code | Up to two more passages per fact not stated, each through the same chain |
| Correct once, then mark | The chat model | A failing claim is rewritten or withdrawn, checked again, and marked if it still fails |
| Preferences heard | System One | In a chat turn, which of the person's sentences state how they like work done |

The chat model plans in place of the pick when the kind is unsettled; for research, filling a response and
work that changes files; when a project offers a choice of perspective; for any follow-up in a chat; and when
a skill is in use (`planner_must_plan` in `crates/core/src/run.rs`).

## Where the rule holds

- **Every System One use is bounded**, over candidates code offered. No generative work is given to it.
- **No stand-alone bounded decision goes to the chat model in a default map.** The chat model's judging of
  same events is parked (`CHAT_JUDGES_EVENTS` in `crates/app/src/work.rs`), and the two-pass links pass is off
  unless a project is set to two passes.
- **The chat model's work in a map is generative**: the close reading, summaries, category proposals, digests
  and overviews. Code checks each where it can: quotes found, handles kept only if shown, categories admitted.
- **A decision model that does not answer hands nothing to the chat model in a map.** The skim puts off what it
  did not skim, focus ends its pass, joining is skipped, and the map says so. In an ask, a use takes its
  slower path, no more than the one call it replaces, and the step says why.
- **Before the writer, a first question is code and System One.** Reading whole, reranking, the person's
  pages, the kind, the pick and triage are all decisions. A plain fact the map holds is written with no model
  writing.
- **The kind of task goes to the planner when System One is unsure.** That is the slower path ADR 0125
  allows, not a breach.

## Where it does not hold yet

These are open, and said here so they are not lost. Each is a decision or a story to come, not a hidden fault.

### The fact check of an answer

- **The chat model judges each fact.** After the split, each fact costs one System One request and, unless
  System One scored it under 0.2, one chat call (`check_fact` in `crates/app/src/support.rs`).
- **System One only ever rules a fact out**; it never rules one in. Every fact it does not score under 0.2
  goes to the chat model.
- **Why it stands.** The 0.2 line rests on hand-labelled facts scored by `pplx-decider-flash`, the smaller
  fallback: above the line, distortions whose words are in the passage scored as high as stated facts.
  Decider v1.3 has not been measured on that question. The rule "never the only check on something that
  matters" is why the chat model judges today.
- **A claim code wrote from the map is still split by the chat model**, though it is one fact by construction.

### The map's skim

- **By default the skim only orders the reading** (`ReaderMode::Order` in `crates/app/src/reader.rs`). Every
  part still goes to the chat model, so the skim saves no chat call. It changes which document starts first.
- **It runs before the reading**, one System One request a passage, so the close reading waits for it.
- **Putting low parts off exists** (`harness map --reader defer`), with its floors and sample, but is off by
  default. ADR 0126 holds the skim to ordering until its recall is measured.
- Most of the skim's questions (one for each link type, importance, subject) feed only the reading's order
  and the focus step's choice of passages.

### Bounded choices still inside chat calls

- **Link and thing types in the close reading.** Each extraction reply labels its things and links from closed
  sets. The focus step leaves a reading's links out of what it offers (`crates/extract/src/focus.rs`), so
  System One never confirms a type a reading wrote. A link another document's reading wrote is put to it
  only for how this passage puts it, never for its type.
- **The perspective pick.** Choosing among listed angles is a choice among listed items, yet it hands the
  whole plan to the chat model. It applies only where a project's modules offer more than the default angle:
  the module that ships has none; the example modules do. Angles are parked by ADR 0107, but still on in code.
- **Follow-up turns.** Every question asked in the window is a chat turn, and every turn after a chat's first,
  like every scheduled task, is planned by the chat model. Whether a follow-up stands on its own is a yes or no.
- **Unsure identities within a project.** A surname or initials that fit several people are listed for the
  person by code. Whether two mentions are the same is System One's by the rule, and it is not asked.
- **Smaller ones**: the improve pass's blind choice between two answers, and the lesson review's "one lesson
  or none", bundled into chat calls. Both run only on request, and lessons are off by default.

## Improvements proposed

All are Proposed. None is a story yet. The first and third need the product owner's decision. New lines are
provisional and tagged `assumption`.

1. **Let System One clear a fact as stated** above a high line (`assumption`), once code has checked the
   fact's figures, dates and names in the passages. The chat model would judge only the band between the two
   lines. First measure Decider v1.3 on labelled facts; that it separates distortions from stated facts is an
   `assumption`. A lower-risk step: one checker call per claim for all its facts, or one System One request a
   claim with a question per fact.
2. **Do not split a claim code wrote from the map.** Pass it through as its own single fact.
3. **Make the skim earn its time.** Put low parts off by default (decision), or run the skim beside the
   reading instead of before it. Either way, ask one question ("does it state a relationship between two
   things it names?") in place of one per link type.
4. **System One picks the perspective, and says whether a follow-up stands on its own.** The chat model plans
   only when it is unsure.
5. **System One for unsure identities within a project**, as for events, with what stays under the line
   listed for the person.
6. **Offer a reading's links to the focus step**, so System One confirms the type a reading wrote.
7. **Run System One's one-at-a-time loops two at a time**: focus passages, event pairs, pairs across projects,
   document types, and choosing what to read whole, which also gets a cap. Speed only.
8. **Accept an empty reading** of a part whose passages the skim all scored low, instead of asking again in
   halves.

Smaller fixes found on the way:

- Stop does not reach the support check, and its calls sit outside the run's budget.
- The contradiction answer for a passage tried in the second search is thrown away.
- The question is embedded several times in one ask.
- Stop does not reach a Locate request waiting in the host's queue.
