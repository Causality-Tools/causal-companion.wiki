Every place the chat model is called, by its purpose: the source symbol that makes the call, why it goes to the chat model today, what replaces it, the normal path once it is replaced, and the arc of [the inversion](The-Inversion) that moves it. The purposes are the code's own (`cc_models::ChatPurpose`): `harness --trace` names each call under its purpose ([Testing and evaluation](Testing-and-Evaluation#path-tests)), and `cargo xtask ledger` checks that this page has one row for each purpose and none other. The page holds symbols and reasons only: no timings, no counts of recorded runs and nothing from a real folder.

## How to read it

- **Replacement** says who takes the work: **code**; **System One**, for a bounded decision; or **System Two, justified**, where prose must be written or something new invented, which no smaller model does as well. A row that stays with the chat model says why.
- **Normal path** is how the call is made, or not made, once its arc is built: what an ordinary map or ask does by default.
- **Arc** is the arc of E28 that moves it ([Backlog](Backlog#next-the-inversion-e28)): I2 mapping and reading, I3 the agent's loop, I4 checks and caches. "Stays" marks a justified call; "Done" one already off the normal path.
- **Roles and fallbacks.** A purpose is made by a role's model: the extractor and the summariser in a map, the planner, the part reader and the drafter in an ask, the checker in the support check. A role's fallback model makes the same purposes, and a map's and an answer's report name both ([Cited answers](Cited-Answers)). Where System One gives no answer, a step falls back to code's rule or to the chat model's path named in its row (the plan, a look further, the reading of every part); a fallback adds no purpose of its own.

## Mapping

| Purpose | Symbol | Today's reason | Replacement | Normal path | Arc |
|---|---|---|---|---|---|
| `extract-part` | `cc_extract::extract_document_planned`, from `App::extract_reading_now`; its retry in halves, and the links pass of a two-pass reading | A passage left over: one the skim found likely to state a relationship, in which code and System One found fewer than two things; or System One first is off | System One classifies candidates from the parsers, the graph and Locate first; the chat model extracts only what no candidate holds | Candidates, classified; a chat reading only for the parts left over, the low-ranked put off | I2 |
| `summarise-document` | `cc_extract::summarise_document` | A document's summary is prose | System Two, justified: a summary is written | Written once per document and reused; a map that changed nothing writes none | I2 |
| `summarise-folders` | `cc_extract::summarise_folders` | A folder's summary is prose | System Two, justified | Written from its documents' summaries once they stand, and reused | I2 |
| `propose-categories` | `cc_extract::categories::grow` | A relationship no category names needs one proposed: one bounded request a map, before focus | System Two, justified: a new name is invented; System One judges what fits the categories there are | Once for a passage; the category then reused by System One's focus | I2 |
| `judge-same-events` | `App::join_events`, behind `CHAT_JUDGES_EVENTS`, switched off | Parked: System One was unsure whether two events are one | System One, built: a pair it is unsure of stays two and is listed for the person | No chat call | Done |
| `wiki-digest` | `chapters::write_digests` | A chapter's digest is prose | System Two, justified | Written when its chapter changes, apart from the index's update | I2 |
| `wiki-overview` | `App::extract_reading_now`, each page, and `App::wiki` | A page's overview is prose | System Two, justified | Written when its page's material changes, apart from the index's update | I2 |

## Asking

| Purpose | Symbol | Today's reason | Replacement | Normal path | Arc |
|---|---|---|---|---|---|
| `plan` | `Run::plan_step` | System One's pick could not act on the task, so the chat model plans. Its two bounded choices, which angle the task takes and whether a chat's follow-up stands on its own, are System One's (S413); the plan makes them only where System One is unsure | System One picks from the actions code offers, rebuilt after each observation, and makes both choices | No planner to start a run; a plan only where the pick cannot act | I3 |
| `investigate` | `Run::model_step`, before the delivery | Only where System One's judgement of what was found is not asked or fails (research, a response to fill, file changes, its lever off, or no System One to answer): the writer may look further with tools | System One judges whether the evidence is enough, and picks the next look-up from code's offer | Looks chosen by System One; the writer writes once | I3 |
| `read-part` | `Run::read_parts` | Work that must read a long document whole; a question's reading is cut to fit by code (S417) | Code and System One rank and fit what is read | The evidence fits the writing call; parts read apart only where a long document must be read whole | I3 |
| `brief` | `Run::brief_step`, only with the writer's material set to a brief | The writer's brief is written from what was found | Code: the evidence packet, the default | No brief call | Done |
| `compact-history` | `Run::compact_step` | The chat's latest turn alone passes the planner's room; older turns are carried by their handles (S417) | Code keeps the evidence by handle; a summary is written only of turns that must be carried as prose | Rare | I3 |
| `write` | `Run::model_step`, the delivery | The answer is prose | System Two, justified: the one call that must write | One writing call per answer, on evidence judged enough; where the folder fits one reading, the same call on the whole of it, with nothing judged first (S450, S455, ADR 0145); a plain fact the map answers, from its answering links alone, where code wrote it before (S457, ADR 0149) | Stays |
| `repair` | `Run::model_step`, after the verifier | The verifier left claims unsupported, and what stands cannot answer the question | Built (S442): an unsupported claim is kept as a caveat where code and System One say what stands answers | Rare | I4 |

## Checking

| Purpose | Symbol | Today's reason | Replacement | Normal path | Arc |
|---|---|---|---|---|---|
| `split-claims` | `Checkers::split`, the support check | A claim of more than one short sentence is split into its facts | Built (S441): a claim code wrote from the map, and a claim of one short sentence, is one fact as written | Only in the full check, asked for; by default code cuts a claim into its sentences (S456, ADR 0148) | I4 |
| `judge-fact` | `Checkers::check_fact`, the support check | System One was not sure of the fact, either way | Built (S435, S441): code checks numbers, dates and names; System One settles what it is sure of and names a contradiction | The chat model judges only an ambiguous or nuanced fact; in the quick check, behind a switch, such a fact reads "not confirmed" and only one System One did not answer on is judged (S451) | I4 |
| `correct-claim` | `Checkers::repair`, the support check | A claim failed its check, and what stands does not answer the question | System Two, justified: the claim is rewritten. Built (S442): kept marked where System One says what stands answers | Only in the full check, asked for; by default the claim is kept, marked (S456, ADR 0148) | I4 |

## Other features

| Purpose | Symbol | Today's reason | Replacement | Normal path | Arc |
|---|---|---|---|---|---|
| `skill-checklist` | `App::draw_checklist` | A skill's checklist is written at its first use | System Two, justified: written once and kept | Once per skill | Stays |
| `review-run` | `App::review` | Lesson writing is on; it is off by default | System One makes the choice of one lesson or none; System Two writes the lesson | Off by default | After I5 |
| `improve-propose` | `App::pass_stages`, the improve pass | An improve pass was asked for, and it proposes edits | System Two, justified: edits are written | Only on the person's request | Stays |
| `improve-select` | `App::pass_stages`, the improve pass | An improve pass was asked for; its blind choice is made in a chat call | System One: a choice among the candidates | Only on the person's request | After I5 |
| `measure` | `cc_models::probe::request` and `App::chat_check` | A host's chat model is measured as it is added, or checked by `harness host check` | Stays: a check of the host, not a decision | When a host is added or checked | Stays |
