This page covers how Causal Companion is built: the backlog and its arcs, how a story is written and when it is done, the gate, commits, decisions, and how this wiki is kept. It opens with the standing instructions an AI coding assistant loads for this project.

## Standing instructions

The product owner decides everything. The assistant proposes, builds, tests and commits; the product owner reviews and pushes.

**The product.** A sovereign local harness for office work on documents, spreadsheets, presentations, PDFs, folders and the web, for one person on their own desktop. Not for coding. Source-checked answers are one strength, bound by kind of task (ADR 0101), never the centre. Say Wiki, never Codex. Say System One for the decision tier and the chat model for the generative one.

**Find, then read.** Find the page that owns a subject from [Home](Home), and the decision from [Decisions](Decisions); read long pages in slices. Read [How it works](How-It-Works) when the task touches how a run works. Before designing around a named technique or model, search the web: your training data stops before today's tools.

**System One first** (ADR 0125). A step goes to code if code can do it, else to System One, else to the chat model. Never give the chat model a bounded decision.

1. **Commit locally, one story per commit; never push.** Commit only the story's files, in each repository it touches, with a message of at most three lines naming the story and no trailers. Say which commits are ready for the product owner to push.
2. **Build first, test at the arc's end** (ADR 0128). As a story lands: compile, and run only the tests it adds or changes. At the arc's end, once: `cargo xtask gate`, then anything long-running (live runs, looks, benchmarks). Plan every job to fit 30 minutes; say how long a long one takes.
3. **One ordered backlog, in this wiki, worked in arcs** (ADR 0077). An agreed arc is built in one go: story after story, with no pause, report or check-in between them. **Ask inline**: put a question in the running text with a recommendation, and work on from it until the answer comes. Stop only when nothing left can go on without the product owner. **Propose on screen before writing any epic, story, arc or page structure**; tag what rests on an unvalidated guess `assumption`.
4. **Keep the wiki true, not exhaustive**: current state, not history; lean pages. Diagrams are hand-laid draw.io, kept in `images/` beside their PNG export; never mermaid.
5. **Build, then review and measure** (ADR 0088, ADR 0096, ADR 0109, ADR 0125). Look at the app as an arc lands. No story review, eval or baseline until the office harness works, and nothing of System One first is measured before its last arc. Then an answer-quality change is judged on three asks, as a spread. What a story owes goes on its State line.
6. **Private stays private.** Local open-weights models only; no model pulled and no serving setup changed without the product owner's clearance. A project's documents go only to hosts trusted for Private. Never print a key. Real documents, their answer keys and anything naming a client stay out of every repository and page; samples and fixtures are invented.
7. **One person's desktop** (ADR 0078): never design sign-in, roles or admins; put a choice beside the person's input.
8. **Never drive Word or PowerPoint**: a Word file is checked in our editor and by the core (ADR 0087).
9. **Keep the source rules**: only `egress` opens a socket, only `sandbox` starts a process, only `store` names SQLite, `core` does no I/O, the window holds no logic, and domain words live in modules and skills ([Architecture](Architecture#rules-between-crates)).
10. **Park, don't delete.** A declined feature is switched off behind a feature left off, not removed; removing code needs the product owner's yes.

## Who does what

- **The product owner** chooses the work, agrees each arc, decides what is raised, reviews the commits and pushes them.
- **An AI coding assistant, and the agents it runs,** write the code and the pages, test them and commit them locally.
- The work moves fast because of that split: an arc of several stories is built in hours, so testing and measuring are placed where they cost least.

## The backlog

- **One ordered backlog, in this wiki, never on a board** (ADR 0049): [Backlog](Backlog) lists the epics and the arcs in build order, and [Open stories](Open-Stories) the stories still to build. An epic keeps its number for good.
- **An arc is an ordered set of stories with one aim**, and ends with something a person can do in the window that they could not before (ADR 0077).
- **Work runs in one-day sprints**, carried on through the night, each completing as many agreed arcs as it can. What a sprint does not reach stays at the top of the backlog.
- **Every story has acceptance criteria anyone can check**, a MoSCoW tag (`MoSCoW-Must`, `-Should` or `-Could`), and `assumption` where it rests on a guess not yet validated.

### How a story is written

Each epic's stories are written in this shape:

```markdown
### S001 · A one-line title in plain words
**MoSCoW-Must** · `assumption` (only if it rests on an unvalidated guess) · Needs: S000 · State: Proposed

As <someone>, I want <something>, so that <why>.

**Acceptance criteria**
- [ ] A check anyone can run, with the result it must give.
- [ ] Each failure state named, with what the person sees.

**Specified by:** the page and section this story builds.
```

- **Ids are global and stable**: S001, S002 and on across every epic, never reused. A commit names the story it delivers.
- **A criterion is checkable**: a test, an eval, a measurement or a visible state, never "works well".
- **Every story names its failure states**, and what the person sees for each (ADR 0042).
- **The State line holds current state**: the state, its commits, what is left (`Left:`) and what it owes (`Owed at the end:`). Nothing from a private folder goes on it.

### States

| State | Meaning |
|---|---|
| Proposed | Written and agreed, not started |
| Active | Being built |
| Built | Code committed locally with its tests; not yet reviewed with its epic, or criteria still open |
| Verified | Reviewed with its epic, and every criterion passed on the gate |
| Parked | Built or specified, and kept behind a switch left off, with the ADR that parked it. Never deleted |
| Removed | Withdrawn, with a line saying why; the id is not reused |

## An arc, start to end

| Step | What happens |
|---|---|
| Propose | An epic, story, arc or page structure is put to the product owner on screen, with its acceptance criteria |
| Record | Once agreed, it is written into the backlog |
| Build | The arc's stories are built in order and in one go. Each compiles and runs only the tests it adds or changes, and is committed as it lands. No review per story |
| Ask | A question goes in the running text, with a recommendation; the work goes on from the recommendation. Decisions still open at the arc's end are gathered then |
| Gate | Once, at the arc's end, over everything built ([Testing and evaluation](Testing-and-Evaluation#the-gate)). A failure is fixed then, in a commit named for its story |
| Look | Then anything long-running: a look at the app, a live run, a benchmark where one is allowed |
| Report | The arcs done, what the gate and the looks found, what is now owed, and the decisions waiting for the product owner. A report that names private material stays off every page |
| Decide | A hard or non-obvious choice met on the way becomes an ADR |

## Build, then review, then measure

- **Build first** (ADR 0088). Measuring a change before the features around it exist is testing the wallpaper before the room is built. A story whose criterion is a measurement, a live run or a look is recorded as Built, and what it owes goes on its State line.
- **Look at the app as each arc lands** (ADR 0109). A look is not a measurement: nothing is scored.
- **Review per epic, not per story** (ADR 0096). When the office harness works, one sceptical review covers an epic's stories together. Its findings are fixed or become stories. A story is Verified only then.
- **Then measure.** The stored measurements run, an answer-quality change is judged on three asks as a spread, and the findings become the next backlog ([Testing and evaluation](Testing-and-Evaluation#three-asks-and-a-spread)).
- **System One first is built before it is measured** (ADR 0125), and its last arc makes the results better from where they stand, comparing nothing older (ADR 0130).

## Commits and pushes

- **One story per commit, committed locally**, in each repository the story touches, holding only that story's files. The message is at most three lines, names the story, and carries no trailers.
- **Nothing is pushed or made public without the product owner's yes.** The product owner reviews the commits not yet pushed and pushes them. The code's working branch is `dev`.
- **The product owner may push or commit while work goes on.** Check the remote branch and the tip before amending anything. A line already pushed is corrected by a new commit, never rewritten. Add files by name.
- **Scan every commit for anything private**: its files, fixtures and messages. The code is licensed under Apache-2.0 and is to be published, so every commit is written as if it were public already.

## Proposals and questions

- **Nothing is written before it is agreed.** An epic, a story, an arc or a page structure is shown on screen first, with what it rests on, and written once the product owner agrees.
- **Ask inline.** Mid-arc, a question goes in the running text with a recommendation, and the work goes on. Only decisions that block everything left wait for an answer.
- **Check an objection against the code** before arguing against the product owner's preference.
- **A brief shared for awareness is context, not a new job.** Stay with the work agreed.

## Governance

### Rules nothing may break

Eight rules hold on every page and every change. A page or change that breaks one is wrong, whatever else it gets right.

1. **Entirely local.** No server of the product's own; open-weights models only, on hardware the person controls; no hosted model API in any build (ADR 0043).
2. **The core never names a domain.** Domain words live in modules and skills; a scan on every gate holds it.
3. **A checked claim cites what it was shown, and every result says whether it was checked** (ADR 0101). An unchecked result says "Not source-checked". In the graph, a link without a reason is refused.
4. **Evidence grounds; the Wiki orients and instructs.** Only a span of a source can ground a checked claim.
5. **The pinned core never learns.** No loop or setting changes which kinds are checked, a checked kind's verifier, the tool set or the approval rules.
6. **As modular as possible.** A shared helper lives once; every attach point is a typed port with a contract, a build-one page and a validator (ADR 0041).
7. **Nothing fails silently.** Every failure shows what failed, what it means and what to do (ADR 0042).
8. **Safe to let act.** Approval classes, signed approvals that fail closed, a sandbox and the egress gateway; a change to a file is shown, backed up and can be undone.

[Privacy and security](Privacy-and-Security) and [Goals](Goals) say more.

### How decisions are made

- **The product owner decides.** Proposals are put on screen first and recorded once agreed.
- **Decisions are ADRs**, listed on [Decisions](Decisions): every choice that is hard to reverse or not obvious.
- **Every ADR is open to review when circumstances change.** A change lands as a new ADR that supersedes or amends the old one, and says which. An ADR holds at the strength it was decided: a preference for now is not a refusal for good.
- **The rules above win over any page.** Where a page and the code disagree about what is built, the code is right and the page is fixed.
- **Open details become stories, never guesses.** What rests on an unvalidated guess is tagged `assumption`.
- **A declined feature is parked, not deleted**: kept in the code behind a switch left off (ADR 0098, ADR 0102).

## Keeping this wiki true and lean

- **Current state only**: what is true now, never history. Say plainly what is built, what is proposed and what is parked. Cite the ADR for the why.
- **Plain British English**: short sentences, plain words, lists over long paragraphs. No marketing.
- **Words**: Wiki, never Codex (the `codex` crate keeps its name in code only). System One for the decision tier; the chat model for the generative one.
- **ADR numbers and story ids as plain text** (ADR 0125, S396), since code and commits cite them.
- **Lean**: a page stays under 20 KB and never passes 30 KB. A page near the limit is cut to current state, not split.
- **Format**: no front matter and no top heading; a page opens with one or two plain sentences, then `##` sections. Link pages as `[words](Page-Name)`. Refer to code by path in backticks. No mermaid.
- **Nothing private, ever**: no client, real folder, answer key or finding from real work; no host address, network name, port or key; no person's name; no home-folder path or account detail.
