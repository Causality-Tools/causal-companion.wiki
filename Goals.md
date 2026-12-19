What Causal Companion is for, what it is not for, and the constraints every other page answers to. What is
built today is on [How it works](How-It-Works); what is proposed and parked is on the [Backlog](Backlog).

## The aim

**Near frontier levels of intelligence and speed with sovereign AI** (ADR 0144). Every goal, rule and
constraint below serves it.

- **Intelligence.** On a person's real office work, a result near the one a frontier hosted model would give
  with the same files: it understands the material, reasons across it and writes well.
- **Speed.** A folder is useful soon after it is opened, and an answer comes quickly enough to work with, turn
  after turn.
- **Sovereign.** Open-weights models only, on hardware the person controls. Their documents go to no hosted
  model, and whatever leaves goes through one gateway, logged (ADR 0043).
- **The harness closes the distance.** An open-weights model alone is behind a frontier one. Code, a decision
  model, a causal graph and a Wiki around it make up the difference
  ([how](How-It-Works#how-it-reaches-for-the-aim)).
- **Every other rule is a means.** System One first is how it is quick. The graph and the Wiki are how a
  smaller model knows more. Source-checking is how an answer of fact is trusted. A rule that costs intelligence
  or speed is weighed against the aim.
- **Source-checking may be relaxed a little in its favour.** The product this one grew out of was about
  evidence-backed answers; this one puts intelligence and speed first. What is relaxed, and for which kinds of
  task, is not yet decided: until it is, [the rules by kind](#rules-bind-by-kind-of-task) stand as built.
- **How near it is has not been measured**, and how to measure it is open ([Decisions](Decisions#open-decisions)).

## In short

- **A sovereign, local harness for office work, built for [the aim](#the-aim).** It does on the person's own
  hardware what hosted desktop agents do in the cloud: it works with local folders and files, on local
  open-weights models only (ADR 0100, ADR 0043).
- **Office work, not coding.** Documents, spreadsheets, presentations, PDFs, files and folders, and the web for
  research. Coding is parked behind a feature left off (ADR 0102).
- **One person's desktop.** Whoever is logged in to the computer is the user. There is no sign-in of the app's
  own, no roles and no admins; the computer's login and keychain guard the data (ADR 0078).
- **Its own intelligence makes up for a smaller model.** A causal graph holds what the person's material says
  and how it connects; a Wiki holds what is known and how their work is done (ADR 0105).
- **Each step at the lowest tier that can do it**: code, then System One, then the chat model (ADR 0125,
  [System One first](System-One-First)).
- **The open document is the flagship.** The file being worked on sits at the centre of the window, and the
  Companion works on it with the person (ADR 0103).
- **Source-checked answers are one strength, not the centre.** They bind the kinds of task that state facts
  from sources, and no other (ADR 0101, [below](#rules-bind-by-kind-of-task)).
- **All logic in Rust, in one Tauri app; macOS first; Apache-2.0** (ADR 0044, ADR 0047, ADR 0048).

## Why build it

People use hosted desktop agents for everyday office work: a report put together from updates, a spreadsheet
reconciled, a response drafted. Those agents send the work off the person's machine, and a firm with
privileged or confidential files often cannot allow that.

Open-weights models are good enough for most of this work when the harness around them is good. A local model
has a smaller context window and weaker tool use than a frontier one, so this harness does more of the work
itself, so that a person gives up as little as possible, in quality or in time, for keeping their work at home:

- **Knowledge held outside the context.** The graph holds what the material says, with a reason on every link.
  The Wiki holds what is known and how the work is done, so a small window holds what matters.
- **Tools the model fills in.** Office files are made and changed by the app's own typed tools. The model
  fills in a call; it never writes a script (ADR 0104). Word files and decks have their tools; the workbook
  and PDF tools are Proposed.
- **Quick decisions by a decision model.** System One answers every bounded question in one pass, so a map and
  an answer are quick enough to work with. The chat model is kept for open-ended work and prose.
- **Checking where it counts.** When a task states facts from sources, a verifier in code refuses any claim
  that cites something the model was not shown, and each fact is checked against its passages.
- **Learning that is measured.** A change to how the harness works is kept only when a paired run shows it helps.

## Goals

These are aims. Each page says what of its part is built.

| # | Goal | What it means | How we will know |
|---|---|---|---|
| Aim | **Near frontier intelligence and speed, sovereign** | [The aim](#the-aim): a result and a wait near those a frontier hosted agent would give, on the person's own hardware | Open, `assumption`: the same invented tasks done once by a frontier hosted model outside the app, as ADR 0120 allows for a measure, and compared for quality and time |
| G1 | **Local open weights only** | No hosted model API in any build, development included. Every model runs on hardware the person controls | No code names a hosted model vendor; with the network limited to the person's model hosts, every feature works |
| G2 | **A multi-purpose office harness** | One loop and one tool set for Word documents, workbooks, decks, PDFs, files and folders, and web research; more through skills and add-on servers. No part of the core assumes one kind of work | The same build does each proving task from the window |
| G3 | **The open document at the centre** | Any file in the Working Folder opens there, Word in the app's own editor; the Companion changes it with its tools, and every change is shown and can be undone | A person finishes a document without leaving the window |
| G4 | **Stronger through the graph and the Wiki** | What is known, and how the person works, lives in the graph and the Wiki, not only in the context window | Paired runs with and without them; each result shows what it drew on |
| G5 | **Honest about what was checked** | A checked kind's every claim cites what it was shown and is verified; an unchecked kind says "Not source-checked"; every failure is shown where the person meets it (ADR 0042) | The verifier's refusals, the label and every failure are visible in the turn |
| G6 | **It gets better with use** | The Wiki grows with what is read and how the person works; a learned change is kept only on a measured win and reverted on harm | A learned change carries its measurement; reverting is one step |
| G7 | **Safe to let it act** | Approvals, a sandbox and one egress gateway, because the harness changes files and can send data out. A backup at the agent's first change to a file, and Undo | Deleting always asks; nothing leaves except through the gateway, and the outbound log shows it |
| G8 | **One simple app** | All logic in Rust in one process; a window with no logic of its own | No Node runtime ships; the window holds view state only |
| G9 | **Open to everyone** | Apache-2.0; skills and add-on servers as the ways to extend it, with document types and data-only modules beside them ([Extending](Extending)) | Each way to extend it has a page, a template and a validator |

## Rules bind by kind of task

Every task has a kind, and the kind sets the rules that bind it (ADR 0101, [Task kinds](Task-Kinds)).

| Kind | Such as | Source-checked |
|---|---|---|
| Answer | A question about the person's files | Yes |
| Research | A brief over the files and the web | Yes |
| Fill a response | A tender's questions answered into its response document | Yes |
| Draft | A letter, report or deck written to the person's instruction | No |
| Edit | The open document or a selection rewritten, shortened or restructured | No |
| Transform | A report into a deck, quotes into a budget sheet | No |
| Organise files | Files renamed, moved, converted; a folder tidied | No |
| Chat | A plain conversation | No |

- **A checked kind keeps the whole contract**: every claim cites what the run was shown, the verifier and the
  support check run, and a failing claim is corrected once, then marked ([Cited answers](Cited-Answers)).
- **An unchecked kind says so.** Its result carries "Not source-checked". Nothing unchecked is shown as checked.
- **Every kind draws on what the project knows**, and every result shows what it drew on.
- **In doubt between a checked and an unchecked kind, the checked one is taken.**
- **A check on demand** ("Check sources" over a draft) is Proposed.

## Constraints

| Constraint | Decision | ADR |
|---|---|---|
| Purpose | A sovereign local office harness; not for coding; tenders the first example, never the product's shape | 0100, 0102 |
| Models | Local open weights only. The chat model on Ollama, SGLang or vLLM, here, across the person's network or over HTTPS; System One, a decision model on a model host, first for every bounded decision; embeddings inside the app. Built, for now, for two NVIDIA DGX Sparks ([What to run it on](Models-and-Hosts#what-to-run-it-on)) | 0043, 0045, 0064, 0125, 0138, 0139 |
| Language and shell | Rust for all logic, in a Tauri 2 app; React and TypeScript for the window, with no logic | 0044 |
| The window | Document-first: a file of the Working Folder at the centre, Word in the app's own editor; the app never drives Word or PowerPoint | 0084, 0103, 0087 |
| Office files | Made and changed by the app's own typed tools; skills are written know-how | 0104 |
| Store and sharing | SQLite, one encrypted file per project and one for the person; every project Shared unless marked Private; a project draws on the person's other projects | 0052, 0083 |
| Security boundary | One person's desktop: no sign-in, roles or admins | 0078 |
| Platforms | The app on Mac and Windows desktops, being tested on both; the Windows sandbox, keychain and package not built yet; Linux after | 0047, 0139 |
| Licence | Apache-2.0 for code and docs; each model's own licence read before it is suggested or shipped | 0048 |
| Carried rules | Entirely local with no server of its own, a core that names no domain, a reason on every link, nothing fails silently, signed approvals that fail closed | [Decisions](Decisions) |

## What the first version must prove

That a person does real office work in the window, end to end, on a local model, with a result and a wait near
those of a frontier hosted agent. Two proving grounds:

1. **A tender answered into its response document.** The tender's folder is mapped beside what the organisation
   knows; each question is answered into the response, in Word, at the centre of the window; every answer is
   source-checked, and a gap is marked where the documents do not hold what is asked.
2. **Everyday work on the open file and the folder.** A report written from a folder. A document reviewed and a
   section rewritten. A workbook built from figures in documents. A deck made from a document. A folder tidied.
   A question researched on the web. Each is done in the window, shown as it changes, and can be undone.

## Out

- **Hosted model APIs**, in any build (ADR 0043).
- **Coding**: a shell, code changes and repositories as projects are parked behind a feature left off (ADR 0102).
- **A server of the product's own, accounts and telemetry** (ADR 0001).
- **Sign-in, roles and admins** (ADR 0078).
- **Driving Word, Excel or PowerPoint.** The app opens a file in them only on the person's click (ADR 0087).
- **An editor in the app for workbooks or decks**, for now: they are to be shown as previews (Proposed) and
  changed by the agent's tools.
- **Skills that run scripts**, for now (ADR 0104).
- **A Node sidecar, or logic in the window** (ADR 0044).
- **Training or fine-tuning chat models.**
- **A marketplace for extensions** (ADR 0037).

## Open

Each is to be settled by a spike, an ADR or a story ([Decisions](Decisions), [Backlog](Backlog)):

- The crate that writes workbooks (ADR 0104).
- How a browser is operated, and what each action asks (ADR 0106).
- How a web search asks in a Shared and in a Private project.
- Extraction's pass strategy (ADR 0030).
