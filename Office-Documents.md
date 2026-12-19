This page covers how the app works with a person's files: reading them, changing them only with the person's yes,
and each kind of office file (Word documents, presentations, spreadsheets, PDFs and charts). For each it says what
is built and what is proposed.

## In short

- **The files of a project's folders are read as sources**: Word, PDF, Excel, PowerPoint, email (`.eml`), web
  pages, meeting transcripts (`.vtt`) and plain text. How is on [Reading a folder](Reading-a-Folder).
- **The agent changes files only inside the project's Working Folder.** Reading never asks. A change the person
  asked for needs no further ask; any other change asks first; deleting always asks (ADR 0108, ADR 0124, ADR 0132).
- **Every change is kept, shown and can be undone**, and the person's file is backed up the first time the agent
  changes it.
- **Word is the one kind of file edited in the app**, in our own fork of eigenpal's open-source editor. **The app
  never drives Word or PowerPoint** (ADR 0087): "Open in Word" is the person's own click, and no check depends on
  Word.
- **Office files are made and changed by typed tools of the app's own**, written in Rust in the `office` crate
  (ADR 0104). The model fills in a typed call; it never writes a script that is run.

## The open document

As built, a project has at most one **Working Document**: a Word file in its Working Folder, open in the editor at
the centre of the window (ADR 0085).

- **It is chosen or created** in the new-project sheet or the project's settings: an existing file after a backup
  warning, a blank document, or a copy of a file under a new name. A file from outside the Working Folder is copied
  in; the original is never opened for writing.
- **It is saved into itself, like Word.** Save (⌘S) hands the editor's bytes to the core, which writes a temporary
  file and moves it into place, so a failed save leaves the file as it was. The toolbar says "Saved" or "Unsaved
  changes". A change made to the file outside the app is noticed.
- **Each turn is told what is open**: the file, its outline, the selection and the section the cursor is in. So
  "shorten this" or "add a section on risks" needs no file named. The composer says what the turn reads.
- **It is the draft, not evidence.** A turn reads it as the thing being worked on and it is left out of the
  evidence a checked answer may cite.
- **Other files open read only over the Companion pane**, from the project pane or from a citation: a Word file,
  a deck shown as its slides, or any document's text, at the passage used.

**Proposed** (ADR 0103): any file of the Working Folder opens at the centre, one at a time. Word opens in the
editor; workbooks, decks, PDFs, text and pictures open as previews; anything else shows its name, size and kind
with "Open in…". A file would leave the evidence once it is first changed in the app, with "Use as a source again"
to put it back (`assumption`).

## Files and folders

The file tools work on any text file in the Working Folder. A Word document, workbook, deck, PDF, picture or
archive is never written by them: text written into one would leave a file that no longer opens.

| Tool | What it does | State |
| --- | --- | --- |
| `read_file` | A text file 20 lines a page, or whole up to 60,000 characters, or a folder's entries. Never asks | Built |
| `write_file` | Creates, changes or deletes a text file, given its whole new text | Built |
| `change_file` | Changes a text file by finding one piece of its text and putting other text in its place | Built |
| `state_changes` | States the files a task will create or change, before it changes them, so the person can allow the list once | Built |
| `move_file`, `copy_file`, `make_folder`, `convert_file` (names are an `assumption`) | Rename and move, copy, a new folder, one format into another | Proposed |

The tools live in `crates/tools/src/files.rs`.

- **Only inside the Working Folder.** An absolute path, one with `..`, one starting at a home folder, or one a link
  leads out of the folder is refused before anything is read or written.
- **A file is read whole before it is changed**, since a write gives the file's whole new text.
- **Limits.** A file that is not text is never read or written by these tools, though deleting one can still be
  asked. A file over 8 MB is not read, overwritten or deleted. Each is said to be so.
- **A write cannot damage another file.** New text is written to a fresh file beside the old one and moved into
  place. No link is followed, and a file written over keeps its permissions.
- **A Wiki page is such a file**, in the Working Folder's `wiki` folder ([Project Wiki](Project-Wiki)). Rewriting
  one asks as any file of the person's does; once rewritten it is the person's page, which no map writes over.
- **Who is offered them.** A run started in the window, in a project with a Working Folder, whatever its kind; a
  Private project too, since they carry nothing off the computer. A task whose change goes into the open Word
  document through the editor is not offered them, unless it names another file. The `harness ask --files`
  command offers them with nobody present, so only a signed allowlist can let a write run.

### What a change asks

- **The person's request is the yes, for the open document.** A change they asked for on it runs without a further
  ask, and arrives in Word as a tracked change.
- **The person's own words are the yes, for a file they tie a change to** (ADR 0132). "Add a row to
  `notes/plan.md`" changes that file with no ask. Code binds it, never a model: a clause of the task names that one
  file and no other, a change word governs it, directly or through a place in it ("at the end of", "in"), and
  every sentence naming it is plain: no question, no negation, no condition or ask for leave ("if", "before",
  "ask", "should"). "Read A and edit B" asks about A; "don't change B", "ask me before you edit B" and "who
  edited B?" ask; a name two files share asks unless the task gives the path; a file named only inside a source
  asks. A name that spells a file's whole path names that file only: `plan.md` is the file at the top of the
  folder, though a subfolder holds another. Words that spell another file's longer name are that file's: with `notes.md` and `my notes.md` in the folder, "update my notes.md" is no yes for `notes.md`. A name that is a link to another file asks, as the change would land
  on that file. Short of its whole path a name does not name a file in a hidden folder or among the kept copies,
  and a folder nested too deep to search for a second file of the name (24 folders, `assumption`) asks. Words in double quotes are what is to be written, not the request: `add "do not park by the gate" at the
  end of B` changes B with no ask. System One may withhold the yes when it doubts the task asks for a change,
  never give it. Whatever code cannot bind asks.
- **A task that changes other files asks once.** It states its list first; the takeover lists each file and whether
  it is created or changed, and its yes covers exactly that list for that run.
- **One file off any list is asked on its own**, in a takeover titled "Create" or "Change" with the file's path and
  the lines taken out and put in.
- **A file the agent itself made** is changed without an ask, until the person edits it; it is still shown, kept
  and undoable.
- **Deleting always asks**, in the takeover, naming the file. No list or allowlist covers a deletion.
- **A no is final** for that file in that task. A new file refused is not asked for under another name.
- **A task that asked for no file is not asked about one.** System One reads the task first; a plain no, and the run
  is told to deliver its result and make no file.

The approval rules behind this are on [Privacy and security](Privacy-and-Security#approvals).

### What is kept and undone

- **One backup**, the first time the agent changes a file the person supplied: a copy to
  `Backups/<name> (backup <date> <time>)` beside it, checked byte for byte before the change. A file the agent
  made needs none. A `Backups` folder is never mapped. If the backup cannot be written, the change is not made.
- **Every change is kept** in the project's own file: the file's SHA-256 before and after, a line diff (up to 400
  lines), and the bytes it replaced with their permissions. It is an action in the run's work graph, so "why did
  you change this file?" is answered from the record.
- **It is shown** on the step that made it and under the answer: "Created", "Changed" or "Deleted", the path, the
  diff and Undo ([Window and screens](Window-and-Screens#what-a-run-shows-while-it-works)).
- **Undo puts the file back** as it was: a created file removed, an overwritten one restored, a deleted one back.
  It works only while the file is exactly as the change left it, and only once; otherwise it says why.

**Open**: whether a deletion should move the file to the system's Trash. Today a deleted file's bytes are kept in
the project's file and Undo brings it back.

## Word

### The editor

- **Our own fork of eigenpal's `docx-editor` open core**: its Apache-2.0 `core`, `react`, `fonts` and `i18n`
  packages from release 2.36.0, held in `third_party/eigenpal-base` with its history (ADR 0087, ADR 0118). It keeps
  upstream's name. It is built from source with Node and npm, never bun. Nothing under eigenpal's Pro licence is
  held, and the gate fails on any file that names it.
- **What we changed** is listed in `third_party/eigenpal-base/CAUSAL.md`. The main changes: a review module and
  margin rail for tracked changes, written from the open core's contracts; a lock that keeps another author's
  tracked text theirs; hidden bookmarks for citation anchors; an answer and its anchors going in as one undo
  step; pasted formatting read through a Trusted Types policy; TypeScript's own type declarations in place of an
  LGPL build plugin.
- **Pages, a full page wide.** Fonts come from the app's own files; nothing is fetched.
- **Two settings**, in Settings › General (ADR 0080): pictures in documents, on by default; HarfBuzz text shaping,
  off by default. The core sets the window's content security policy from them.
- **Claims in the margin.** Each claim the app anchored shows beside its text: standing, "edited by you; check the
  source" or no longer tracked, with its sources ([Cited answers](Cited-Answers)). A claim the person changes shows
  as edited at once.

### The Companion changing the open document

- **An Edit** asked with text selected replaces the selection as a tracked change under the Companion's name, with
  a comment saying why and "Not source-checked".
- **A Draft** goes in after the section the cursor is in, the same way. Where the documents do not hold what is
  needed, the place is marked with a comment saying what is missing. Nothing is invented to fill it.
- **The person's request is the yes**: no further ask. The change goes in through the editor, so it is saved and
  undone like the person's own edits.
- **Guards.** A selection whose words changed since the turn was asked is left alone, and said. An edit that comes
  back over three times the selection's length and 400 characters longer is not put in; the text stays in the chat
  (`assumption`: a first line).
- **By hand, under a cited answer**: "Insert at the cursor" and "Replace <section>" put the answer in plainly, in
  the style of the paragraph at the cursor, each claim in its anchor, with one Undo.
- **Formatting.** What is written is the document's own text: no markdown marks reach the page. Words go into the
  open document without their formatting, a list item as a line starting with a bullet, and a drafted heading in
  the body style.

### Reviewing tracked changes and comments

Tracked changes and comments are reviewed in the app's margin, whoever made them (ADR 0094).

- **Each has a card**, in document order: a change with Accept and Reject, a replacement as one change, a comment
  with its replies. Each decision is one undo step. What is not decided is kept on save.
- **The agent never accepts or rejects** a tracked change on the person's behalf, its own included.
- **Another author's tracked text stays theirs.** While a change by anyone but the person is pending, the editor
  tracks the person's edits under the name "You" and the window says so. An edit inside their change is written
  beside it, never into it; one that would still change their words is refused whole, saying why. On every save the
  core also refuses tracked text under another author's name that the file did not hold.
- **"You" is one name** for everyone who uses the app on this computer.
- **The other side's markup is evidence.** A counterparty's tracked changes and comments are read with their author
  and date, so "what did they change in clause 7?" is answered and cited.

### Writing Word files

Three writers in the `office` crate read and write `.docx` themselves, keeping every part of the file they do not
change.

| Writer | What it does | Reached from |
| --- | --- | --- |
| Create | A new document from a template (`.dotx`, an existing document, or a document type's), using its styles as they are. Written to the Working Folder's `outputs` folder, on the person's yes. A checked answer's claims carry their anchors; an unchecked result carries none | "Create a Word document" under a result in the window; `harness draft` |
| Update | Tracked changes under the agent's name, each with a comment: text replaced (`w:del`, `w:ins`), bold, italic or underline (`w:rPrChange`), a paragraph's style (`w:pPrChange`). Other people's changes and comments are left byte for byte. By default a new version, `<name> (agent).docx`, beside the original | `harness revise` only |
| Fill | Answers a response document in its slots: a form's questions, placeholders, empty content controls and cells, or a template's sections. Each slot is asked as its own question, with citations and the support check; a slot the project cannot answer is left empty with a comment. Written as a new version beside the original | `harness slots` and `harness fill` only |

Every document written and every tracked change is an action in the work graph. A template holding macros or
embedded programs is refused.

**Proposed**: the update and fill writers offered to runs in the window, so the Companion fills a response form in
the open document; a setting that puts the agent's changes in plainly instead of tracked; carrying formatting and
Word's own lists into the open document.

## Presentations

A deck is a PowerPoint file (`.pptx`). It is previewed, never edited, in the window. PowerPoint edits it, by the
person's own click.

- **Read as a source**, each slide citable.
- **Previewed when cited**: its slides in order, each with its title, text (a table as rows), pictures, speaker notes
  and sources, the slide holding the cited passage marked. A picture linked from outside the deck is never fetched.
- **Written in its own look.** The deck writer uses only the deck's or template's (`.potx`) own layouts, masters,
  theme, fonts and colours. Nothing is invented.
- **Updated** by adding a slide in the deck's own Title and Content layout or replacing a shape's text in place.
  Each change is listed in the slide's notes with what was there before, why, and its sources. A deck holding
  macros or embedded programs is refused. By default a new version, `<name> (agent).pptx`, is written beside it.
- **Reached from** the `harness` command only: updates by `harness revise`, new decks in the harness's own
  evaluation runs. Nothing in the window makes or changes a deck yet.

**Proposed**: the deck writers offered to runs in the window; slides deleted and reordered; pictures and tables;
a deck opening at the centre as its slides, with changes shown and Undo; thumbnails. No permissively licensed deck
editor was found, so the app will not edit decks itself.

## Spreadsheets

A workbook is an Excel file (`.xlsx`, `.xlsm`).

- **Read as a source, built.** Each sheet is a table headed by its column letters and row numbers, so a claim cites
  a cell by its reference, such as `Costs!C14`. A formula reads as its saved value. A hidden sheet is read and says
  so; a workbook locked with a password is not read, and says so.
- **CSV is not read yet.**
- **Proposed** (ADR 0104): typed tools to read a workbook with its formulas, create one and change one (cells,
  formulas, sheets, formats), named `read_workbook`, `create_workbook` and `update_workbook` (`assumption`). The
  writing crate is to be chosen by a time-boxed spike among permissively licensed crates, with a fallback that only
  makes new workbooks. A workbook would open at the centre as a preview, with changed cells shown and Undo, and a
  `.xltx` template could belong to a document type.
- **Open**: whether the app computes formulas itself, since a formula the agent writes has no saved value until
  something computes it and the app never drives Excel; whether a written workbook carries citation anchors; whether
  a workbook with macros may be changed.

## PDFs

- **Read as a source, built.** Each page is cut into passages; a citation names its page.
- **Scans are not read.** A PDF page with no text layer is listed under "Couldn't read" with "Try again"; the rest of
  the file is mapped. Reading scans (OCR) is parked behind a cargo feature left off (ADR 0097, ADR 0098), because the
  recogniser needed a wider sandbox than any other process that reads a person's files.
- **A Word file or deck becomes a PDF by the person's own export** in Word or PowerPoint. The app says so when
  asked.
- **Proposed**: tools to merge and split PDFs and to make a PDF from the app's own output (`merge_pdf`, `split_pdf`,
  `export_pdf`, names an `assumption`), each writing a new file and leaving its inputs as they were; Typst in the app
  to typeset answers, reports and Wiki exports, a checked kind's PDF carrying its citations as footnotes; a PDF
  opening at the centre as its pages. Typst is not yet a dependency.

## Charts

The chart renderer is built, in `crates/office/src/chart.rs`. Nothing yet shows a chart or puts one in a file.

- **A chart is a spec the agent writes**: bars, a line or a pie; a title, axis names and a unit; one or more series
  of labelled points. It is drawn as a standalone SVG, readable at the width asked for (600 px by default).
- **Every number carries its anchor**, marked `data-cc-anchor` in the SVG, so a chart's numbers are claims like any
  other. A number may be marked approximate or carry a stated range.
- **What is refused, with nothing drawn**: a number without an anchor, a number that is not finite, half a range,
  series that do not list the same points, and a pie of several series, of negative numbers, or all zero.

**Proposed**: a tool by which the agent draws a chart; a chart in a Word file, deck or PDF; charts without anchors
in an unchecked kind of task.

## Built and proposed

| | Built | Proposed |
| --- | --- | --- |
| The open document | One Word Working Document a project, saved into itself; cited files read only over the Companion pane | Any file at the centre, with previews (ADR 0103) |
| Files and folders | `read_file`, `write_file`, `change_file`, `state_changes`; the asks; backup, diff and Undo | Move, copy, new folder, convert; a tidy-up listed and asked once |
| Word | The editor and its review; the Companion's tracked Edit and Draft; Insert and Replace; create, update and fill | Update and fill offered in the window; plain-change setting |
| Decks | Read, previewed when cited; created and updated from the `harness` command | Offered in the window; delete, reorder, pictures, tables; at the centre |
| Workbooks | Read as a source, cells cited | Read with formulas, create, change, preview; CSV |
| PDFs | Read as a source, pages cited | Merge, split, export with Typst; at the centre; scans (parked) |
| Charts | The SVG renderer | A tool, and charts in files |

## Read next

- [Task kinds](Task-Kinds): which kinds are source-checked and what each delivers.
- [Cited answers](Cited-Answers): citation anchors, and an edited file coming back.
- [Privacy and security](Privacy-and-Security): approvals, the sandbox and what may leave the computer.
- [Extending](Extending#document-types): templates through document types.
