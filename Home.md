Causal Companion is a private assistant for office work that runs on your own computer. It reads a folder of documents, spreadsheets, presentations, PDFs and email, maps what they say into a causal graph and a Wiki, and answers, drafts and edits with the sources cited. Its models are open-weights ones, on this computer or on model hosts you add, and a project's documents go only to hosts you trust with them.

This wiki describes the product as it stands, says what is built and what is proposed, and holds the backlog and the decisions the work follows.

## What it does

- **Maps a folder.** It reads each file, works out what happened, who did what and why, and keeps it as a graph of events, people, organisations and the links between them. Every link is backed by a quote. See [Reading a folder](Reading-a-Folder) and [Causal graph](Causal-Graph).
- **Writes a Wiki of the folder.** Markdown pages in the folder itself: an overview, a timeline, a page for each key person, organisation and theme. See [Project Wiki](Project-Wiki).
- **Answers and works with cited sources.** Each claim cites a passage, code checks the citations, and the facts are checked against their sources. See [Asking](Asking) and [Cited answers](Cited-Answers).
- **Works on office files.** It drafts and edits Word documents as tracked changes with comments, reads presentations, spreadsheets and PDFs, and makes and updates decks from the `harness` command. See [Office documents](Office-Documents).

## How it decides

Every step goes to the lowest tier that can do it ([System One first](System-One-First)):

1. **Code**, when the answer follows from rules.
2. **System One**, a decision model (Decider v1.3, 27B), for every bounded decision: yes or no, a probability, a label, a choice among listed items.
3. **The chat model** (Qwen 4 in the team's setup), only for generative work and complex thinking: writing, summarising, extracting, planning.

## Status

Causal Companion is in development and not yet released. It is built for one person's desktop: there are no accounts, roles or servers to run ([Privacy and security](Privacy-and-Security)).

## Start here

- New to it: [Goals](Goals), [How it works](How-It-Works), [Glossary](Glossary).
- How it uses its models: [System One first](System-One-First), [Models and hosts](Models-and-Hosts).
- Building it: [Architecture](Architecture), [How we work](How-We-Work), [Backlog](Backlog), [Decisions](Decisions).
