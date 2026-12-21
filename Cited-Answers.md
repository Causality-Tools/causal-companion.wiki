What a claim of a checked kind (an answer, a piece of research or a filled response, [Task Kinds](Task-Kinds)) must cite, how code and the models check it, and what the person sees when a check passes or fails. How a run gathers what it cites is on [Asking](Asking).

## In short

- **Every claim cites what the run was shown.** A deterministic verifier, in code, checks each citation against the run's ledger. No setting, lesson or skill can switch it off for a checked kind (ADR 0101).
- **Then each claim is checked fact by fact** against the passages it cites (ADR 0072). Code checks the figures, dates and names. System One settles the facts it is sure of, stated or not. The chat model judges the rest, and splits only a claim of more than one sentence.
- **By default nothing is corrected** (ADR 0148): code cuts a longer claim into its sentences, and a claim not stated is kept, marked. The full check, in which the chat model also splits a claim into its facts and corrects it once, is asked for.
- **A claim whose check could not be finished is open** (ADR 0148): shown as "not confirmed", with why; never as stated and never as a failed check.
- **A fact not stated is looked for** in the other passages of the documents its claim cites (ADR 0076). Still not found, its claim is marked; in the full check it is first corrected once and checked again.
- **A failed check is shown as failed, never as clean** (ADR 0042). A claim that fails is marked "not backed"; one that cites nothing the run was shown becomes a caveat.
- **An unchecked kind's result says "Not source-checked"** and runs none of this.
- **A claim written into a Word file or a deck keeps an anchor to its sources**, which survives the person's own editing.

## What a claim must cite

**The ledger** holds the handle of every thing, link and quote the run was shown: from its material, each tool output, and each reading's parts. It is kept in the core's state beside the prompt, never in it, so summarising a chat, branching or a new turn never drops it.

**Handles, not keys.** A link's key is made from the ids of its two ends, so a model that saw two ids could compose a key that exists without ever reading the link. Only a handle in the ledger counts.

| May be cited | Never cited |
|---|---|
| A passage of a mapped document, by the handle it was shown under | A Wiki page as the Wiki tool shows it, whoever wrote it. The app's own pages (the index, the overview, the timeline, a document's page, a research page) are never mapped as documents either (ADR 0105) |
| A passage of a page the person wrote in the Wiki's folder, mapped as a document like any file and cited by its passage's handle (ADR 0123) | A summary sentence: it is shown with its passage, and the claim cites the passage |
| A thing or link of the map, with its quotes | A web search result: only a page read and kept as a document can be cited |
| A web page read with `read_page`, kept as a document of the project | The person's Working Document, their work in progress, which is read as their draft (ADR 0085) |
| | What a command wrote, except as proof in a parked Change |

**What the run reads first.** A checked run reads what the task rests on in full: one reading when it fits the writer's measured context, otherwise in parts side by side. A gap is followed up with the read tools, and an absence is stated only after looking (ADR 0089).

**The answer keeps to the question.** The pinned prompt tells the writer to answer the question asked and no other. A claim answers a part of it. Where a question could mean two things, the writer answers the one the files make most of and says how it read it in a caveat.

## The verifier

Code, in `crates/core/src/delivery.rs`, deterministic, with no model.

- **A claim stands only if it cites at least one handle, and every handle it cites is in the ledger.** A handle never shown, a raw key, a page path, a Wiki page's handle or anything that is not a handle fails it, each with its own reason.
- **The verifier's result never changes** after it. A model-judged check runs beside it and is reported beside it, never folded into it (ADR 0054).
- **A dropped claim is kept as a caveat, and a repair is rare** (S442). When the verifier drops a claim and those that stand still answer the question, the answer goes out as it is, the dropped claim a caveat in plain words, with no other call. Code says they cannot where no claim stands, or a part of the question is left with none; otherwise System One is asked, "Do these statements answer the question?", at the line of the gate before writing (`assumption`). Anything short of its sure yes, a failure and no answer among it, asks for the repair, and the step says why.
- **One repair round.** The run looks once more, told each dropped claim and what it cited, and the chat model delivers again. A claim still unsupported becomes a caveat. There is no third round.
- **On the step list** its row reads "Sources cited", counting the claims that cite a passage the run was shown. It never says "checked" or "backed".

## The support check

After the verifier, and before "Done", each claim of a checked kind is checked fact by fact against the passages it cites (ADR 0072, S038). The step says "Now checking each claim against the passage it cites, fact by fact." Code is in `crates/app/src/support.rs`.

**The quick check is the default** (S451, S456, ADR 0148). With System One there, code cuts a longer claim into its sentences, each judged with its claim shown (in place of step 1); code and System One check each (steps 2 and 3); the chat model judges only a fact System One was not sure of or did not answer on (step 4); and a claim not stated is kept, marked, with nothing corrected (in place of step 7). The check then says "Checked against their sources by code and System One, and by the chat model where they were not sure". A claim with a fact nobody could judge, because there is no chat model, its call failed or the check was ended, is **open**: it reads "Not checked against its sources" or "Not confirmed", with why. An open claim is no failed check: the headline counts it apart and shows no cross for it, learning reverts nothing on it, and the scoreboard counts it as a measure of its own; it is still left out of a document written from the answer's supported claims. **The full check**, all the steps below, is asked for: `harness ask --check full`, or the `full-check` lever of an eval. With no System One the chat model checks as below.

1. **Split into facts, only where needed** (S441). A claim code wrote from the map, and a claim of one short sentence (at most 160 characters, `assumption`), is one fact as written: nothing is asked. For any other claim the chat model, in its checker role with thinking off, writes its facts, a call a claim and side by side, as short sentences: a figure, a name, a date, who did or said what. For a line that advises, it writes the facts the advice rests on, never the advice. A claim whose split fails, or with no chat model to split it, is checked whole.
2. **Figures, dates and names, in code.** Every figure in a fact (with its currency, unit, k, m or bn) must be in the cited passages, in any form. A percentage spelt out is read as the sign, and the short end of a span of years, such as 2025/26, as part of a year. A figure missing means the fact is not stated. A claim's figure may round its passages' own: one written with decimals holds what rounds to its last decimal; one under a thousand with no k, m or bn holds what rounds to the whole number, so "9%" holds 8.6% and "100%" is not 96%; one written with a single significant digit, such as "£5m" or "£10,000", holds what is within 5% of it (`assumption`); any other holds what rounds to its last digit before its trailing noughts, never coarser than its second significant digit, so "£975k" holds £974,612 and "£12m" £12.3m. A date is ruled out only when it is sure: no date of the passages can be the same day, and either they never name its month, in words or as a number in a date, or they give this date with its day or its year changed and that day or year nowhere ("is not in its sources"). So a day inside a span such as "16-18 March", a month written "16/05/26" and a year written "2025/26" are left to System One. A name is ruled out when the passages write it with one letter or accent changed and never as the fact does ("its sources write it as"); a name whose accents are stored apart from their letters, as a PDF's text often is, is the same name. Both compare character by character, so an accent or an emoji never shifts what is read.
3. **System One settles what it is sure of** (S435, ADR 0142). It is shown the claim the fact is from, then the passages, then the fact, and asked, "Do the passages state this claim, including every figure and name in it?" The claim goes with it because a fact split out of it may no longer say what it is about. Under 0.2 the fact is not stated; at 0.95 or more it is stated; neither asks any other model. Both lines are an `assumption`: in a first probe of 77 facts with the claim shown, no wrong fact scored over 0.88 and no right one under 0.94.
4. **The chat model judges the rest**, between those lines, in its checker role with thinking off: stated or not, with a short reason. Paraphrase and word forms do not matter; a wrong figure, name, date or relation, or anything added, means not stated. Facts are checked side by side, at least eight at once. A check may write at most 400 tokens (`assumption`); one that runs past it or fails leaves its fact not checked, and its claim is open, said as not checked, never stated. With no chat model, a fact System One is unsure of reads "no model to check this fact". If not one fact could be checked, the check is skipped and the answer says so.
5. **Contradictions.** For a fact not stated, System One is asked whether the passages give another figure, name, date or outcome for the same thing. At 0.7 or more (`assumption`) the mark says "its sources say otherwise". This changes only the words of the mark, never whether it is marked. If System One cannot say, that is said too.
   Where System One is asked and does not answer, the fact goes to the chat model as one it was unsure of, and the check's note says how many of its questions went unanswered and why (S445); with no chat model either, the fact reads "not checked", never "not stated".
6. **Looked for elsewhere.** A fact not stated is tried against up to two more passages of the documents its claim cites, chosen by code, best first. A passage that states it is added to the claim's citations, marked "found by the support check" (ADR 0076). The run was not shown it, and the person is told the answer was not written from it. What else the search finds is kept too (S444): where no passage states the fact and one denies it, the mark says "a passage the check found says otherwise" and that passage is cited beside the claim; where the check of a passage found could not be made, the fact reads not checked, never not stated, and no correction is asked for on it. Then the passages of other documents the run was shown are tried, up to two, chosen the same way (S483): one that states the fact is cited beside the claim by the handle the run was shown it as, so an action agreed in minutes and done as a log says is cited to both. Another document's passage counts only where it states the fact; nothing the run was not shown is cited from another document.
7. **Kept marked, or corrected once** (S442). Where System One says the claims that stand answer the question, at 0.7 or more (`assumption`), a claim with a fact still not stated is kept as written, marked, and nothing is asked of the chat model. Where they do not, none stands, or System One does not say, the check says why and the claim goes to the chat model once, thinking on, with its passages and the facts not stated. It rewrites the claim to say only what the passages state, or withdraws it. Each correction is held to a limit fitted to its claim. Corrected claims are split and checked again.
8. **Then marked.** A claim that still fails is kept, marked "not backed", with why. A withdrawn claim becomes a caveat. A correction that fails or runs past its limit leaves its claim marked, and the check says how many were not corrected. The answer is still delivered.

**A plain fact answered from the map** is checked the same way, each claim as one fact, by code and System One, with no chat model unless System One is unsure. Where code wrote it, with no chat model, and the check corrects one of its claims, the answer no longer says that no model wrote it.

## What the person sees

**The line under a checked answer** counts the claims as the support check left them:

| Case | The line |
|---|---|
| Every claim stated by its sources | A tick, "Sources checked: 9 of 9 claims stated by their sources" |
| Some marked | A cross, "Sources checked: 7 of 9 claims stated by their sources, 2 marked" |
| The support check did not run | No tick, "Sources cited: 9 claims cite a passage the run was shown; not checked fact by fact" |

Claims the verifier dropped are added to the line ("2 more cited nothing the run was shown and were left out as caveats").

**In the answer**: each claim with numbered sources, each opening the document at the passage cited. A claim the check marked carries "not backed"; one left open carries "not confirmed", with why. Where claims became caveats, a warning says they are not backed by what the run read, with **Ask again with that read in full**.

**How this answer was made**, a panel under every result:

- **Checks**, each passed or failed, in words.
- **Sources**: per claim, each with its document and where in it, named as a person cites it: a workbook's cell, a deck's slide, a PDF's page.
- **What it read**: each document read in full, read in parts, searched only, or not read. A document that has since left the project is said as such.
- **Who answered**: the models and hosts by role, and the harness's hash.
- **Settings it ran with**: System One first, the reader's mode, the pick, whether enough was found, the further look, routing and triage,
  each role's model and its fallback, System One's and whether Locate is served. Each setting says whose it is:
  the default, yours, an eval's, or unknown when it could not be read, never shown as a default. `harness ask`
  prints the same lines under the answer, and `harness map` after the map; an answer kept before they were recorded
  says so.
- **How far the folder is read**: the statement of [where the reading stands](Reading-a-Folder#the-skim) as
  the run ended, so what the answer could not have drawn on is plain: passages put off, failed or still waiting.
  `harness ask` prints the same lines.
- **Steps**: the turn's work graph, folded.

**An unchecked kind's result** has the same panel, with no check of its sources listed. It says once: "Not source-checked: it is delivered as written, with no check against the project's sources." The run's last line is "Done. Not source-checked."; a chat that only talks ends "Done." See [Task Kinds](Task-Kinds#unchecked-kinds).

## Citation anchors

A claim of a checked kind written into a file carries an anchor to its sources ([Office Documents](Office-Documents)).

| File | Anchor | Where the map of anchors lives |
|---|---|---|
| Word | A hidden bookmark, `_cc_<n>`, around each claim | A custom XML part, `customXml/causal-companion-citations.xml` |
| PowerPoint | A tag on each shape holding a claim | The same part, at the package level |

- The map lists each anchor's evidence spans (document, start, end, a hash of the snippet), the run and the harness's hash. It holds no document text beyond the hashes.
- **The verifier checks every anchor** before the file is delivered.
- **The claims show in the margin** of the Word editor, each with its sources.
- **When the person edits the file**, in the app or outside it: a claim whose text is unchanged still stands; one whose text changed is marked "edited by you; check the source"; one whose anchor was deleted is no longer tracked.
- **A file written by an unchecked kind carries no anchors.**

## References

A scholarly reference in a checked answer (a DOI, or authors and a year with a title or "et al."; `assumption`) is looked up against Crossref, then OpenAlex.

- **Verified** only when one work agrees with the DOI, title, authors and year given.
- **A lookup sends only** the DOI, or the title with the first author and the year. It is a network call with no model.
- **It goes as a web search does**: never for a Private project; for a Shared one only under "Web search on", and on the person's yes, asked once per answer.
- **One that cannot be verified** shows "Reference not verified" beside its claim, with why, never as clean.
- **As built**, nothing in the app turns web search on, so every reference reads as not verified, because web search is off ([Task Kinds](Task-Kinds#research-and-the-web)).

## Limits as built

- **Stop reaches the support check** (S443). It ends between facts and gives up the call it is waiting on. The check says how many claims it checked, and each of the rest reads "Not checked against its sources: the check was stopped", never stated.
- **Its calls to the chat model count in the run's budget** (S443). Past a ceiling the check ends the same way, naming the ceiling. Time is the clock's since the run began, never the times of calls made side by side added up. System One's decisions are not counted, as in the run. The spend the run reports is still the run's own.
- **System One's lines are an `assumption`** until the final phase of System One first calibrates them ([System One First](System-One-First)).
- **Not built**: "Check sources" over a draft or a transformed file ([Task Kinds](Task-Kinds#unchecked-kinds)). Reading anchors back holds in tests on files saved again; it has not been checked after a real edit in Word or PowerPoint.

Every change to reading or checking is judged on answer keys against the noise floor ([Testing and Evaluation](Testing-and-Evaluation)).
