This page describes the app's one window as it is built: the panes around the open document, projects, chats and
tasks, search, Settings, and what a run shows while it works. Each part says whether it is built, proposed or parked.

## In short

- **Document-first, like Word with a pane on each side** (ADR 0084): the open document at the centre, the project
  pane on the left, the Companion pane (the chat) on the right, a toolbar above and a status bar below.
- **One window** (ADR 0111). Settings is a page of it. Every question the app asks is a takeover inside it that
  waits for an answer. Only folders and files are chosen in the operating system's own dialog.
- **The window holds no logic** (ADR 0044). Every screen draws what the Rust core hands it and sends intents back.
  The words a person reads come from the core.
- **Nothing fails silently** (ADR 0042). Every failure says what went wrong and what to do next, in plain words.
- **One person's desktop** (ADR 0078): there is no sign-in, no account and no admin screen. See
  [Privacy and security](Privacy-and-Security).

The window lives in `apps/ui` (React and TypeScript, its views in `apps/ui/src/views`) and the shell in
`apps/desktop` (Tauri 2). How the parts fit is on [Architecture](Architecture).

## The window

| Part | What it holds |
| --- | --- |
| Toolbar | The project switcher, whose menu holds recent projects, New project…, Project settings…, Memory… and Close project. The Working Document's name and "Saved" or "Unsaved changes". Toggles for the two panes. "Open in Word" |
| Project pane, left | **Sources**: the project's folders with the Working Folder marked, the projects it draws on, and files it could not read, each with "Try again". **Files**: the Working Folder's files, every folder opened and closed by a click and closed at first, the one holding the project's Wiki among them; a page's file opens the page in the Wiki (S438, S439). **Search chats**. **Checklist**, when a skill gave the project one. **Outline**: the open Word document's headings. **What it knows**: Graph and Wiki, each opening at the centre |
| Centre | The Working Document in the Word editor, a full page wide. Or the project's graph or its Wiki, each with a Close button. With no Working Document, "Choose or create a Working Document" above the graph |
| Companion pane, right | The chat: each turn with its kind, its step list and its result. A pack suggestion card when one is offered. The composer below |
| Status bar | The cog that opens Settings (bottom left); mapping and other long jobs, each with Stop; Update map, Map again, Fast and Deep; a passing notice; the project's level |

- **A source opens over the Companion pane**, never over the document. A citation opens its document read only at
  the passage used, with "Back to the chat", "Open the file" and "Its Wiki page". A file chosen in the project pane
  opens the same way.
- **Each pane folds and resizes**, and keeps its width. Drag its divider or use the arrow keys to resize;
  double-click, press Enter or drag it under 200 px to fold it. A folded pane leaves an edge that unfolds it.
- **The page keeps room.** At 1100 px wide and narrower an opened pane lies over the centre instead of narrowing
  it. When the page has under 600 px beside its margins, or the window is under 1200 px wide, the project pane
  folds itself, unless the person opened it themselves (`assumption`: both widths are first guesses).

## The Start screen

Shown when no project is open.

- **Get ready**, first, while a model the app needs is missing: each thing it works with, there or not, and one
  button to Settings › Models, where all of it is set up (S422). Once the app can work, only what is optional and
  missing is offered, in one line.
- **Start something**: Respond to a tender, Write from a folder, Review a document. These are the skills that ship
  with the app ([Extending](Extending#skills)). Each card says its kind of task and whether it is source-checked.
  Choosing one makes a project from a folder, with the skill started.
- **Recent projects**, each with its Working Document, its count of documents, when it was edited or mapped, and
  a "Private" badge where it is Private.
- **New project…**, for anything else.
- Where this computer cannot unlock the data and a recovery code would mend it, the code's entry sits under the
  failure ([Privacy and security](Privacy-and-Security#data-at-rest)).

## Projects

A project is a set of folders the app maps into a [causal graph](Causal-Graph) and a [Wiki](Project-Wiki), and
the chats about them. How a folder is read is on [Reading a folder](Reading-a-Folder).

- **Sources.** A project has one or more folders. One is the **Working Folder**: the only place the agent may
  change files ([Office documents](Office-Documents#files-and-folders)). It may also draw on other projects, read
  live, and on the organisation's folder, chosen once in Settings (ADR 0083, ADR 0114).
- **The Working Document** is the one Word file a project has open in the editor (ADR 0085). It is optional: a
  project may only hold knowledge.
- **Shared or Private.** Every project is Shared unless the person marks it Private (ADR 0090). The level decides
  which model hosts may read it and whether anything from it may leave the computer
  ([Privacy and security](Privacy-and-Security#shared-and-private-projects)).

### New project

One sheet over the window (S425). It says what is missing until the project can be made, the models it would lack
at the level chosen among them.

| Part | What the person does |
| --- | --- |
| The folder | Add a folder…, Add a project… to draw on, or drag folders in from the Finder. One folder is the Working Folder, the first by default, and it names the project until the person does |
| Who may read it | Shared or Private, in the core's words, saying what each means |
| A Word document to work on | Optional, and folded away. Choose a Word file in the Working Folder (after a backup warning), create a blank one, or copy one under a new name, such as a buyer's response form |

"Make the project" makes it in one go, or nothing, saying where it failed. The first map of a new project then
takes over the window in the [build view](#the-build-view).

### Pickers

- **Add a folder…** opens the system's folder dialog; a file is chosen in its file dialog, opened at the Working
  Folder. The core opens the dialog and receives the path.
- **Folders dragged in** onto the new-project sheet or Sources are added. A file dropped where folders go is
  refused, saying so.
- **No field takes a path.** The `harness` command takes paths; the window never does.

## Chats, kinds and search

- **A chat is a line of turns in a project.** A turn can be an answer, a draft, an edit to the open document or
  other work. Each has a **kind of task**, and the kind decides whether the result is source-checked (ADR 0101;
  [Task kinds](Task-Kinds)).
- **The composer** shows what the turn reads (the open document, and the selection if there is one), a "Kind of
  task" choice that defaults to "Let the Companion decide", Ask, and Stop while a run goes. A skill can be started
  from it; it shows as a tag with Remove. "Improve the harness with this task" is a box beside Ask.
- **Ask again as…** puts the same question again as another kind, shown beside the first.
- **Search chats** is full-text over chat titles and turns, in This project or All. Each word matches the start of
  a word, accents aside, and at most 20 hits come from one project. A hit opens the chat at the turn. A Private
  project that is not open shows only its chat's title and the project's name; opening it searches it again whole.

### Scheduled tasks

A scheduled task is a saved task that runs with nobody present, on a time every day or one day a week. It is set
in Settings › Harness.

- **Approved once, as a whole**, in a takeover that shows the task, its budget (model calls, tokens and minutes),
  the egress mode and every call it may make. The approval is a signed allowlist; editing the task voids it.
- **It pauses rather than guesses**: on a call off its list, an open argument filled from a Shared project's
  material, its budget reached, an approval only a person could give, or a wider egress mode than it was approved
  under. From a Private project's material the call is blocked. A pause shows as a notice in the window with
  "Review".
- **Closing the window hides it to the tray**, so tasks still run while the app is open. A run missed while the app
  was closed runs once at the next launch and says it ran late.
- A finished run appears in the project's chat as a turn. No system notification is built.

The rules behind the allowlist are on [Privacy and security](Privacy-and-Security#unattended-runs).

## What a run shows while it works

Everything a run does is in view, in the chat, as it happens.

- **The step list.** Each step of the run is a row, in the order it came, in plain words: what was looked up, what
  was read, who answered. A reply served from the saved-reply cache says no model ran. A step whose host stopped
  answering says it moved to another host. A failed lookup says so and is never also shown as done.
- **Tool calls** show as rows with their result or failure.
- **An ask waits in view.** An approval card ("Allow once" or "Don't allow") sits at the foot of the pane while its
  run's steps are in view, and the list's top line says it is waiting. A change to files, a deletion, or a call
  that cannot be taken back is asked in a takeover over the whole window instead
  ([Privacy and security](Privacy-and-Security#approvals)). A step not asked after all says why.
- **A file the run changed** shows as its own row: "Created", "Changed" or "Deleted" with the path, the diff, the
  file's hashes before and after, and Undo ([Office documents](Office-Documents#what-is-kept-and-undone)).
- **The result.** A source-checked kind gives an answer with its citations, "Source-checked", "What it drew on" and
  "How this answer was made" (the checks, the sources for each claim, what was read, who answered, the settings it
  ran with, how far the folder is read, the steps). An
  unchecked kind says "Not source-checked", shows what it drew on, and marks each gap where the documents did not
  hold what was needed ([Cited answers](Cited-Answers)).
- **Under a result**: "Create a Word document" writes it into the project's `outputs` folder; under a cited answer
  "Insert at the cursor" and "Replace <section>" put it into the open document
  ([Office documents](Office-Documents#word)).
- **What was learned** from the question shows as "Remembered: …" lines, each with Undo.

### Mapping in the status bar

A running map says its step in plain words, how far it has got, the document being read and the things and links
found so far, with Stop and Watch. It ends with one short line, the full account behind Details.

With no map running, the status bar offers four ways to map (ADR 0154, S485 to S487):

- **Update map** reads only what changed; a project not yet mapped offers **Map this folder**.
- **Map again…** asks first, then takes away what the map made (the graph, the map's Wiki pages, the cards and what
  depth found) and maps the folder from scratch. The person's own pages, answers and saved replies stay. It is
  refused, with nothing taken away and headed "Map again was not started", on Deep with no model that may read the
  project, and while a question is being answered, as its reading in depth writes into the map.
- **Fast** and **Deep**, the project's own choice: Fast is the quick map ([Reading a folder](Reading-a-Folder#the-fast-map)),
  Deep reads every document in depth as it maps. A choice steers the next map the person starts; questions, and the
  app's own map as the project opens, read the project as its last whole map ran.

### Causes to check

Above the project's graph, "12 causes to check" opens the list of causes System One found and was not sure enough
to draw, each with why it waits and the document's words, and "It is a cause", "It is not" and Undo
([Causal graph](Causal-Graph#causes-that-wait-for-the-person)). Nothing shows where none waits.

### The build view

The first map of a new project takes over the window (ADR 0116). Watch opens it on any running map.

- **The graph grows across the window** as the map stores each thing and link, in 3D, or 2D where 3D cannot be
  drawn. Here and wherever the 3D graph is shown, it stops drawing once nothing moves, and starts again at a touch or
  a change, so a still graph takes no processor (S437).
- **A glass strip across the top** says what the status bar says, with Stop and "Carry on working", which closes the
  view while the map goes on. Escape is "Carry on working".
- **A glass panel beside the graph is the Wiki being written**: "Writing page 4 of 19" with the page's title, the
  tree filling in, and the newest finished page revealed at reading pace. It shows the page's stored text, never a
  model's words as they arrive. Under reduced motion pages appear whole.
- **When the map ends the view stays** with the graph as it stands until closed, saying in one line what was built,
  what a stopped map kept, or a failure with what to do next.
- Nothing behind it can be clicked while it is open; Settings and the app's asks are laid over it.

## Settings

Settings is one page that takes over the window, opened from the cog at the bottom left or with ⌘, (ADR 0111). A
rail of tabs runs down its left. A setting lives in one place: what is set once for every project is in the app's
tabs, and a project's tab holds only what is its own (ADR 0113). Back, Escape or ⌘, again leave the page; the
project behind it carries on.

| Tab | What it holds |
| --- | --- |
| This project (while one is open) | Its name; its Working Document, changed or cleared; Shared or Private, saying what changes before it is saved; its sources; its document types; Export…; Delete project… |
| General | Light or dark; the organisation's folder every project draws on; the Word editor's settings (pictures in documents, text shaping) |
| Models | What the app works with and whether it is there, with Check models; the model hosts, each with its models, measurements, trust for Private and roles, added and removed here; the models on this computer; saved model replies ([Models and hosts](Models-and-Hosts)) |
| Network | The app's own private-network connection; the search engines |
| Harness | Every learning gate with its value and default; the extraction budget; scheduled tasks |
| Add-ons | Packs (modules) with their versions, and any refused with every problem; add-ons installed from a pinned source, and the install dialog ([Extending](Extending)) |
| Security | What protects the data key; whether the sandbox passed its check this session |
| Help | How to start and what to do when something fails, in seven short parts: what you need, the models, a project, the first map, asking, causes to check, failures. It comes with the app and opens no page elsewhere (S429) |
| About | The version, updates, and everything the app ships that is not its own, each with its licence and text |

**Memory** opens from the project switcher's menu: About you (the person's profile), what each project learned,
with Keep and Discard for lessons that wait for review, harness versions with Go back, and each change with Undo.

## Asks are takeovers

A question the app asks covers the whole window, the page behind it blurred, and waits until it is answered: the
backup warning, "Save changes?", a deletion, a change to files, or a call that cannot be taken back. The safe choice
has the keyboard and is what Escape gives. The window answers only by naming the question and one of its choices.

## The look

The look is the Causal Companion design system: a set of tokens for light and dark, three fonts and a few
components. The tokens are CSS variables in `apps/ui/src/tokens.css`, every name starting `--ds-`.

- **Light is the base, with a dark toggle** (ADR 0020). Dark is its own palette, never light inverted.
- **Text meets a 4.5:1 contrast against its ground** in both themes. A status colour always comes with a word.
- **One teal accent carries meaning**: the primary button, selection, the graph's lit links.
- **A cause stands out from the graph's other links** (S428): drawn stronger than a link that only says who, when or
  where, with its own line in the key.
- **Three fonts, bundled and never fetched**: Space Grotesk for headings, Inter for everything read or operated,
  IBM Plex Mono for what a machine would print. All are under the SIL Open Font License 1.1, in `apps/ui/src/fonts`.
- **Words**: plain UK English, sentence case, no emoji. A control says what happens ("Draft section", "Undo"); a
  failure says what went wrong and what to do next.
- **Motion**: 160 ms for controls, 320 ms for cards, 620 ms for entrances, none under reduced motion.
- **The graph's kinds each have a colour**, always named in words beside it.

The window's check holds the look: a stage stylesheet may not carry a colour, shadow, radius or duration of its
own, every word-and-ground pair on the stage is held to 4.5:1, and a missing bundled font stops it.

## Built, proposed and parked

| State | What |
| --- | --- |
| Built | The three panes with the Word editor at the centre; one Working Document a project; Sources, Files, Search chats, Checklist, Outline and What it knows; citations and files opening over the Companion pane; the Start screen with Start something; the new-project sheet; pickers and drag-in; kinds of task in the composer and on each result; Ask again as; the step list, approval cards and takeovers; file changes with diff and Undo; the build view; the causes to check above the graph; Settings as one page; Memory; search across chats; scheduled tasks and the tray |
| Partly built | The design system: the graph's stage, the build view and the map status draw from the tokens and fonts; the rest of the window keeps its older variables until it takes them |
| Proposed | Any file of the Working Folder opening at the centre, with previews for workbooks, decks, PDFs, text and pictures (ADR 0103); a plan card when a turn needs one; a web search switch on the composer (ADR 0106); "What left this computer", the outbound log in Settings; a setting for tracked or plain changes; an unchecked turn's summary in chat search; search by meaning; system notifications for scheduled runs; a way for the checklist to mark items done |
| Parked | Perspectives (angles), still on in the composer as `@` until a story moves them behind a switch ([Extending](Extending#parked)); a project's own values of the harness settings; Settings in a separate window |

## Read next

- [Office documents](Office-Documents): the open document, the editor and the file tools.
- [Task kinds](Task-Kinds): what a turn of each kind delivers.
- [Asking](Asking): what happens between Ask and the result.
