Every backlog story that is Proposed or Active, grouped by epic in backlog order, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. This page holds E09 to E14; [Open Stories](Open-Stories) holds E01 to E08 [Open Stories 3](Open-Stories-3) holds E15 to E26 and [Open Stories 4](Open-Stories-4) holds E28.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the epics and what built stories still owe are on [Backlog](Backlog); open decisions a story cites, such as O9, are on [Decisions](Decisions#open-decisions).

## E09 The Wiki

### S056 · Practice: sweep, promote, run as learned checks
**MoSCoW-Should** · Needs: S055 · Proposed

As a person, I want patterns that recur across my projects proposed to me and, once agreed, checked in every new project, so that my practice sharpens with each job.

**Acceptance criteria**
- [ ] The sweep finds a finding shape recurring in at least two projects and writes a draft candidate with counts and no project id.
- [ ] Promotion takes a reason; a promoted motif runs beside the module's checks, and its findings link to the page that taught it, saying so.
- [ ] Test: two projects sharing a shape give a candidate; once promoted, it raises on a third project with the shape and not on a fourth without.

### S057 · Annotations as typed acts
**MoSCoW-Should** · Needs: S049 · Active

As a person, I want to confirm, dispute or explain a finding without editing the page, so that my judgement is kept through any rewrite.

**Acceptance criteria**
- [x] `confirm`, `dispute`, `explain`, `exclude` and `note` are stored beside a page or finding, with author, time and text, and shown when the page is read.
- [ ] A disputed finding is suppressed with its stated reason, never silently.
- [x] Rewriting the page keeps every annotation (test).

### S215 · Know-how pages: house style, how a kind of work is done, standing instructions
**MoSCoW-Must** · `assumption` · Needs: S049, S051 · Proposed

As a person, I want the Wiki to hold how my work is done in plain pages, so that the Companion works my organisation's way without being told each time.

**Acceptance criteria**
- [ ] A know-how page is plain Markdown with a title, a description and its writer (the person or the agent). House style, how a kind of work is done, boilerplate and terms live in the person's file; standing instructions in the project's (test: one of each stored and read back).
- [ ] Where a page lives sets where it applies (`assumption`): a person's page in every project, a project's page there and in one that draws on it, a Private project's page nowhere else (test).
- [ ] The surface a run reads through lists, serves and searches know-how pages, and the folder mirrors them; a map or `harness wiki` never rewrites or removes one (test).
- [ ] A know-how page cited as evidence by a checked kind is refused by the verifier (test).
- [ ] Failures: a page with no title, or a path already taken, is refused saying which; a page that cannot be stored is said where it was written, and its text is kept there.

### S217 · The agent writes a know-how page when asked, shown and undone
**MoSCoW-Must** · Needs: S215, S100 · Proposed

As a person, I want to say "remember how we lay out a method statement" and see what was written, so that I can teach the Companion in passing and take back what it got wrong.

**Acceptance criteria**
- [ ] Asked in a turn, the agent writes or changes a know-how page through a typed tool, as its writer; the turn names the page and what changed, and opens it (test).
- [ ] Undo on the turn takes the write back in one step: a new page is gone, a changed page is as it was, and no later run is served the undone text (test).
- [ ] A change to a page or section the person wrote is shown first, and nothing is rewritten without their yes (test).
- [ ] A page written while untrusted text (a document, a web page, a tool's output) was in the run's context is held under "to review" in the Wiki view and served to no run until the person keeps it, as S100 (quarantine beside untrusted text) holds a lesson (test).
- [ ] Failure: a failed write leaves the run to finish; the turn says why, and the page is listed under "worth checking".

Open decision: [O9](Decisions#open-decisions), how a lesson relates to a Wiki know-how page. Until then the agent writes a page only when asked.

## E10 Graph and Wiki views

### S062 · The Wiki view
**MoSCoW-Must** · Needs: S051, S004 · Active

As a person, I want to read the Wiki like a wiki beside the chat, so that I see what the project knows and how the agent got there.

**Acceptance criteria**
- [ ] A tree of module, Reference, Practice and casebooks opens on the project's front page; search finds pages; a stale page shows "out of date".
- [x] A page opens from a citation's source, a step or a graph node.
- [x] Analyst notes show under each page, with the typed acts as buttons.
- [x] A diagram that cannot be drawn shows "could not be drawn" and its source.

## E11 Web research

### S082 · Research as a task
**MoSCoW-Must** · Needs: S080, S034 · Active

As a person, I want to hand the agent a research question and get a cited answer drawn from my files and the web, so that I can rely on it in my work.

**Acceptance criteria**
- [x] The research skill plans the inquiry, searches, reads the project's files under the reading floor and the web, and delivers an answer with every claim cited to a span of a file or page.
- [ ] Each search and page read asks by its class; the plan card lists them and approves none (test).
- [x] A `research/<series>/` page lists the searches, the pages read and not read with why, and what was taken.
- [ ] Scored on research answer keys in `harness eval`.

### S083 · Check scholarly references
**MoSCoW-Should** · Needs: S082 · Active

As a person writing for an expert reader, I want every scholarly reference checked, so that I never cite a paper that does not exist.

**Acceptance criteria**
- [x] Each reference is checked against Crossref, then OpenAlex, on title, authors, year and DOI.
- [ ] One that cannot be verified is shown as "Reference not verified", never as clean.

### S228 · Web search switched on from the composer
**MoSCoW-Must** · `assumption` · Needs: S064, S079, S080 · Proposed

As a person, I want to switch web search on beside my question, and to be asked about searches in a way I can work with, so that a task can use the web without a dialog on every query.

**Acceptance criteria**
- [ ] A switch in the composer sets the egress mode "Web search on", for this chat or as the project's default. On, a run in the window is offered `web_search` and `read_page`, each call in the outbound log as built; off, neither. The narrower mode wins (window and app tests).
- [ ] The first time, one screen says what leaves (the queries, and the addresses of pages read) and what does not (the project's files). Declining leaves the switch off.
- [ ] How a search asks in a Shared and in a Private project is decided first, written on [Privacy and Security](Privacy-and-Security) and held by a test. Until then the built rule stands: a Shared project's every call asks in the takeover, and a Private project has no web.
- [ ] Failures: with no engine configured, "Add a search engine to research the web", with the choices; a call the mode blocks says so on its step; where a project has no web, the switch is off and says why (`assumption`).

Open decision: [O7](Decisions#open-decisions), how a web search asks in a Shared and in a Private project, and whether an unattended run may search.

### S229 · Research offered in the window
**MoSCoW-Should** · Needs: S228, S082, S184 · Proposed

As a person, I want to hand over a research question in the window and see what was searched and read, so that I can judge the cited answer.

**Acceptance criteria**
- [ ] A Research task is started from the window, its kind chosen as S184 (the kind comes from how the task was started) builds it, and runs what S082 (research as a task) built: the files first, then searches and page reads, every claim cited to a span of a file or of a page read (app test, the engine and the pages stubs).
- [ ] Its turn shows what it searched for, what it read, and what it left unread with why, taken from the run's own log (window test).
- [ ] A page's citation opens the kept page at its span, and the turn is kept in its chat.
- [ ] With web search off, or in a project with no web, it runs over the files alone, and the turn says the web was not searched and why.
- [ ] Failures, each on the turn: a search or a read the person refused is listed as not searched or not read, and never fetched; "No search engine answered", with each reason; a page not read says "Not read: …, because …"; a run stopped part way still shows what it searched and read.

### S230 · Spike: operating a browser
**MoSCoW-Should** · spike, 2 days · `assumption` · Proposed

As the product owner, I want both ways of operating a browser tried, and what each action would ask written down, so that I can decide how the agent fills in a portal's form.

**Acceptance criteria**
- [ ] Both ways are tried on the same tasks, which are going to a page, clicking, filling in a form and reading a page the person is signed in to: a browser pane of the app's own, and the person's browser through an add-on server. What worked, and on which local model, is written down.
- [ ] For each way the report says what each action would ask under the approval classes, and how its traffic passes the egress gateway and the outbound log.
- [ ] Each way's dependencies are listed with their licences, permissive only, and their size. The spike adds nothing to the app.
- [ ] It ends in an ADR put to the product owner, choosing a way or neither, with the stories of the epic that would build it.
- [ ] Failure: if neither way fills in the form inside the time box, the fallback is taken without reopening the design: operating a browser stays out, and a page behind a sign-in wall still reads "Not read", with why. The time box and the fallback are an `assumption`.

Open decision: [O3](Decisions#open-decisions), the choice this spike makes.

### S266 · A page the person refuses has its own line
**MoSCoW-Should** · Needs: S247 · Proposed

As a person who said no to a page being read, I want the step list to show that page as not allowed, so that I can see what the answer did not read.

**Acceptance criteria**
- [ ] A refused page reads "Not allowed: reading <its title or address>" on its own line of the step, and the run goes on with the pages allowed.
- [ ] Failure states: with every page refused, the answer says nothing on the web was read, and why.

## E12 Word, decks and PDFs

### S091 · PDF through Typst, and charts
**MoSCoW-Should** · Needs: S026 · Active

As a person, I want an answer or report as a PDF with its sources, and charts that match the numbers, so that I can share it as is.

**Acceptance criteria**
- [ ] An answer, report or casebook export is typeset to PDF in the app by Typst, with citations as footnotes and a sources list, and no network.
- [ ] Charts are SVG from the Rust chart renderer, embedded in Word, PowerPoint and PDF; every number in a chart carries its anchor.

### S200 · The Word and deck writers offered to runs in the window
**MoSCoW-Must** · Needs: S190, S086, S087, S088 · Proposed

As a person, I want to ask in the window for a Word document or a deck to be made or changed, so that the writers already built no longer need the `harness` command.

**Acceptance criteria**
- [ ] A run started in the window is offered `create_document`, `update_document` and `update_deck`, in a Private project too, since they carry nothing off this computer (test).
- [ ] Each asks as S190 (what a change asks) builds it: a new file, or a new version beside an original that is not open (`<name> (agent).docx`, `<name> (agent).pptx`), on the card listing the task's changes; a change the person asked for to the open file, with no further ask (test).
- [ ] A change's comment in Word, and its line in a slide's notes, give why and, in a checked kind, the run's sources, which `harness revise` never gave (test).
- [ ] Failures, each on the step with nothing written: a template or deck holding macros or embedded programs; a style the document does not have, naming those it has; a slide or shape the deck does not have; a change the person did not allow. An original that changed meanwhile keeps the agent's version beside it: "The original changed while I worked on it".

### S201 · A response filled into the open document from the Companion
**MoSCoW-Must** · Needs: S200, S148, S195 · Proposed

As a person answering a tender, I want to ask the Companion to fill the response open in front of me, so that each answer arrives in its place for me to review.

**Acceptance criteria**
- [ ] `fill_document` is a tool a run in the window calls, and does what `harness fill` does: the slots found and listed before anything is written, each asked as a question of its own, a long slot in parts, progress shown slot by slot (test).
- [ ] Into the open Word document each answer arrives as a tracked change by default, as S195 (the Companion edits the open Word document as tracked changes) builds them: under the agent's name, with a comment citing its sources, each claim in its anchor. Rejecting one puts back what was there (window test).
- [ ] The run is of the kind Fill a response, source-checked: only claims that cite a source and pass the support check are written.
- [ ] A slot the project cannot answer is left empty, with a comment saying what is missing.
- [ ] Failures, each on the turn: a document in which no slot is found, with nothing written; a slot whose answer failed, left empty with why; a file that changed meanwhile, the agent's version kept beside it.

### S202 · Deck changes: delete, reorder, pictures, tables
**MoSCoW-Should** · Needs: S088, S200 · Proposed

As a person preparing a deck, I want slides deleted and reordered, and pictures and tables put on a slide, so that the agent can reshape my deck and not only add to it.

**Acceptance criteria**
- [ ] `update_deck` takes four further changes (`assumption`: further changes, not new tools): a slide deleted, the slides reordered, a picture put on a slide, a table put on a slide. Pictures and tables go only into the deck's own layouts; nothing is invented, and every part not changed is kept byte for byte (test).
- [ ] Each change is listed in its slide's notes with why and its sources. How a deleted slide and a new order are recorded, when a deleted slide's notes go with it, is decided and written on the page first.
- [ ] A deleted slide's claims leave the citation map, and a reordered slide keeps its own (test, the deck read back).
- [ ] The changed deck is read back by the core, and the app's preview shows its slides in the new order (test).
- [ ] Failures, each refused in a deck's own words with nothing written: a slide the deck does not have; no layout that holds a picture or a table; a picture that is not there or cannot be read; a deck holding macros or embedded programs.

### S203 · PDFs merged, split and exported
**MoSCoW-Should** · Needs: S190, S091 · Proposed

As a person, I want PDFs joined, cut apart and made from the app's own outputs, so that a submission's parts become the files a portal asks for.

**Acceptance criteria**
- [ ] `merge_pdf` joins several PDFs into one, in the order given; `split_pdf` cuts one into several by page ranges (the names are an `assumption`). Each writes a new file and leaves the PDFs it was given as they were (`assumption`); the result is read back with the pages asked for (test).
- [ ] `export_pdf` makes a PDF from one of the app's own outputs through Typst, in the app, with nothing fetched, once S091 (PDF through Typst, and charts) brings Typst in. A checked kind's PDF carries its citations as footnotes; an unchecked kind's says "Not source-checked" (`assumption`).
- [ ] The tools are offered to runs in the window. Each new file is on the card of a task's changes (S190, what a change asks) and shows on its step with Undo.
- [ ] Asked for a Word file, a deck or a workbook as a PDF, the app says it is done in that application, by its own export, and makes nothing.
- [ ] Failures, each with nothing written: a file or a page that is not there, saying which (`assumption`); "Couldn't open: it is locked with a password"; a damaged PDF, "Couldn't open", with what was wrong.

### S268 · The deck test passes every time
**MoSCoW-Should** · Needs: S090 · Proposed

As a builder, I want the window's deck test to pass on every run, so that a failed gate means something is broken.

**Acceptance criteria**
- [ ] Why "asks the core for the deck's slides…" reaches the real `URL.createObjectURL` about once in twenty runs is found and mended in the test or the view.
- [ ] The test file passes 200 runs in a row, with no retry added.
- [ ] Failure states: if the cause is in the view, a deck whose picture cannot be shown says so in the window.

## E13 Files and folders

### S210 · Rename, move, copy and make a folder
**MoSCoW-Must** · Needs: S209 · Proposed

As a person, I want the agent to rename, move and copy my files and make folders in the Working Folder, so that I can hand it the filing I would otherwise do by hand.

**Acceptance criteria**
- [ ] `move_file` renames a file or folder, or moves it to another folder; `copy_file` copies a file under a new name or into another folder; `make_folder` makes an empty folder (the names are an `assumption`). Each takes only paths inside the Working Folder, fenced as `write_file` is (test).
- [ ] Each is a change like a write: kept in the work graph, shown on its step with the old path and the new, and undone under the same rules (test).
- [ ] Each is listed on the card of a task's changes (S190, what a change asks) and runs on its yes.
- [ ] A move or a copy onto a name that is taken counts as replacing that file: the card lists it as such (S190, what a change asks), and the file replaced is kept for Undo; a rename or a move makes no backup, since nothing inside the file changes (both an `assumption`).
- [ ] Failures, each on the step with nothing changed: a source that is not there; a target folder that is not there; a folder name already taken; a change the person did not allow.

Open point: whether a file over 8 MB can be moved or copied.

### S211 · Convert a file
**MoSCoW-Could** · `assumption` · Needs: S209 · Proposed

As a person, I want a file written out in another format beside the original, so that a simple conversion does not send me to another application.

**Acceptance criteria**
- [ ] `convert_file` (the name is an `assumption`) writes a file's content as a new file of another format beside it, under a name not taken. The original is left byte for byte (test).
- [ ] It converts only between the formats the open decision lists, which are then written on the page. Nothing is built before that decision.
- [ ] The new file is a change like any other: on the card of a task's changes (S190, what a change asks), shown on its step as "Created", with Undo.
- [ ] Asked for a Word file, a deck or a workbook as a PDF, the app says it is done in that application, by its own export, and converts nothing.
- [ ] Failures, each on the step with nothing written: a pair of formats it does not convert, naming those it does; a source that cannot be read; a path outside the Working Folder, where the model is told in a line.

Open decision: [O8](Decisions#open-decisions), which conversions the agent makes.

### S212 · A tidy-up asked once, as a list
**MoSCoW-Should** · Needs: S210, S190 · Proposed

As a person, I want a tidy-up of many files put to me once, as a list, so that I check forty renames in one look and not on forty cards.

**Acceptance criteria**
- [ ] Work on many files, such as forty scans renamed by date and sorted into folders by month, is put as one card listing every file with what happens to it: its old name and its new one, or the folder it moves to (window test).
- [ ] One yes runs the batch as listed and nothing off the list; a change outside it asks again; "Don't allow" changes nothing (test).
- [ ] Each file's change is still kept and undone on its own (test: one rename of the batch undone, the rest left).
- [ ] A listed change that replaces a file of the person's runs on the card's yes, kept and undone like the rest. Anything in the batch that would delete a file still asks in the takeover, naming the file.
- [ ] Failures: a file of the batch that has gone or changed since the list was shown is left as it is and named in the result with why, and the rest runs (`assumption`); a batch stopped part way says which files were changed and which were not.

### S213 · The coding tools moved behind the `coding` feature
**MoSCoW-Should** · Needs: S071, S072, S073 · Proposed

As the product owner, I want the parked coding code behind a cargo feature left off, so that nothing the app or `harness` ships can run a command, and nothing built is deleted.

**Acceptance criteria**
- [ ] `run_command` with its read-only list, the destructive-command rules, the Change kind with `final_change` and the `out_` handles, and the coding samples in evaluation compile only with the cargo feature `coding`. Nothing the app or `harness` ships turns it on (test: the default build holds none of them).
- [ ] `harness ask --commands` exists only with the feature on (`assumption`); without it the flag is refused in words.
- [ ] With the feature off, the file tools and the sandbox's self-check and policies for the parser worker, the model worker and add-ons work as before. Whether the read-only command policy stays outside the feature, since the self-check runs a child under it, is settled and written on the page.
- [ ] The supply-chain check is run for every crate only the feature uses and recorded with the supply-chain audits. The gate passes with the feature off, and the parked code's tests pass with it on.
- [ ] No code is deleted. Failure: a default build that still links a parked tool fails a test that names it.

### S357 · A change to a file the task names is made in few steps
**MoSCoW-Must** · `assumption` · Needs: S343, S353 · Active

As a person who asked for a small change to a file I named, I want it made and reported promptly, so that a one-line change does not take minutes.

**Acceptance criteria**
- [x] A task that names its file and asks for a change reads that file, and does not first read the project's material in parts.
- [ ] Once the change is made the run writes its result once: the change is not asked for again, and no further writing step follows.
- [x] The same one-row change, before and after, in steps and seconds.
- [ ] Failure states: a change that could not be made is still said plainly, with the file left as it was.

## E14 Extensions

### S074 · Install from a pinned source
**MoSCoW-Should** · Needs: S064 · Active

As a person, I want to see everything an add-on holds before it is installed, and to know it cannot change behind my back, so that I install only what I meant to.

**Acceptance criteria**
- [ ] A folder, a git URL with a commit, or an archive with its SHA-256 is accepted; anything else is refused, and a pin that does not match is never installed.
- [x] The dialog shows every host, tool with its class, script and file count before install; risky skill front matter is refused with why.
- [x] The add-on is copied in, never linked; an update is a new install shown again.

### S075 · MCP servers in the sandbox
**MoSCoW-Should** · Needs: S074, S063 · Active

As a person, I want to add MCP servers I trust and know they run fenced in, so that I can extend the agent without opening my machine.

**Acceptance criteria**
- [ ] A local stdio server runs through `rmcp` under the add-on policy, reaching only its declared hosts through the gateway's proxy with its own credential.
- [x] Every tool is at least class (b); a server's hints may raise a class, never lower it (test).
- [x] Results are validated, capped and triaged before the model sees them.

### S076 · Tool definitions pinned by hash
**MoSCoW-Should** · Needs: S075 · Active

As a person, I want a tool that changes after I approved it to stop until I look, so that a server cannot swap a harmless tool for a harmful one.

**Acceptance criteria**
- [ ] Each tool's name, description, input schema and nested descriptions are hashed at approval and compared on every connect and `tools/list_changed`.
- [ ] A changed tool is off, with "Review the change" showing the diff; approving it records the new hash.

### S077 · Skills
**MoSCoW-Should** · Needs: S074, S030 · Active

As a person, I want to add skills written for other agents and have them work here, so that I can reuse what already exists.

**Acceptance criteria**
- [x] An agentskills.io-shaped skill installs; the model sees its name and a description of at most 60 characters until it is used.
- [x] A skill's scripts are never run (ADR 0104): they are listed at install, so the person sees them, and stay off.
- [ ] The install dialog and `harness check-skill` say of each script that it is not run: never a tool at class (b), never "Can't run on this computer yet".

### S078 · The progressive catalogue
**MoSCoW-Should** · Needs: S075 · Active

As a person with many add-ons, I want the agent to find the tool it needs without its window filling with tool definitions, so that a small model stays sharp.

**Acceptance criteria**
- [ ] `search_extensions`, `inspect` and `call` are always present; discovery switches on past 5 % of the answering model's usable context, and every definition loads below it.
- [x] Definitions found go after the cache breakpoint, so the prompt's tool block never changes within a chat (test).
- [x] A tool reached through `call` asks by its own class.
