Each project has a Wiki: a folder of Markdown pages that say what the project holds and, in time, how the person's work is done. This page covers where the Wiki lives, what a map writes there, how a run reads it, and what is and is not evidence.

## In short

- **The Wiki is half of the app's own knowledge of a project**, beside the [causal graph](Causal-Graph) (ADR 0105). A model reads it before it works, so it knows what the project holds without reading every file.
- **It is a folder of Markdown files**, `wiki` in the project's Working Folder, and **the files are the truth** (ADR 0121, ADR 0122). The project's file keeps an index of them for search and staleness, rebuilt from the folder at any time.
- **Three hands write it**: a map and the `harness wiki` command, the agent with its file tools, and the person in any editor.
- **It orients and instructs; it never grounds.** A page the app writes is never evidence. **A page the person wrote is a document**, mapped and cited like any other (ADR 0123).
- **The harness's own pages are for the person only**: never shown to a run, and searched apart so they never move a run's ranking.
- **The index rides into the plan's prompt**, so a run starts knowing what the project holds and what it has not read.

## A folder of Markdown files

- **Where**: every project has a Working Folder, and its Wiki is the folder named `wiki` at the top of it. A folder of that name already there, in any case, is taken as the Wiki: a wiki the person already keeps becomes the project's.
- **Not through a link.** A `wiki` that is a link is not the Wiki: it is another source, mapped like any link in the Working Folder, and the project's pages then stay in its file. The Wiki's view says why. Nothing is written or removed through a link.
- **Started with the project**, from the window or the `harness` command. A project made before the folder existed starts it the first time it is mapped, asked or its Wiki opened.
- **A page is one file**, written before its row in the index. A page over a megabyte, or not text, is named in the Wiki's view and left as it is.
- **Changes made outside the app are read back** when the Wiki is opened, and before each map and each run. No folder is watched (`assumption`). A file added or changed is indexed; a page whose file was removed leaves the index; a page the index holds and the folder lacks is written out.
- **The folder never fails the work.** A page whose file cannot be written stays in the index and is written out once it can be. A folder that is not there, as on a disk not plugged in, is never read as every page removed.
- **Only pages are files.** A chapter's text, the evidence and the notes typed beside a page stay in the project's file.

## Who owns a file

- **A page the app writes** carries front matter: its title, its description, who wrote it, what it was written from and when, and a **seal**, a SHA-256 of all that and its text. While the seal holds, the file is the app's own, and a map may write it again. Its front matter opens with a line saying the app wrote it.
- **Any other file is the person's**: a page they wrote, or one of the app's they changed (its seal no longer holds). It is indexed as it stands, titled from its front matter or its first heading, and never removed.
- **The folder is the project's, taken over.** At a path a map or a run writes, such as `index.md` or `overview.md`, the run's page takes the place of the person's. A copy of theirs is kept first under `Backups/wiki` in the Working Folder, and the Wiki's view names the page and the copy. If the copy cannot be kept, the run's page is held back and theirs stays. A page at any other path is theirs alone.
- **A `Backups` folder is never a page**: never indexed, listed or mapped.
- **Notes beside a page**: the person can add a typed note to any page (confirm, dispute, explain, exclude or note). Notes are kept apart from the page, so a rewrite cannot lose them.

## What a map writes

**The fast map** (ADR 0153, arc F1, the default on the code's `fast_prep` branch) writes the living Wiki by code
alone, every line a document's own words or a link to it: `overview.md`, the folder at a glance, its topics, people
and organisations, and where System One says the decisions, actions and problems are; `themes/<topic>.md`, the
documents of a topic grouped by meaning; `entities/<name>.md`, each person or organisation named in two
documents or on an email's headers; `timeline.md`, every dated sentence in date order; and
`documents/<id>/card.md`, each document's card. What a question's reading in depth finds is written back to the
card, the people and the topics it names, and the overview (S480).

**The deep map**, parked behind the `deep-map` lever, writes the pages below. Facts on a page come from the graph's rows, never from a model's reply. Where a page has an overview, the chat model writes it from the page's facts.

| Path | Page | Holds |
|---|---|---|
| `overview.md` | The front page | The project's key things, latest events, what led to what, figures, themes, sources, and what is worth checking |
| `index.md` | The index | What a run loads first ([below](#how-a-run-reads-the-wiki)) |
| `entities/` | A page per thing | For the best-connected things (at least three links, up to 20 pages): what happened in date order, how it connects and why, its figures, quotes and sources |
| `themes/` | A page per theme | What the facts fall under |
| `timeline.md`, `figures.md` | The timeline, the figures | Every dated event; every amount |
| `documents/<id>/source.md` | A document's source page | What the file is and says, with its summary, each sentence showing the passage it rests on |
| `documents/<id>/extraction.md` | A document's extraction page | What the map wrote to the graph from it, and what it dropped, with why |
| `chapters/` | A digest per chapter | What a chapter of the graph holds, in a few sentences ([Causal graph](Causal-Graph#chapters)) |
| `research/`, `answers/`, `outputs/` | A run's pages | A research run's plan, searches and pages read; answers; the files the agent wrote, with their claims and sources |
| `harness/` | The harness's own pages | How the harness worked here ([below](#the-harnesss-own-pages)) |

- **Overviews cite what they were shown.** The chat model writes three to six sentences from the page's facts and up to 24 passages, each under a handle. A citation of a passage it was not shown is dropped and counted.
- **A page at a time** (ADR 0116). A document's two pages are written as soon as it is read, and written again once the graph stops changing. Then the chapters' digests, the pages that need no model, the pages with overviews, the front page and, last, the index. The map tells the window its plan of pages first, and then each page as it is written.
- **Asked again only when needed.** An overview is asked for again only when its page's facts change; a digest only when its chapter's text does.
- **A failed overview** leaves the page with its facts, saying why the overview is missing, and the page is listed as worth checking. A stopped map writes the rest of its pages with their facts in the same way.
- **On demand**: `harness wiki <project>` writes the Wiki again from the graph.
- **Reference pages** are rendered from each module switched on: what its kinds, links and document types mean.

## The harness's own pages

`harness/index.md` is the harness's record of how it worked in this project: runs by kind and how they ended, what each tool looked up, names that did not resolve, and the claims the verifier dropped. It is written from rows alone.

- **It is for the person, never for a run.** No run is shown it, through the Wiki tool or from a project that draws on this one, and the index does not list it. So what a run dropped never comes back to a model as orientation.
- **It is searched apart** (S394). Its text sits in a search table of its own, so a page that grows with every run never changes how a run's search ranks the other pages.

## How a run reads the Wiki

- **Pulled, never pushed whole.** A run reads through the Wiki tool: the index, the page list, one page, or a search ranked by full text, best match first.
- **The index rides into the plan's prompt**, cut at 4,000 characters, until there is a plan. It is built from rows, so the same rows give the same bytes: the brief, what the whole project says (from the folder summaries), how many documents were read, read in part, not read or missing, the size of the graph, the latest runs, what was not read or never extracted, failed runs, the chapters and the pages. It says plainly what is missing, so a run stops looking instead of inventing.
- **The person's own pages that bear on the task** go into every step's prompt as a manual, never a source. Search finds up to six of the person's pages by the task's words, and System One says which bear on it. With no System One, the first two are given, and that is said. They go in within 6,000 characters (`assumption`s).
- **Every run records its orientation**: what it was made of, or why it had none.

## It orients; it never grounds

- **A claim of a checked kind cites a passage of a source**, never a page the app wrote ([Cited answers](Cited-Answers)). The prompt says a page is a map and a manual, not a source: no count, name or finding is stated from it unless the evidence carries it.
- **The index says so in its own first lines.**

### The person's own pages are documents

A page the person wrote in the Wiki's folder is evidence (ADR 0123).

- **A map reads it** with the Working Folder's other files, under its path in `wiki`, and a claim can cite a passage of it as it cites any document. The map passes over the app's own pages and reads the person's.
- **What counts as the person's**: a file with no seal that holds, at a path none of the app's writers owns.
- **What is never evidence**: any page carrying the app's seal; any file at a path the app writes (the index, the front page, the timeline, the figures, chapters, documents' pages, things, themes, answers, research, the harness's pages), even one the person changed; and a page the app made in the folder on the person's yes, until the person has edited it.
- **A folder named `wiki` deeper down**, or in another of the project's folders, is read as any other folder.

## Staleness

A page records what it was written from, so a later read can tell whether that has changed. A stale page is still served, marked "out of date" with why.

| Page written from | Out of date when |
|---|---|
| The graph (front page, things, themes, timeline, figures) | The graph has changed since |
| One document (its source and extraction pages) | That document, or what it alone gives the graph, has changed, or it has left the project. Another document reading the same link leaves the page current |
| One chapter (its digest) | The chapter's text has changed, or the chapter is gone |
| The index | The project's documents, graph or pages have changed |
| A run's own record, or the person's page | Never, by rows |

While a map runs, no page is called out of date; one the map leaves out of date is marked again when it ends.

## Drawing on another project

A project can draw on the person's other projects, already mapped, and read them live: never copied, never mapped again, and one level deep (ADR 0083).

- **Each project drawn on puts its Wiki before the run**: its index, up to 4,000 characters, joins the orientation, so the plan knows what it holds; and up to two of its Wiki pages join the starting material, beside its things and best passages. What it adds takes at most a quarter of the starting material. No model is called for it.
- **Its harness pages are never shown**, as in its own project.
- **Nothing is written into a project drawn on.** The run's pages belong to the asking project.
- **Everything from another project names it**, to the model and to the person.
- **A Private project drawn on makes the run Private** ([Privacy and security](Privacy-and-Security)).

## The Wiki view

The window shows the Wiki as a tree beside the page being read, each with its own scroll, and a search above both; in a narrow window the page takes the tree's place (S438). The tree has the project's pages with the front page first, then Reference by module. Its folders open and close: a page in the folder beside a page is listed under that page, a document's pages stand in the document's own folder, and a folder of more than twelve starts closed (S439). A page opens from a cited document, a step or a thing in the graph. The person writes a new page there in plain Markdown, a file at the top of the folder named from its title, and edits their own pages. While a map writes the Wiki the tree grows page by page. [Window and screens](Window-and-Screens) shows it.

## Built and not built

- **Built**: every page under [What a map writes](#what-a-map-writes); the Wiki as a folder, read back when changed outside the app; the person's pages as documents; the harness's pages kept apart; the index in the plan's prompt; the person's pages as a manual; staleness; typed notes; the Wiki view; drawing on another project's Wiki.
- **Not built**: know-how pages kept by the app (house style, how a kind of work is done, boilerplate, terms) in the person's file for every project; the agent writing such a page when asked or as it learns, with its review; pages a skill names put before the model; "What it drew on" under every result.
- **`assumption`**: whether the index in the prompt helps has not been measured, so it stays on.
