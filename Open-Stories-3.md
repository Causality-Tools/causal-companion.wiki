Every backlog story that is Proposed or Active, grouped by epic in backlog order, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. This page holds E15 to E26; [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) holds E09 to E14 and [Open Stories 4](Open-Stories-4) holds E28.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the epics and what built stories still owe are on [Backlog](Backlog); open decisions a story cites, such as O9, are on [Decisions](Decisions#open-decisions).

## E15 Learning

### S234 · Learning from unchecked work: what the person kept, undid or re-edited
**MoSCoW-Should** · `assumption` · Needs: S182, S191, S195, S098, S103 · Proposed

As a person who mostly drafts and edits, I want the harness to learn from what I did with its changes, so that it improves at the work I bring and not only at answers with sources.

**Acceptance criteria**
- [ ] For each change an unchecked run made, the project's file records what became of it, read with no model: kept (a tracked change accepted), undone (a tracked change rejected, or Undo), or re-edited (the person changed the same text afterwards). A change not yet decided counts as nothing (a test for each). What counts as each is the `assumption`.
- [ ] The project's harness page lists its unchecked tasks by kind, with their changes kept, undone and re-edited, and the same rows give the same bytes (test).
- [ ] A run whose changes were kept counts as a use that keeps the project's lessons fresh, so a project used only for editing does not archive every lesson at 60 days (test, on the curator's clock).
- [ ] Only the outcome is recorded, never the words of the person's file; nothing recorded marks an unchecked result as checked; a Private project's outcomes stay in it (tests).
- [ ] Failures: an outcome that cannot be read, because the file was changed outside the app or has gone, is recorded as unknown, counts for nothing and is said on the harness page; a record that cannot be written is a caveat beside the result, never a failed task.

Open decision: [O9](Decisions#open-decisions), how a lesson relates to a Wiki know-how page. Until it is decided an unchecked run writes no lesson, and an improve pass does not choose between two drafts.

## E16 Modules and document types

### S117 · The three tiers in Rust
**MoSCoW-Should** · Needs: S116, S075 · Active

As a builder, I want data modules, first-party Rust modules and sandboxed third-party modules to load the same way, so that domain code never weakens the core's rules.

**Acceptance criteria**
- [ ] Tier D loads from data at run time; tier B is a Rust crate implementing `sdk` traits, compiled in, which calls no model and touches no storage (the scan); tier X runs as a sandboxed stdio MCP server.
- [x] Only the composition roots name a module (the scan).
- [x] A tier X module on a platform with no proven sandbox is installed but off, and says why.

### S121 · Build-one pages with templates and validators
**MoSCoW-Should** · Needs: S116, S077, S075 · Active

As an outside author, I want a worked example, a starter template and a validator for each kind of add-on, so that I can build one without reading the source.

**Acceptance criteria**
- [ ] Each attach point (module, angle, document type, MCP server, skill, model host) has its build-one page, a starter template in the repo, and a validator runnable through `harness`.
- [ ] Each page's worked example passes its validator in the gate.

### S235 · Angles and module tiers behind a switch, and no level on a module or a document type
**MoSCoW-Should** · `assumption` · Needs: S117, S119, S120 · Proposed; part of its no-level work is already in the code: `crates/sdk/src/validate.rs` refuses a manifest that carries a level

As a person, I want the parked parts out of my way, and no level on a pack or a document type, so that what I see is what the app does and my project's level is the only one.

**Acceptance criteria**
- [ ] With the switch off, as shipped: the window has no Perspectives picker, `@` completion or angle library; a typed `@handle` is plain words; no angle's framing or pick is in any prompt or schema (test).
- [ ] With it off, tier B code, module checks, report layouts and the better-fit offer are out of the build. A tier B or tier X module stays installed but off, and Settings › Add-ons says it is parked.
- [ ] With it on, the tests of S119 (angles) and of the tier B and X parts of S117 (the three tiers) pass in the gate: nothing is deleted.
- [ ] `sensitivityFloor` is gone from the manifest and `sensitivity` from a document type: the `sdk` types, the schemas, the library, the starters and the shipped examples.
- [ ] Failure: a manifest or type file that still carries a level is refused, naming the field and saying a level is set per project; a type already in the library keeps everything else.

Open: the switch's name is not decided (`assumption`: a cargo feature left off, as for coding and OCR). Until this story lands, an angle a person has made still frames their answers.

## E17 Data at rest

### S106 · The data key, wrapped by the hardware
**MoSCoW-Should** · Needs: S005 · Active

As a person, I want my data key held by my machine's secure hardware, so that a copied disk is useless.

**Acceptance criteria**
- [ ] On macOS the data key is wrapped by a Secure Enclave key in the keychain; on Linux by the Secret Service, sealed to a TPM where present.
- [x] Only `apps/desktop` touches the keychain or a hardware key (the gate's rule); the key reaches the core in memory only. The `harness` command (`apps/cli`), the other composition root, is named beside it in the rule.
- [x] Where the hardware is missing, Settings and Security say what protects the key instead.

## E18 Windows, then Linux

### S113 · Windows
**MoSCoW-Should** (`assumption`: raised by ADR 0139) · Needs: S063 · Proposed

As a person on Windows, I want the harness on my machine, once it can be fenced as well as elsewhere.

**Acceptance criteria**
- [ ] A Windows sandbox spike (restricted tokens and job objects) passes the S5 suite.
- [ ] A signed MSI ships; until the spike passes, the tools that need the sandbox stay off and say why.

### S110 · The Linux sandbox
**MoSCoW-Should** · Needs: S063 · Proposed

As a person on Linux, I want the same fences around commands and add-ons as on a Mac, so that nothing is looser on my platform.

**Acceptance criteria**
- [ ] Every sandbox policy holds on Linux using Landlock for files and TCP ports, with seccomp for other sockets; Bubblewrap is used where Landlock is too old.
- [ ] The S5 suite passes on an ARM64 Linux server and on an x86-64 desktop distribution.

### S111 · Linux desktop packages
**MoSCoW-Should** · Needs: S110, S007 · Active

As a person on a Linux desktop, I want the app there too, so that I am not tied to a Mac.

**Acceptance criteria**
- [ ] An AppImage and a `.deb` of the app, with `harness`, for x86-64 and ARM64.
- [x] Builds are locked and ship a bill of materials (on macOS; the Linux builds come with the packages).

### S112 · Signed updates with consent
**MoSCoW-Should** · Needs: S009 · Active

As a person, I want updates only when I allow them, and only genuine ones, so that nothing changes on my machine without me.

**Acceptance criteria**
- [ ] The updater reads `latest.json` on GitHub Releases only when the person allows or asks, through the gateway's proxy, logged.
- [x] An artifact with a bad signature, or an older version, is refused and the person told.
- [x] The webview holds no updater permission.

## E21 The document-first window

### S225 · The window takes the design system
**MoSCoW-Must** · Needs: S164, S167 · Proposed

As a person, I want one considered look in light and dark, so that I see at a glance what is done, needs review
or failed.

**Acceptance criteria**
- [ ] Every colour, size, radius, shadow and duration comes from a design-system token, copied into the app's
  stylesheet for light and dark: a gate check refuses a component with a value of its own, naming the file (test).
- [ ] Space Grotesk (headings), Inter (everything read or operated) and IBM Plex Mono (machine output) are bundled,
  nothing fetched (the CSP test); the Companion's name is in the heading font, with no mark.
- [ ] Text meets 4.5:1 against its ground in light and dark, checked over the tokens' pairs; a status colour always
  comes with a word, and no control relies on its border alone (test).
- [ ] Failures: each failure keeps its words, what went wrong and what to do, beside the failed-or-refused colour;
  a bundled font missing from the build stops the gate, naming it (tests).
- [ ] The design mock-ups on the wiki's pages are replaced by pictures of the app.

Open decision: [O12](Decisions#open-decisions), whether to keep or fix the design system's three
light-theme contrast misses.

### S227 · The plan card
**MoSCoW-Should** · `assumption` · Needs: S027, S012, S181 · Proposed

As a person, I want to see what a large task will read, change and cost before it starts, so that I can stop it.

**Acceptance criteria**
- [ ] A turn estimated over the project's threshold in time or tokens, or with material too large for the run's
  budget, shows a Plan card in the Companion pane before anything runs: "Go ahead?" with Go ahead, Change and
  Cancel. A tool or web search alone shows only its approval card (test).
- [ ] The card lists the kind of task, "Not source-checked" for an unchecked kind; what it will read, with size;
  each tool or web step, marked where it asks first; the files it will change or make; the estimate in time and
  tokens, never money (test).
- [ ] Go ahead folds the card to one line with its time and "Show", and approves no tool: each call that asks still
  shows its own card. Change runs nothing and puts the task back in the composer (`assumption`) (test).
- [ ] Failures: Cancel ends the turn "cancelled" with nothing run; a run well past its estimate shows the estimate
  beside what it has used on its step list; an unattended run shows no plan card (tests).

## E23 Task kinds

### S187 · "Check sources" on an unchecked draft
**MoSCoW-Should** · `assumption` · Needs: S182, S038 · Proposed

As a person, I want to ask afterwards whether a draft's facts are in my sources, so that I can check a document without having had it written under the checked rules.

**Acceptance criteria**
- [ ] "Check sources" is offered under an unchecked draft or a transformed file, and on the open document. Where it is asked and how it marks are the page's `assumption`.
- [ ] Each sentence that states a fact is looked for in the project's mapped sources, as the support check looks, and marked in the margin: stated, with the passage that states it; not stated; or not a statement of fact.
- [ ] It never takes words out of the person's file: the document's text is the same before and after a check.
- [ ] The turn keeps "Not source-checked" for the work itself, and the check's result is shown as its own.
- [ ] With nothing mapped it says there are no mapped sources to check against, and marks nothing.

## E24 The open document

### S192 · Any file in the Working Folder opens at the centre, one at a time
**MoSCoW-Must** · Needs: S160, S164 · Proposed

As a person, I want to click any file in my folder and have it open in the middle of the window, so that the work in front of me is the file I am working on.

**Acceptance criteria**
- [ ] One click on a file in the project pane opens it at the centre. The Working Document is whichever file is open. A project reopens the file it last had open; with none open, the centre shows the map and the Wiki.
- [ ] Opening another file while the Word editor holds unsaved changes asks Save, Don't save or Cancel.
- [ ] A new file is made from the project pane: a blank Word document, or a copy of a file under a new name. A file from outside the Working Folder is offered as a copy into it, and the original is left as it is.
- [ ] A file changed outside the app is noticed and drawn again; with unsaved edits in the editor the person chooses whose to keep, and the other is kept as a copy beside it.
- [ ] A file that cannot be opened or is damaged shows "Couldn't open" with what was wrong, and is left as it was. A kind the app cannot show gives its name, size and kind, with "Open in…".

### S193 · Previews: a workbook, a deck, a PDF, Markdown, a picture
**MoSCoW-Must** · Needs: S192, S143, S144, S145 · Proposed

As a person, I want to see a workbook, a deck or a PDF at the centre without leaving the app, so that I can follow what the Companion does to it.

**Acceptance criteria**
- [ ] A workbook opens as its sheets, each a table; a deck as its slides in order, with their notes; a PDF as its pages; Markdown and text as written; a picture as itself. None is edited in the app.
- [ ] "Open in…" opens the file in the person's own application, by their own click. The app sends nothing to Word, Excel or PowerPoint (ADR 0087).
- [ ] A preview is drawn from the file as it is on disk: after a change outside the app it is drawn again.
- [ ] A workbook locked with a password shows "Couldn't open: it is locked with a password"; a damaged file shows "Couldn't open" with what was wrong. The file is left as it was.

### S197 · A setting for plain insertion; the person's own edits stay plain
**MoSCoW-Should** · `assumption` · Needs: S195 · Proposed

As a person, I want to choose whether the Companion's changes arrive tracked or go straight in, and to type in my own document without my edits being tracked, so that review is there when I want it and out of the way when I do not.

**Acceptance criteria**
- [ ] A setting has the agent's changes go in plainly: the text itself, in the paragraph's style, with no tracked change. One Undo takes a change out. A gap is still marked.
- [ ] While only the agent's tracked changes are pending, the person's own typing is not tracked; another party's pending changes still track it as today.
- [ ] Changing the setting leaves the changes already pending as they are.
- [ ] Where the setting lives, for the app or for each project, and whether a plain change keeps its comment, are decided before this is built; the setting shows which it is.

Open decision: [O13](Decisions#open-decisions), whether the person's own edits are tracked while the agent's changes are pending.

### S198 · A file leaves the evidence when first changed in the app, and can be put back
**MoSCoW-Must** · Needs: S192, S168, S174 · Proposed

As a person, I want my work in progress never quoted back to me as a source, and to say when a file is a source again, so that a checked answer rests only on what I have finished with.

**Acceptance criteria**
- [ ] A file first changed in the app, by the person or the agent, becomes work in progress: it is marked so in the project pane, a checked answer never rests on it, and the verifier refuses a claim that cites it.
- [ ] Opening a file to look at it changes nothing: it stays a source and is still cited.
- [ ] What the map held from the file leaves the graph with it (S174, a document left out of the evidence leaves the graph too).
- [ ] "Use as a source again" in the project pane puts it back: it is read as it now stands and can be cited (`assumption`).
- [ ] Any kind of task still reads the open file as the thing being worked on.
- [ ] A claim that cites a file in progress is repaired once or becomes a caveat, as any unbacked claim does.

### S199 · A change to a previewed file shown as what changed, with Undo
**MoSCoW-Must** · Needs: S193, S191 · Proposed

As a person, I want to see exactly which cells, slides or pages the Companion changed, and to undo it, so that a change to a file I cannot edit in the app is never a surprise.

**Acceptance criteria**
- [ ] After a tool changes a workbook, deck or PDF, its step lists the cells, slides or pages changed, with before and after, and Undo.
- [ ] The preview is drawn again, with what changed marked until the person moves on (`assumption`).
- [ ] Undo puts the file back while it is still as the change left it. Once the file has been edited since, it is left as it is and the step says why.
- [ ] Where the file changed while the agent worked on it, the agent's version is kept beside it: "The original changed while I worked on it". Where the file is open in another application, the change is refused, saying so, with nothing written.

## E25 Spreadsheets

### S205 · Spike: the crate that writes workbooks
**MoSCoW-Must** · Needs: S144 · Proposed

As the product owner, I want the crate that writes workbooks chosen by measurement, with a fallback, so that the workbook tools are built on something that keeps a person's file whole.

**Acceptance criteria**
- [ ] Time-boxed (ADR 0028), among permissively licensed crates vetted as ADR 0060 asks. Each candidate makes a workbook with values, formulas, formats and several sheets, and changes an existing one.
- [ ] On a set of public sample workbooks, a change to one cell is compared with the original: what the change did not name (styles, formulas, named ranges, charts, other sheets) is counted as kept or lost, for each candidate.
- [ ] Each written file reads back through the app's own reader, and is opened once by the person in their own spreadsheet application with no repair asked. The app never drives Excel.
- [ ] The spike reports on two open points with a recommendation: whether the app computes formulas itself, and whether a workbook holding macros (`.xlsm`) may be changed.
- [ ] It ends in an ADR naming the crate. If none passes within the box the fallback is taken without reopening: a writer that makes a new workbook from values and formulas, and S208 (changing a workbook) waits.

Open decision: [O10](Decisions#open-decisions), whether the app computes a workbook's formulas itself.

### S206 · Read a workbook with its formulas; read CSV
**MoSCoW-Must** · Needs: S144 · Proposed

As a person, I want the Companion to see how a figure in my workbook is worked out, and to read a CSV file at all, so that it can explain and extend a sheet rather than only quote it.

**Acceptance criteria**
- [ ] `read_workbook` returns a sheet or a range with each cell's formula beside its saved value, each cell named by its reference. It never asks (class (a); the name and the class are the page's `assumption`).
- [ ] A `.csv` file is read as a source: one table, a cell cited by its reference, and it opens at the centre as a preview.
- [ ] A sheet too large for one reply comes back in part, saying which rows and columns were left out.
- [ ] A hidden sheet is read and says it is hidden.
- [ ] A workbook locked with a password gives "Couldn't open: it is locked with a password"; a damaged one gives "Couldn't open" with what was wrong; a call naming a sheet or a range the workbook does not have is answered in one line saying which.

### S207 · Create a workbook, from a template or from nothing
**MoSCoW-Must** · Needs: S205, S190 · Proposed

As a person, I want to ask for a workbook, such as a budget built from three quotes, and get a real Excel file in my folder, so that the figures arrive laid out and added up.

**Acceptance criteria**
- [ ] `create_workbook` makes a new `.xlsx` in the Working Folder from one typed call naming its sheets, cells, formulas and formats. The model writes no script.
- [ ] A budget built from three quotes in a test folder holds each quote's figures and a totals formula, reads back through the app's reader, and is offered to open at the centre.
- [ ] Where the person picks a document type that holds a workbook template, the new workbook starts from it (the template's format, `.xltx`, is the page's `assumption`).
- [ ] As a Transform, its result says "Not source-checked" and shows what it drew on.
- [ ] A name already taken in the folder is never overwritten: the call is refused, saying the file exists. A cell whose formula has no computed value is marked in the preview, saying its value was not computed.

Open decision: [O10](Decisions#open-decisions), whether the app computes a workbook's formulas itself.

### S208 · Change a workbook: cells, formulas, sheets, formats
**MoSCoW-Must** · Needs: S205, S206, S190, S191, S199 · Proposed

As a person, I want to ask for a totals row or a new column in the workbook I have open, so that I do not have to do it by hand in another application.

**Acceptance criteria**
- [ ] `update_workbook` changes cells, formulas, sheets and formats of an existing workbook by a typed call. Everything the call did not name is kept: a test compares the file before and after.
- [ ] "Add a totals row and a column of change year on year" on the open workbook writes the cells and formulas, and the preview is drawn again with the cells that changed and Undo (S199, a change to a previewed file).
- [ ] The first change to a workbook the person supplied makes its one backup (S191, one backup at the agent's first change); a change asked for on the open workbook runs with no further ask (S190, what a change asks).
- [ ] A change naming a sheet or a cell the workbook does not have is refused, saying which, with nothing written (`assumption`). A workbook holding macros is refused until that open point is settled, saying so.
- [ ] Where the original changed while the agent worked, the agent's version is kept beside it: "The original changed while I worked on it".

Open decision: [O10](Decisions#open-decisions), whether the app computes a workbook's formulas itself.

## E26 Skills in the box

### S221 · Respond to a tender: the questions as a checklist with weights, answered into the response
**MoSCoW-Must** · Needs: S220, S201, S226, S147 · Proposed

As a person answering a tender, I want its questions listed with what each is worth and each answered into the response document from my sources, so that I work through the bid in order and can see what is left.

**Acceptance criteria**
- [ ] Started in a project that holds a tender's folder and its response document, the skill lists the tender's questions as the checklist, each with its weight where the tender states one, and the progress ("7 of 12").
- [ ] Choosing an item answers it into its place in the response document as Fill a response: source-checked, each claim anchored, arriving as tracked changes by default (S201, a response filled into the open document).
- [ ] An item is done once its place holds an answer (chosen by the product owner on 12 November 2026; the core checks the document after each save). A question the project cannot answer is left empty with a comment saying what is missing, and its item says so.
- [ ] It runs end to end on the public sample bid folder, with nothing private.
- [ ] With no response document in the folder the skill asks the person to choose or make one; where no questions are found it says so and lists none.

### S269 · A skill starts in the project its folder already has
**MoSCoW-Must** · Needs: S224 · Proposed

As a person starting a skill on a folder I already work in, I want its project opened with the skill started, so that "Start something" is not refused because the project exists.

**Acceptance criteria**
- [ ] Choosing a folder that already has a project opens that project with the skill started, its tag and kind in the composer (seen: "There is already a project called write-demo").
- [ ] The project's chat is kept: the skill's turn is asked after the turns already there.
- [ ] Failure states: with a run in progress in that project, it opens and says the skill can start once the run ends.

### S273 · A started skill's screen says what it is doing
**MoSCoW-Could** · Needs: S253 · Proposed

As a person who has just started a skill, I want the screen's small words to fit it, so that nothing still speaks of asking a question or of a tender.

**Acceptance criteria**
- [ ] While a skill is started the empty chat says what the skill will do, not "Ask a question about <project>".
- [ ] A new Working Document's suggested name fits the skill; "Response" only for Respond to a tender.
- [ ] The map's progress line starts with a capital.
- [ ] Failure states: a skill with no words of its own for these keeps the project's.
