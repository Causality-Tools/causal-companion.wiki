Causal Companion is a private assistant for office work that runs on your own computer. Its aim is near frontier levels of intelligence and speed with sovereign AI: the result and the wait you would get from a frontier hosted model, from open-weights models on hardware you control ([Goals](Goals#the-aim)). It reads a folder of documents, spreadsheets, presentations, PDFs and email, maps what they say into a causal graph and a Wiki, and answers, drafts and edits with the sources cited. Its models are open-weights ones on model hosts you add, and a Private project's documents go only to those you mark as trusted.

This wiki describes the product as it stands, says what is built and what is proposed, and holds the backlog and the decisions the work follows.

## What it does

- **Maps a folder.** It reads each file, works out what happened, who did what and why, and keeps it as a graph of events, people, organisations and the links between them. Every link is backed by a quote. See [Reading a folder](Reading-a-Folder) and [Causal graph](Causal-Graph).
- **Writes a Wiki of the folder.** Markdown pages in the folder itself: an overview, a timeline, a page for each key person, organisation and theme. See [Project Wiki](Project-Wiki).
- **Answers and works with cited sources.** Each claim cites a passage, code checks the citations, and the facts are checked against their sources. See [Asking](Asking) and [Cited answers](Cited-Answers).
- **Works on office files.** It drafts and edits Word documents as tracked changes with comments, reads presentations, spreadsheets and PDFs, and makes and updates decks from the `harness` command. See [Office documents](Office-Documents).

## How it decides

A System One-first causal harness, supported by a generative model ([System One first](System-One-First)). Each
of the four is there for the aim: code and System One make it quick, the graph lets a smaller model know more,
and the chat model is kept for what only it can do ([the flow](How-It-Works#how-it-reaches-for-the-aim)):

1. **System Zero executes**: code, for everything rules, look-ups, permissions and checks can do.
2. **System One directs**: a decision model (Decider v1.3, 27B) selects, ranks, classifies, judges evidence and
   chooses the agent's next step.
3. **The causal graph remembers**: evidence, causal assertions, entities and open gaps, kept outside the prompts.
4. **System Two invents**: the chat model (Qwen 4 in the team's setup), called as a specialist for genuinely new
   reasoning, missing categories, complex plans and prose, then handing control back.

## Status

Causal Companion is in development: the code is public and built from source, it is being tested on Mac and Windows, and there is no installer yet.

- **What works now**: a folder is mapped with System One finding the causes by itself, and who, when and where. A cause it is unsure of waits in the window for your yes or no. Questions are answered with cited sources, and Word files edited as tracked changes.
- **What you need**: a Mac or Windows desktop for the app, and two NVIDIA DGX Sparks for the models, one each ([What to run it on](Models-and-Hosts#what-to-run-it-on)). On Windows the sandbox and the keychain are not built yet.
- **What comes next**: the rest of [the inversion](The-Inversion), which puts System One in charge of answering and checking as it now is of mapping.
- **What it has not been tested on**: real folders, long documents, and causes joined across many documents.

It is built for one person's desktop: there are no accounts, roles or servers of its own to run ([Privacy and security](Privacy-and-Security)).

## Start here

- New to it: [Goals](Goals), [How it works](How-It-Works), [Glossary](Glossary).
- How it uses its models: [System One first](System-One-First), [The inversion](The-Inversion), [Models and hosts](Models-and-Hosts).
- Building it: [Architecture](Architecture), [How we work](How-We-Work), [Backlog](Backlog), [Decisions](Decisions).
