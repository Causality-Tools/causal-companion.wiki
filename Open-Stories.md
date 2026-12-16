Every backlog story that is Proposed or Active, grouped by epic in backlog order, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. This page holds E01 to E08; [Open Stories 2](Open-Stories-2) holds E09 to E14 [Open Stories 3](Open-Stories-3) holds E15 to E26 and [Open Stories 4](Open-Stories-4) holds E28.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the epics and what built stories still owe are on [Backlog](Backlog); open decisions a story cites, such as O9, are on [Decisions](Decisions#open-decisions).

## E01 Foundations

### S272 · The look line sets the window's size
**MoSCoW-Could** · Needs: S236 · Proposed

As Claude looking at the window, I want to set its size from the look line, so that a look at 1100 px is of a real window that wide.

**Acceptance criteria**
- [ ] `look.mjs size <width> <height>` resizes the development window and prints the size it came to; only the scratch window's look line can.
- [ ] Failure states: a size under the window's least is refused in words, and the window keeps its size.

### S289 · `chrono`, flagged unmaintained, is replaced or its exception confirmed by 17 March 2027
**MoSCoW-Must** · Needs: S001 · Active: the product owner confirmed the exception on 16 December 2026, with a new date of 17 March 2027. Left: what replacing each crate would cost, and the look at that date.

As the product owner, I want an alternative to `chrono` or a fix found within 30 days, so that an unmaintained crate is not left in the build behind an exception nobody looks at again.

**Acceptance criteria**
- [ ] By 17 March 2027 one of these is true, and the supply-chain notes say which: `chrono` is out of `Cargo.lock`; it is maintained again and the advisory withdrawn; or the product owner has confirmed the exception with a new date.
- [ ] For each of the two crates that bring it in: whether a newer version drops `chrono` (neither does: `oxidize-pdf` 5.7.0 and `ts_control` 0.7.1 both need it), whether a feature of ours turns it off, and what replacing the crate would cost, written down for the product owner.
- [ ] `deny.toml` ignores RUSTSEC-2026-0543 only while this story is open: closing it removes the line or restates its reason.
- [ ] Failure state: if no alternative is found, the story says so and the decision goes to the product owner; the line is never left as it is past the date.

## E02 Model hosts

### S015 · Pull a model with consent
**MoSCoW-Should** · Needs: S010 · Active

As a person, I want a model's size and licence before I pull it, so that I choose what I download.

**Acceptance criteria**
- [ ] Before a pull: name, size, licence and whether the host has the memory.
- [ ] Progress streams into the window; a stopped pull resumes where it left off.
- [x] A licence limiting use is stated before the yes.

### S129 · Spike S7: Tailscale inside the app
**MoSCoW-Should** · spike, two slices · `assumption` · Active

As the product owner, I want to know if Tailscale's Rust library (`tailscale-rs`, crate `tailscale` 0.6, a preview) carries model calls, so that the app's own connection is chosen on evidence.

**Acceptance criteria**
- [x] Behind a cargo feature `tailnet` on `egress`, it builds and passes `cargo deny`; new crates for `cargo vet`, native code or `build.rs`, and environment variables noted.
- [x] From source: whether its TCP stream works with hyper, its node keys can live in the encrypted person store, and what happens offline.
- [ ] Live, Mac's Tailscale app quit: sign-in by link and phone QR code, chat host found by tailnet name, its version read, one call streamed, first-token time and tokens a second beside the same call via the installed app; restart reuses keys.
- [x] Written as ADR 0068: joining from the app is built behind a switch; if the live check fails, the installed Tailscale app alone stands.

### S131 · Add a host by its tailnet name
**MoSCoW-Should** · Needs: S130 · Active

As a person, I want to add a host by its tailnet name, so that I never look up a numeric address.

**Acceptance criteria**
- [x] `harness host add <name>:<port>` and the Model hosts tab take a tailnet name, reached via the installed Tailscale app if possible, else the app's own connection.
- [x] The name is shown and kept; its address is found anew each start.
- [ ] Failure: a name neither route finds says join from the app or start Tailscale.

### S231 · A guided first model at first run
**MoSCoW-Must** · `assumption` · Needs: S010, S012, S015, S018 · Proposed

As a new person, I want a first model set up, so that I get an answer without knowing what a host is.

**Acceptance criteria**
- [ ] With no host saved, First run looks at Ollama's usual address only (`assumption`), adding and measuring a server found on a yes (S010, adding an Ollama host).
- [ ] With no measured model fit to plan and answer, it suggests one fitting this computer's memory from a short in-app list (`assumption`), pulled on a yes, size and licence shown (S015, a pull with consent).
- [ ] It then offers `pplx-decider-flash` for System One alike, and the embedding model (S018, an in-app model downloaded with consent). A skipped step can be finished in Settings.
- [ ] It ends on one short call answered, or says what is missing.
- [ ] Failures, each with a next step: no server ("No model server is running on this computer", naming Ollama's official package, taking an address; the app installs nothing); no listed model fits; a pull or download fails or stops; a model fails measuring.

### S232 · Pictures sent to a model
**MoSCoW-Could** · `assumption` · Needs: S011, S012, S013, S123 · Proposed

As a person, I want pictures shown to a seeing model, so that work does not rest on text alone.

**Acceptance criteria**
- [ ] The `models` crate sends pictures with a call's text to Ollama, SGLang or vLLM via the egress gateway, counted in the outbound log (tests on stubs).
- [ ] The probe measures vision on fixed pictures of known content, shown with other measurements; a model not measured to see gets none (test).
- [ ] A slide, scan or page image goes only to a seeing model on a host allowed for the material (Private: only this computer or a host trusted for it) (test), when asked, for the file named (`assumption`).
- [ ] Failures, in plain words: no model sees, so the step names what would fit and goes on from text, saying so; a too-large picture is said, not sent; a failed vision measure is kept and said, the model not routed.

### S282 · A model call that sends nothing is stopped sooner
**MoSCoW-Should** · `assumption` · Needs: S014 · Proposed

As a person, I want a quiet call stopped and retried, so that I wait about a minute, not five.

**Acceptance criteria**
- [ ] A streamed call silent 60 seconds is stopped (`assumption`; today 300, before first output and between pieces); while a host says it is loading the model, the longer wait stands.
- [ ] It is retried once on the same host, then another fit for the role; the step says which.
- [ ] Timed on three asks before and after, as a spread.
- [ ] Failure: both tries failing ends the step, naming the host and "sent nothing for 60 seconds".

### S285 · A model that repeats itself is stopped
**MoSCoW-Could** · `assumption` · Needs: S282 · Proposed

As a person, I want a model repeating itself stopped early, so that a run wastes nothing on it.

**Acceptance criteria**
- [ ] A streamed reply's end is watched for a repeated passage, which stops the call, said on the step, retried once with less thinking.
- [ ] Before it is on by default, three runs of the three asks show it stops no list, table or run of citations.
- [ ] A harness setting switches it off.
- [ ] Failure: a call stopped twice this way ends its step, saying the model repeated itself.

## E04 Evaluation

### S094 · Research answer keys from a real folder
**MoSCoW-Must** · Needs: S092 · Active

As the product owner, I want research keys built from a real folder of my own, so that the harness is measured on the work it is for.

**Acceptance criteria**
- [ ] At least 20 research questions over a real folder kept outside the repositories, each with key items, required sources and at least one false premise across the set.
- [x] The set lives outside the repo; the eval names it and never prints its content to a committed file.

### S095 · Document answer keys
**MoSCoW-Must** · Needs: S092, S086 · Active

As the product owner, I want keys for drafting and updating real Word and PowerPoint files, so that v1's second proving ground is measured too.

**Acceptance criteria**
- [ ] At least 10 tasks over a private folder of contracts and requests for proposals: draft a section, update a clause as tracked changes, build a deck in a template.
- [ ] Each is scored on required items, anchored citations, no unsupported claim, and the file opening with no repair prompt.
- [ ] The first key is built from a private folder of past work, kept outside the repositories: each requirement in its documents is a key line, scored on being answered, within its limit, cited and supported. A response written at the time is an example, not a gold standard.

### S096 · Public sample keys and coding tasks
**MoSCoW-Should** · Needs: S092 · Active

As an open-source contributor, I want sample folders and keys I can run myself, so that I can show a change helps without private data.

**Acceptance criteria**
- [x] Invented research and document sets, and at least five coding tasks (a small repository, a failing test, a task), live in the repo.
- [ ] Each runs end to end with `harness eval` on a model from the probe's list.

### S097 · Levers on and off
**MoSCoW-Should** · Needs: S093 · Active

As the product owner, I want each lever measured on and off, so that every default rests on a measurement.

**Acceptance criteria**
- [ ] Orientation, investigation after parts, chapters and digests, lessons, seed skills, each System One use, and structured outputs against native tool calls can each be paired on and off.
- [ ] Each lever's default and its measurement are written on the page that owns it.

### S233 · The unchecked kinds evaluated: the file changed as asked, and nothing else
**MoSCoW-Should** · `assumption` · Needs: S092, S095, S182 · Proposed

As the product owner, I want a draft, an edit, a transformation and a tidy-up scored on whether the file or folder changed as asked and nothing else did, so that work with no claims to check is measured too.

**Acceptance criteria**
- [ ] A key for an unchecked task names the file or folder it works on, what must be true afterwards and what must stay as it was. `harness eval` copies it before the run and compares after: each condition met or not, and any change outside the task listed (a test: a planted change is listed).
- [ ] Each file the run wrote is reopened in the core and read whole, as a document task's is (S095, the document answer keys).
- [ ] Each run reports conditions met, changes outside the task and files opening cleanly; three asks give each as a spread, and `--noise` and `--pairs` read them like the other measures (test).
- [ ] A public sample for each of Draft, Edit, Transform and Organise files lives in `samples/`, and a test loads each. What the person kept is measured in use, not here (S234, learning from unchecked work).
- [ ] Failures, each in plain words: a key whose file is missing, or whose condition no rule can check, is refused when loaded, naming it; a run that changed nothing meets no condition and says so; a file that does not open names its damaged part.

## E05 Agent loop

### S023 · Replay the earlier harness's recorded corpus
**MoSCoW-Must** · Needs: S022, S025 · Proposed

As the product owner, I want the Rust core proved against the earlier harness's recorded runs, so that the port keeps what was measured there.

**Acceptance criteria**
- [ ] `harness replay <dir>` reads the earlier harness's corpus files (version 1) and, for the question-answering path, asks exactly each turn's effects (compared as JSON) and reaches exactly each file's outcome.
- [ ] All 30 files of the first corpus pass, or each that cannot is listed with the deliberate difference and a register line saying why.
- [ ] The replay joins the gate.

### S188 · The harness tree's texts reach a prompt, and the wins recorded before they did are cleared
**MoSCoW-Must** · `assumption` · Needs: S030, S102 · Proposed

As a person, I want the harness's own texts to change what a model is asked, so that a skill does something and an improvement that wins is real.

**Acceptance criteria**
- [ ] A run's prompts carry its assembled tree's texts after the pinned core, in the prompt order: the approach, checks and tool guidance always on; a role's text on that role's calls; each skill's name and description before the plan, and its text when used; a recipe's steps bound from the plan (test: editing each changes its prompts and the recorded hash).
- [ ] With no text in the tree, every request is byte for byte what the pinned core alone sends today, and no tree text comes before the pinned core or changes it (test).
- [ ] An improve pass's candidate that edits a text is asked different prompts from the first run and makes its own model calls, never replaying its saved replies (test).
- [ ] The first start of the build sending the texts sets aside, never deletes, each adopted version and promotion made while no text reached a prompt: each counts for nothing and is listed on Memory as cleared, with why (test). Treating them as a win gone back from is the `assumption`.
- [ ] Failures: a learned or adopted layer the validator refuses is left out whole, and the run's first step says so; a recipe step that cannot be bound is skipped, and the prompt says so; a prompt pushed past its model's context is fitted as in S122 (every prompt fits the model's context), saying what was set aside.

Open decision: [O9](Decisions#open-decisions), how a lesson relates to a Wiki know-how page, to be decided before learning's texts first reach a prompt.

### S257 · The person is asked which thing a name means
**MoSCoW-Should** · `assumption` · Needs: S256 · Proposed

As a person asking, I want to be asked which thing I mean when a name in my question means several, so that the answer is about the right one.

**Acceptance criteria**
- [ ] When a name in the person's question means several things in the map, the turn asks inline, offering each with what it is, and "All of them".
- [ ] It asks once a turn, and never about a name the plan made up itself; those follow S256.
- [ ] Failure states: with nobody there, or the question closed unanswered, every match is looked up and the turn says so.

### S259 · A step's line never names a tool or a handle
**MoSCoW-Should** · Needs: S251 · Proposed

As a person watching a run, I want every step line in words I would use, so that I can follow it without knowing a tool's name.

**Acceptance criteria**
- [ ] A step that waits for a yes says what it will do ("Asking before searching the web"), never a tool's name.
- [ ] A lookup left out because it cannot run says so in words, naming no tool or handle.
- [ ] A document is named as in the folder and a Wiki page by its title, never by a path the person does not have; link kinds are in words.
- [ ] With two names in doubt in one lookup, the line names both and counts the pairs looked at and passed over.
- [ ] Failure states: a call with no words of its own reads "Looked something up", the call behind Details.

### S262 · A lookup is made once in a run
**MoSCoW-Should** · Needs: S238 · Proposed

As a person waiting, I want nothing looked up twice, so that the step list is short and no time goes on what it has.

**Acceptance criteria**
- [ ] A lookup a plan names twice runs once and shows once.
- [ ] A document given whole with the question is not read again by a lookup; the plan is told which it already has.
- [ ] Failure states: a lookup left out as a repeat is counted in the step's Details, never shown as failed.

### S263 · A second writing says why
**MoSCoW-Should** · Needs: S240 · Proposed

As a person watching a run, I want a second "Writing the answer" to say why, so that I know whether it looked further, repaired its sources or was cut short.

**Acceptance criteria**
- [ ] Why a draft wrote twice with no look between is found and recorded on this line.
- [ ] Each cause of a further writing has its own words on the step: a further pass, a repair of sources, a reply cut short (a test for each).
- [ ] Failure states: a cause the run does not know reads "Writing again", never nothing.

## E06 Safe to act

### S063 · Spike S5: the macOS sandbox
**MoSCoW-Must** · spike, 3 days · Needs: S001 · Active

As the product owner, I want proof that the sandbox holds before any untrusted code runs, so that an add-on or a command cannot reach what it must not.

**Acceptance criteria**
- [ ] For each sandbox policy, a test child that tries to read the home folder, read the data folder, write outside its scratch folder, open a socket directly, reach an undeclared host through the proxy, or overrun its time is refused every time.
- [ ] Every refusal is logged.
- [x] The profile is applied without the deprecated `sandbox-exec` command.
- [x] On a fail, the fallback is taken: add-ons and project commands stay off, said on screen.

## E07 Ingest and the causal graph

### S040 · Spike S6: parsers at scale
**MoSCoW-Must** · spike, 2 days · Needs: S001 · Proposed

As the product owner, I want the parsers proved on real files, so that citations land exactly.

**Acceptance criteria**
- [ ] On a real folder's mixed formats, each candidate parser for each format is scored on text accuracy against a hand-read sample, spans located exactly by offset, and files a minute.
- [ ] `kreuzberg` is scored as a single alternative.
- [ ] The choice per format is written on [Reading a Folder](Reading-a-Folder), each licence checked against Apache-2.0.

### S042 · Parse in the parser worker, with caps
**MoSCoW-Must** · Needs: S040, S041 · Active

As a person, I want my files read safely, so that a malicious file reaches neither my machine nor the network.

**Acceptance criteria**
- [ ] Every parser runs in the sandboxed parser worker with no network (test: a parser that connects is refused).
- [x] Caps of 200 pages, 1,000,000 characters, 4,000 chunks and a time limit hold; a cap reached is noted on the source page.
- [x] A parser crash marks the file "couldn't open" with the reason; the next file is parsed.

### S048 · Shared projects feed the person-wide graph
**MoSCoW-Should** · Needs: S045, S020 · Active

As a person, I want what shared projects know of one company or person joined, so that I research it once.

**Acceptance criteria**
- [ ] Sharing a project adds its entities, edges and evidence to the person-wide graph, the project as provenance; unsharing removes them, and claims citing them show their source gone.
- [ ] A same-entity match above the calibrated line is joined by `SAME_AS`, its probability in the reason; an unsure one is listed for the person.
- [x] An undone merge is not proposed again.
- [x] A Private project contributes no fact (test).

### S267 · One event told two ways is one thing in the map
**MoSCoW-Should** · `assumption` · Needs: S142 · Proposed

As a person asking about an event, I want the map to hold it once however it is worded, so that a lookup by name finds one thing.

**Acceptance criteria**
- [ ] Measured first on the sample folder: the pairs of events left unjoined that share a date and their links, the count kept here.
- [ ] Such a pair is joined by rule when mapping (`assumption`); one differing in date or links is left to the person.
- [ ] Failure states: a rule-made join is listed among the things worth checking, and can be undone there.

### S281 · A document the Companion wrote is read as a source only when the person says so
**MoSCoW-Should** · `assumption` · Needs: S275, S168 · Proposed

As a person, I want the Companion's writing apart from my sources until I say otherwise, so that no answer rests on it unknown.

**Acceptance criteria**
- [ ] The project pane lists a document the Companion wrote as its own, apart from the sources, and not read as one.
- [ ] Each has a switch, "Read as a source": on, the next map reads it; off, it leaves the evidence again.
- [ ] Its citation says it is the Companion's and names its sources; a claim resting only on it is marked so, in the answer and under "How this answer was made".
- [ ] A document written from one names that one's sources among its own (`assumption`).
- [ ] Failure states: one the person has since edited is theirs, read as any other, and the pane says so.

Not in this story: a summary standing in for its documents, read first with them behind it; an `assumption` to judge once this is in use.

## E08 Cited answers

### S260 · The counts under a result agree with what is shown
**MoSCoW-Should** · Needs: S249, S250 · Proposed

As a person reading a result, I want every count beside it to agree with what I can see, so that no line makes me doubt the others.

**Acceptance criteria**
- [ ] The verifier's step gives the headline's count, never "N of N backed" above an answer with claims marked.
- [ ] Under an unchecked result, Checks does not count the routing line as a check passed.
- [ ] "What it read" lists a document once: read in full, or searched only.
- [ ] A count of one reads as one in the map's unfinished line ("of the 1 document, 1 is not yet extracted").
- [ ] The gaps "marked with comments" in a draft are the gaps the chat lists, in number and in words.
- [ ] Failure states: a count that cannot be had is left out, never guessed.

### S261 · A caveat is in the person's words
**MoSCoW-Should** · `assumption` · Needs: S249 · Proposed

As a person reading an answer's caveats, I want each to say what is missing in words about my documents, so that I do not have to know how the app looked.

**Acceptance criteria**
- [ ] The writer's prompt asks for what is missing or uncertain, and forbids a tool's name, a link kind and the plan's part numbers in a caveat (the pinned core's hash moves).
- [ ] The caveat the run itself adds for a part answered only in part reads as one sentence, with no "Part 1 of the question" and no doubled full stop (test).
- [ ] Failure states: judged on the three asks, as a spread; a caveat that still names a tool is counted there.

### S271 · A claim that the documents do not say something is checked as an absence
**MoSCoW-Should** · `assumption` · Needs: S240, S249 · Proposed

As a person asking about something my folder does not hold, I want "no document mentions it" treated as an answer, so that a true absence does not read as a failed check.

**Acceptance criteria**
- [ ] A claim of absence, made after the further pass has looked, is told apart from a claim of fact when the support check runs (a System One decision considered first).
- [ ] It is shown as "not found in the documents read", naming what was searched, and the headline counts it apart from claims marked as not stated.
- [ ] An absence claimed with no look behind it is still marked (ADR 0089).
- [ ] Failure states: a claim the check cannot tell either way is marked as now.

### S283 · A running step shows it is alive
**MoSCoW-Should** · Needs: S276 · Proposed

As a person waiting on a run, I want its running step to show time passing and words arriving, so that slow and stuck look different.

**Acceptance criteria**
- [ ] While a step calls a model, its line shows how long it has run and the words written so far, as they arrive: "Writing the answer · 1 min 12 s · 430 words".
- [ ] A step with nothing new for 20 seconds (`assumption`) says "waiting for the model".
- [ ] The fact-by-fact check counts its claims as it goes: "12 of 32 claims checked". A map's finishing names the step it is in.
- [ ] Failure states: a reply that came from the saved replies shows no count, only that it was saved.

### S284 · "Answer now" while claims are being checked
**MoSCoW-Should** · `assumption` · Needs: S276, S038 · Proposed

As a person who has waited long enough, I want the answer now with what has been checked so far, so that I choose between waiting and reading.

**Acceptance criteria**
- [ ] While the fact-by-fact check runs, the turn offers "Answer now". The answer is delivered at once: the claims checked so far as checked, the rest marked "not yet checked", and the headline "12 of 32 claims checked".
- [ ] "Check the rest" on that answer checks the others without asking the question again.
- [ ] An answer delivered this way is never called source-checked in full, in the chat or once put into a document.
- [ ] While the run is still looking things up, "Answer now" writes from what it has found so far (`assumption`; a second step).
- [ ] Failure states: pressed before any claim is checked, the answer is delivered as not source-checked, saying so.
