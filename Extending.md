This page covers the ways Causal Companion can be extended: skills, add-on servers (MCP), document types and
modules, and the built-in tools every run starts from. It also lists what is parked. Each part says what is built.

## In short

- **Skills and add-on servers lead** (ADR 0107): they are what a person adds. A skill is written know-how; an add-on
  server is an MCP server that gives the agent tools.
- **Document types and modules are data.** A document type names a kind of file and the template a written one
  takes. A module (shown on screen as a **pack**) adds a domain's own kinds of thing and link to the graph.
- **An organisation's own knowledge is a module overlay** over its own folder (ADR 0074, ADR 0114).
- **Each attach point has a contract, a starter template and a validator** (ADR 0041). The validator an author runs
  is the same check the app runs at install or load.
- **The built-in tools are a closed set**, part of the pinned core. The harness may learn when to use a tool, never
  add one.
- **The core never names a domain.** Words like "tender" or "lease" live in skills, modules and document types; a
  gate scan refuses them in the core crates.

## Which one to build

| You want | Build |
| --- | --- |
| The agent to follow a method for a kind of work: answering a tender, writing board minutes, reviewing a contract | A [skill](#skills) |
| A tool the app does not have: a lookup in a public register, figures from a bookkeeping system | An [add-on server](#add-on-servers-mcp) |
| Letters, reports or decks in your own template, or a kind of file read into named fields | A [document type](#document-types) |
| A domain's own things in the graph: for a property firm, leases, tenants and break dates | A [module](#modules) |
| The agent to know your house style or a standing instruction | Nothing: write a page in the [Wiki](Project-Wiki) |
| Models on more hardware, or another machine | Nothing: add a model host in Settings ([What to run it on](Models-and-Hosts#what-to-run-it-on)) |

## Rules every add-on follows

- **Pinned sources only** (ADR 0037). An add-on installs from a source that cannot move. There is no marketplace and
  no automatic update: an update is a new install, approved again.
- **Shown, then copied in** (ADR 0034). An add-on is read without running it, and every host, tool, script and file
  is shown. It is copied into the data folder's `extensions/`, never linked. A file changed since voids the
  approval.
- **Code runs only in the sandbox** (ADR 0036). An add-on's program sees its own folder and a scratch folder, never
  the home or data folder, and reaches only the hosts approved at install, through the egress gateway. With no
  proven sandbox it installs but stays off. A skill's scripts are not run at all.
- **Every add-on call asks.** An add-on's tool is at least approval class (b); one that destroys is class (c),
  confirmed in a takeover. Nothing an add-on says lowers a class (ADR 0033).
- **The project's level binds.** A tool that reaches a host asks as class (c) in a Shared project and is not offered
  in a Private one ([Privacy and security](Privacy-and-Security#tools-that-carry-text-out)).
- **What an add-on brings is text the app does not control.** A skill's body and a tool's description are prompt
  text, shown before install; a module or document type from someone else is labelled untrusted in the prompt. A
  tool's output is validated, capped and triaged before a model reads it.
- **No self-granted power.** An add-on asking to approve its own tools, switch off the sandbox or change approvals
  is refused at install.
- **Nothing fails silently** (ADR 0042). Each add-on lists its checks with their state.

### Installing an add-on

Add-ons are managed in Settings › Add-ons, or with `harness addon`.

1. **The person names a source**: a folder; a `.zip` archive with its SHA-256, written
   `<archive.zip>#sha256:<64 hex>`, as a file or a web address fetched through the gateway; or a git commit,
   written `git+https://<repository>#<full commit>`, which is accepted but not yet fetched.
2. **The app reads it without running it.** A branch, a tag, a short commit, a link inside it, a program outside its
   folder, or a host given as a wildcard or an address is refused, each in words.
3. **The install dialog shows it in plain words**: what it adds, every host it can reach, its tools with their
   classes, and its scripts and files, with detail behind "more".
4. **The person approves the hosts and the install.** The approval covers exactly the files shown.
5. **Installing switches nothing on.** An add-on is switched on per project.

## Skills

A skill is the method a person would hand a new colleague: the steps, the checks and the layout for a kind of work.
It is a folder with a `SKILL.md` in the agentskills.io shape, read by one loader (ADR 0034).

- **A skill is text.** Office files are made and changed by the app's own tools; a skill says how to use them
  (ADR 0104). A `scripts/` folder is listed at install and never run.
- **The model sees only a skill's name and a description of up to 60 characters** until the skill is used; its body
  loads then. A longer description is kept whole, and the install dialog asks for a short one.
- **A skill is used by starting a question with `/<name>`** (`assumption`), or from Start something. The composer
  shows it as a tag with Remove, and the turn shows the skill's name, never the `/name`.
- **A skill names its kind of task** in its front matter, as `kind:` (`assumption`), so starting it sets the kind,
  which the person can change ([Task kinds](Task-Kinds)).
- **A skill may give a project a checklist** of its work, by a `checklist:` line saying what an item is. Its first
  use in a project draws the list from the project's documents in one model call; it shows in the project pane with
  progress. Nothing yet marks an item done.

### The skills in the box

They live in the code repository's `skills/`, ship with the app, need no install and are on in every project. They are the Start screen's ways to begin ([Window and screens](Window-and-Screens#the-start-screen)).

| Skill | Kind of task it starts |
| --- | --- |
| `respond-to-a-tender` | Fill a response, source-checked; it has a checklist of the tender's questions and their weights |
| `write-from-a-folder` | Draft, not source-checked |
| `review-a-document` | Edit, not source-checked |

### The contract

- **`name`**: lower-case letters, digits and hyphens, 1 to 64 characters, the same as the folder's name.
- **`description`**: what the model chooses the skill by.
- **Also honoured**: `disable-model-invocation` (only the person starts it), `paths`, `argument-hint`, and the app's
  own `kind` and `checklist`. Shown and not used: `license`, `compatibility`, `metadata`.
- **Never honoured**: `allowed-tools`, and a `` !`cmd` `` line in the body; each is reported and never run.
  **Refused**: `hooks`, and any key that touches the sandbox or the approvals.
- **An installed skill is on per project**: `harness addon on <name> --project <p>`. A skill whose installed files
  changed since approval is left out of a run, and the result says so.

A worked example, `templates/examples/chronology/SKILL.md`:

```markdown
---
name: chronology
description: Build a dated chronology of events, each cited.
argument-hint: "[from date] [to date]"
---

# Chronology

Use when the person asks for a chronology, a timeline or the order of events.

1. Collect every dated event in the project's documents.
2. Write one row per event: the date as the source gives it, what happened
   in one sentence, and a citation to the passage.
3. Sort by date, oldest first. Put undated events last, under "Undated".
4. Never infer a date the documents do not state.
```

The starter is `templates/skill/`; the validator is `harness check-skill <dir>`. It reports the honoured fields,
a description over 60 characters with the short one it would offer, what is never honoured, every script, and the
hash of the whole file set, which is what an install approves.

**Open**: the 60-character limit. The agentskills.io format allows up to 1,024 characters, so most skills written
for other agents lose the words that say when to use them.

**Proposed**: a project's switch for a skill in the window; the model choosing a skill itself, through the
catalogue; copying in skills from another agent's skills folder, chosen one by one.

## Add-on servers (MCP)

An add-on server is a local MCP server, in any language, that gives the agent tools. The app is an MCP client only:
it lists a server's tools, calls them and listens for a changed list. A server asks the app for nothing.

**No server can run yet, on any platform.** The stdio client and the gateway's proxy for each add-on are not built,
so an installed server shows "Can't run on this computer yet", with why. What follows is built where it says so,
and otherwise the contract a server will be held to.

- **Over stdio, in the add-on sandbox**, started by the app and stopped when switched off or when the app closes.
  Remote servers over HTTP on the person's network come later.
- **Documents arrive as arguments, never as paths.** The app's own tools do all file work.
- **A side file, `mcp-server.json`**, declares the server so everything is shown before anything runs: `name`,
  `version`, `description`, `command` (one program inside the add-on's folder), `args`, `hosts` (each named
  exactly; never a wildcard or an address) and `tools` (each with `name`, `description`, `destructive` and
  `inputSchema`). Any other key is refused.
- **Nothing is built or fetched at install.** The pinned source carries what runs.
- **Its output is untrusted.** A result must have a result's shape. Text is kept; a picture, sound or bytes is named
  and left out; the whole is capped. Built.
- **Tools are pinned by hash.** At install each tool's name, description and input schema are hashed (SHA-256 over
  canonical JSON). A changed tool, or one never approved with its definition, is off until the person approves the
  change, shown beside what was approved. Built, against a tool list given as a file (`harness addon review`); the
  live compare waits for a server to run.
- **Classes.** A tool is class (b) by default; `destructive: true` in the side file, or the server's own
  `destructiveHint`, makes it class (c). Other hints change nothing. Built.

**Proposed**: the stdio client (on the official Rust SDK, `rmcp`, not yet a dependency), the per-add-on proxy, the
starter template and `harness check-mcp-server`; remote servers.

### The progressive catalogue

Add-on tools and skills will reach the agent through three fixed meta-tools, `search_extensions`, `inspect` and
`call`, placed after the built-in tools so the prompt's tool block never changes within a chat (ADR 0035). The
catalogue holds what is switched on in the project; past a share of the model's context (5 %, `assumption`) only
the meta-tools are listed and the rest is found by search. `call` asks at the called tool's own class. Built and
tested; not yet given to the app's runs, since no server can run.

## Document types

A document type says how a kind of document is recognised and, above all, the template a written one takes
(ADR 0012). It is data the person supplies: no code, no graph types and no level (ADR 0090).

- **Where it lives.** In the person's library, copied into each project that takes it, with its template, never
  linked. A project shows "1 update available" when the library's entry has changed. A module may carry default
  types, shown under "From packs". Each project's types are in Settings › This project.
- **Recognising.** `recognise` describes the kind of document; System One suggests a type for each document, and
  the person's choice outranks the suggestion. `fields` name what is read from it, each one of six kinds: `text`,
  `number`, `date`, `flag`, `oneOf`, or `entity` naming a base type such as `ORGANISATION`.
- **Writing.** `template` is a Word (`.dotx`) or PowerPoint (`.potx`) template; `sourcesShowAs` says how a
  source-checked document carries its sources (`comments` or `footnotes` in Word, `notes` in a deck); `marking`
  puts the project's level in the header or footer. A macro-enabled template is refused, and a template is opened
  only in the sandboxed parser worker.

The starter is `templates/document-type/`, with a worked example in `templates/examples/contract/`. The validator,
`harness check-document-type <dir>`, checks the shape and fields, then writes a probe document in the template.
`harness types add`, `take` and `suggest` manage the library from the command line.

**Built**: the library and project copies, the suggestion, a Word document written in a type's template from a
result, the validator and starter. **Proposed**: sources and marking applied to a written document; fields read
into a document's source page; a deck written from a `.potx`; a workbook template (`.xltx`); `sourcesShowAs: none`.
The type's own `sensitivity` field, which ADR 0090 ended, is still accepted and is to be removed.

## Modules

A module is a domain pack, and it is data only (ADR 0107). It adds graph types, extraction framing, Reference
pages for the Wiki, document types and seed skills. A module supplies; the app does: a module never calls a model
and never touches storage.

- **The manifest**, `module.json`, read through the `sdk` crate (`crates/sdk/src/manifest.rs`) with unknown fields
  refused. Its header: `id` (lowercase kebab, which namespaces every graph type), `version`, `tier` (`D`),
  `publisher`, `title` and `about`. Then `requires` and `optional`, `overlays` (the graph types), `reference`,
  `documentTypes`, `extraction`, `harness` (seed skills, words for the tools, walk recipes) and `sources` (search
  hosts used only through the app's web tools).
- **Graph types refine the base ontology** and never redeclare it (ADR 0003). A kind of thing names the base type it
  refines; a kind of link names what it may join at each end, and a write that breaks a link's ends is refused
  ([Causal graph](Causal-Graph)).
- **The type allowlist is the injection backstop.** Extraction output outside the project's allowed types is dropped
  and counted.
- **Everything is in its folder.** The manifest names its files by relative path; nothing outside is read.

### The organisation's own knowledge

One module is in use: `org`, carried in the app (`modules/own-knowledge/`). The base ontology is a case's: causes,
decisions and events. It cannot say what an organisation offers, to whom and against whom, so this module adds
offers and sectors, and links such as sells, customer of, partner of, competes with, targets and proven by. Its
guidance names the organisation for "we", "our" and "us". The organisation's folder, chosen once in Settings ›
General, is read with it, and every project draws on that folder (ADR 0114).

### How a project picks up a module

- **None to begin with.** A project with no module runs on the base ontology and the app's general framing.
- **A suggestion card** in the Companion pane offers up to three modules, best first, when files arrive. A System
  One choice matches up to 24 files' paths and openings against each module's title, about and kinds, offering one
  at a probability of 0.25 or more (`assumption`). "Use these" switches them on; "No thanks" is remembered.
- **Switching one on** changes how the folder is read, so the next map reads every document again with its types.
  The window says so, and holds the switch while a map runs. Switching it off keeps what it wrote, each node and link
  recording the `module@version` that asserted it.
- **A person's own module** goes in the data folder's `modules/` and counts with no restart. Settings › Add-ons
  lists each module with its version, and any refused with every problem.

The starter is `templates/module/`, with `templates/examples/student-research/` as a worked example. The validator
is `harness check-module <dir>`. The schema as built still accepts the parked fields `arcs`, `angles`, `checks`,
`server` and `sensitivityFloor`; a data-only module leaves them out.

## The built-in tools

A closed, typed set, bound to the project when a run starts. Each tool has a strict schema and an approval class
fixed in code (`crates/tools`). The model fills in a typed call; no tool takes a project id, no query the model
writes is run, and there is no shell.

| Group | Tools | Class | State |
| --- | --- | --- | --- |
| The graph | `resolve`, `neighbourhood`, `causal_paths`, `timeline`, `evidence` | (a) | Built |
| The graph | `value_flow`, `identity`, `motif` | (a) | Proposed |
| The Wiki | The Wiki tool (named `codex` in code): its index, a page, a ranked search | (a) | Built |
| Documents | `read_document` (a mapped document, a span at a time); `search_project` (by words and meaning) | (a) | Built |
| The web | `web_search`, `read_page` | (b) | Built; offered only under "Web search on", never in a Private project |
| Files | `read_file` (a); `write_file`, `change_file`, `state_changes` (b, or (c) to delete or overwrite) | (a) to (c) | Built ([Office documents](Office-Documents#files-and-folders)) |
| Files | `move_file`, `copy_file`, `make_folder`, `convert_file` | Not set | Proposed |
| Office | Create, update and fill Word files; update decks | (b), or (c) into the person's own file | Built in the `office` crate; reached from the `harness` command, not yet offered to a run |
| Office | Workbook and PDF tools | Not set | Proposed |
| Add-ons | `search_extensions`, `inspect`, `call` | The called tool's, at least (b) | Built; not yet given to a run |

**What a run in the window is offered today**: the eight built read tools, and in a project with a Working Folder
the file tools. The web tools only while the egress mode is "Web search on", which nothing in the window sets yet.
A run ends in a delivery, not a tool call: an answer, a document or a result, by its kind of task.

**Adding a built-in tool** is a change to the code by its builders, never an edit by the harness: a schema, a fixed
class, a sandbox policy if it starts a process, its failure states, and a story.

## Parked

A feature that is declined is parked, not deleted: its code stays behind a switch left off, so it still compiles.
Nothing the app ships turns a parked switch on, and bringing one back needs a decision of its own.

| Parked | Decision | State |
| --- | --- | --- |
| Angles, shown as Perspectives: a point of view a turn takes over a project's modules. A skill or a Wiki page does that job | ADR 0107 | Still on as built (the `@` shortcut in the composer) until a story moves it behind a switch |
| Module tiers B (a Rust crate) and X (a sandboxed server), with module checks and report layouts | ADR 0107 | No tier B module ships and tier X cannot run. Code a person adds is an add-on server |
| The command tool, the Change kind of task and coding in evaluation: the product is not for coding | ADR 0100, ADR 0102 | Still reached by `harness ask --commands` until a story moves it behind a `coding` feature; nothing in the window |
| OCR: reading scans | ADR 0097, ADR 0098 | Behind the cargo feature `ocr`, left off |
| A project's own values of the harness's settings | ADR 0113 | Behind the cargo feature `project-harness` |
| The Wiki copied one way into a folder chosen at first launch | ADR 0121 | A setting nothing in the app sets |

## Read next

- [Privacy and security](Privacy-and-Security): approvals, the sandbox and the gateway every add-on runs under.
- [Office documents](Office-Documents): the file and office tools in use.
- [Causal graph](Causal-Graph): the base ontology a module's types refine.
- [Architecture](Architecture): which crate owns each attach point.
