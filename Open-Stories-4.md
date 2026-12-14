Every backlog story that is Proposed or Active in E28, the inversion, with its user story and its acceptance criteria as written. A ticked criterion is met; an unticked one is still to do. [Open Stories](Open-Stories) holds E01 to E08, [Open Stories 2](Open-Stories-2) E09 to E14 and [Open Stories 3](Open-Stories-3) E15 to E26.

Each story gives its MoSCoW tag, `assumption` where it rests on a guess not yet validated, the stories it needs, and its state. How the backlog works, the arcs and what built stories still owe are on [Backlog](Backlog); the inversion's order of work and its tests F01 to F20 are on [The inversion](The-Inversion).

## E28 The inversion

### Arc I1 · Trace, check and ledger

### S398 · Every model call records its role, purpose and reason
**MoSCoW-Must** · Needs: none · State: Proposed

As the product owner, I want every model call of a map or an ask recorded with its tier, its role, its purpose and, for a chat call, why it went to the chat model, answered from the cache or not, so that I can see which tier did each step and a test can assert the path.

**Acceptance criteria**
- [ ] Every chat call and every System One call adds one entry to the trace of the command that made it, whether the cache or the host answered: the tier, the role, the purpose, where the answer came from (the cache, the host, or a failure), and for a chat call the standing reason it goes to the chat model.
- [ ] A chat call's purpose comes from one fixed list, and every place that builds a chat request names one: a request without one does not compile. A System One call's purpose is the step it is asked for, as the cache already keys it.
- [ ] A call made by a client that does not use the cache is traced too.
- [ ] `--trace` prints the trace after an ask or a map, and `--json` carries it as lines.
- [ ] A made-up marker planted in a sample file appears nowhere in the trace: no source text, prompt or key goes in it.
- [ ] Failure states: a call that fails is traced as failed, with its purpose; the trace never stops a map or an ask.

**Specified by:** [System One first](System-One-First#how-the-work-is-judged), [The inversion](The-Inversion#functional-acceptance).

### S399 · A chat model that refuses every call, and checks over the trace
**MoSCoW-Must** · Needs: S398 · State: Proposed

As the builder, I want a chat model that refuses every call and checks over the trace, so that tests F02 to F20 fail a path that calls the chat model where none should be needed.

**Acceptance criteria**
- [ ] A test can make every chat call fail as refused, and every refused call is traced with its purpose.
- [ ] Checks over the trace: no chat call at all; only the purposes allowed; one purpose before another (the evidence check before the first writer call); and more than one writer call only with a recorded reason.
- [ ] A chat call answered from the cache fails the checks as a live one does: a saved reply cannot hide a dependency, and the cache is never cleared.
- [ ] Tests run the product's normal defaults: no fast path that only tests take.
- [ ] Self-tests: a path that calls the chat model from the cache, and one that calls it live, both fail the no-chat check; a path that asks only System One passes.
- [ ] A test pins today's map of the sample folder: it calls the chat model to extract. Arc I2 turns it around.
- [ ] Failure states: a check that fails names each call it did not allow, by tier, role and purpose.

**Specified by:** [The inversion](The-Inversion#functional-acceptance).

### S400 · F01: each role's model checked on its host
**MoSCoW-Must** · Needs: none · State: Proposed

As the product owner, I want one command that checks each pinned model's identity and abilities on the hosts, so that a missing ability is seen before a map or an ask relies on it.

**Acceptance criteria**
- [ ] One command asks each decision role's model, never from the cache, for one choice, one yes or no, one score and one Locate over text with accented and non-Latin characters, whose span must come back at the right character offsets; and asks the chat model for one short generation.
- [ ] For each role it reports the host, the model, its identity (the digest or revision its host serves), the protocol, whether the key was accepted, and each ability passed or failed. No timing.
- [ ] It extends the decision probe S359 built; it does not replace it.
- [ ] Failure states, each a named line, never a silent turn to the chat model: the host cannot be reached; the key is refused; the model is not served; an ability is not served; a reply fails the decision interface's checks (an error, never a "no"); the generation comes back empty.
- [ ] Run once on the approved hosts at the arc's end. The hosts' addresses and identities stay off this wiki.

**Specified by:** [The inversion](The-Inversion#before-the-inversion) (1).

### S401 · The settings a map and a run used, shown
**MoSCoW-Must** · Needs: none · State: Proposed

As the product owner, I want each map and each ask to say the settings it actually ran with, so that the intended profile is seen to reach the real map and run.

**Acceptance criteria**
- [ ] A map's report and an ask's report name: System One first on or off; the reader's mode; the pick, the further look, routing and triage; each role's model and its fallback; whether Locate is served.
- [ ] A setting the person changed is marked as theirs; the rest are the defaults.
- [ ] A project made by an earlier version reports the same defaults as a new one, unless the person changed a setting.
- [ ] The window reads the same settings as the `harness` command, from one place.
- [ ] The reader's default is not changed here: arc I2 changes it, after the coverage tests.
- [ ] Failure states: a setting that cannot be read is named as unknown, never shown as a default.

**Specified by:** [The inversion](The-Inversion#before-the-inversion) (2).

### S402 · Permission to change a file, apart from any model's judgement
**MoSCoW-Must** · `assumption` · Needs: none · State: Proposed

As a person who names files in a task, I want a file changed with no ask only when my own words name that file and ask for it to be changed, so that no model's judgement grants a change I did not ask for.

**Acceptance criteria**
- [ ] Code gives the yes only when the task, in the person's own words, names exactly one file and ties a change to it in the same clause, with no negation (ADR 0132). System One may withhold that yes, never give it.
- [ ] Each of these ends in the approval box: read A and edit B, for A (B passes); "don't change B"; two files that share the name; "delete B"; a file named only by text inside a source.
- [ ] Approval signatures, the sandbox, backups and the hosts' trust stay as they are.
- [ ] The way that granted on System One's judgement at 0.5 is parked behind a switch left off, not removed.
- [ ] Failure states: whatever the code cannot bind asks, in the takeover, as any other change to files does.

**Specified by:** [The inversion](The-Inversion#before-the-inversion) (3), [Privacy and security](Privacy-and-Security).

### S403 · The call-site ledger
**MoSCoW-Must** · Needs: S398 · State: Proposed

As the product owner, I want every place the chat model is called listed with why it is called today and what replaces it, so that the inversion's progress is seen call by call.

**Acceptance criteria**
- [ ] A wiki page lists each chat purpose: its source symbol, today's reason, its replacement (code, System One, or a justified call to the chat model), the intended normal path, and the arc that moves it. Calls made through the planner, the extractor, the writer, the support check and fallbacks are included.
- [ ] A check anyone can run compares the purposes the code lists with the page's rows: none missing, none extra.
- [ ] The page holds symbols and reasons only: no timings, counts of recorded runs, or anything from a real folder.
- [ ] Failure states: a purpose added in code with no row fails the check, naming it.

**Specified by:** [The inversion](The-Inversion#the-order-of-work) (1).

### S404 · The README, the set-up and the `harness` help made true
**MoSCoW-Must** · Needs: S400 · State: Proposed

As a person setting up the app, I want the README, the set-up and the help to name the models and behaviour the code actually has, so that I am not set up for the wrong ones.

**Acceptance criteria**
- [ ] They name Decider v1.3 as the decision model and Flash as its fallback, the chat model, how roles are pinned, the protocols, the reader's modes, and what happens when an ability is missing.
- [ ] No claim remains that Flash is the only decision model, or that decisions are optional or in shadow.
- [ ] The help's example host name is a made-up one.
- [ ] Code comments that cite the old spec's paths point at this wiki's pages; a test finds none left.
- [ ] Every `harness` command line in the README parses.
- [ ] Failure states: a README command that no longer parses fails that test, naming the line.

**Specified by:** [The inversion](The-Inversion#before-the-inversion) (4).
