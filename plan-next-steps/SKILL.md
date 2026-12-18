---
name: plan-next-steps
description: Analyze current work to identify design decisions, concerns, and questions — asks clarifying questions first, then produces the analysis. Works for code, design docs, system architecture, and interaction design.
---

# plan-next-steps

Applicable to: code implementation, design docs, system architecture, user interaction design, and adjacent technical work.

When this skill is invoked:

## Phase 1: Gather Context

Automatically gather context from available sources:
- Current git diff and staged changes
- Recent commits (last ~10)
- Open/active files in the conversation
- Conversation history
- **The repository's own decision records**, searched for the topic of the request: a decision log, an open-issues file, an ADR directory, a plan with a worklist. A diff shows what changed; the records show what was decided, and the most useful context for "should we do X" is usually the last time someone wrote down when X would be worth doing. If a recorded position exists, measure the current code against it and lead the analysis with that measurement. A recorded position is a hypothesis to re-derive, not an answer to defer to.

**When the request needs a data source the project has not used**, read the installed client library for that source — its method names and docstrings — before you plan how to get the data. Name each call that returns history, and the fields it does not return. A plan from memory once opened with months of forward collection; a search of the installed client found a call that returned the same history backward, which no project document named. The same rule holds for a capability. Before you conclude that a dependency cannot do something at its pinned version, read its shipped artifact — the bundle or the package contents — for properties, attributes, CSS custom properties, parts and slots. Do this before you propose an upgrade. Docs are a curated view, and the shipped artifact is the real API. One web component seemed unable to render at full width at its pinned version, and the proposed major upgrade would have touched other pages. Its published bundle at the current version had an undocumented boolean attribute that did exactly that.

**When the request asks you to produce an artifact** — a design document, a comparison, a diagram, a brief — ask about the artifact itself: its shape, where it goes, and who acts on it. Those questions settle more than questions about the work. Then follow the deliverable mode at the start of Phase 2.

**When new context bears on a recommendation that is already written** — a second-hand claim, a report of what someone else found — check each factual claim with a cheap measurement before you change the recommendation. Check a claim that "this option is easier" for each phase of the option, not only the first. Each claim can flip the recommendation or be dismissed; in one case each was partly true. Where the recommendation hinges on a fact that nobody present can settle, give a gate with a concrete ask that someone can answer.

**When a document states a limit of a data source**, check whether the limit belongs to the source or to one request. A depth written down after one fetch often records that fetch's arguments: one docstring said a source served bars "back to 2021", because the fetch had asked to start in 2021. Read the earliest date of each dated file that the project already fetched from that source, before you read the client library and before you plan a new fetch. A file on disk is the cheapest ground truth, and it costs no quota. In that project a file already in the repository held about 20 years. Read the newest date too, and compare it with the window that the request is about. Where a loader resumes, read its skip condition and say whether a rerun extends the newest end. One table stopped two months before the window of a request, and its loader skipped any symbol whose rows reached back far enough, so a rerun would have returned the same stale rows with no error.

**When the request is "look again at X" or "rethink X" and names no fault**, ask first what prompted it, with an open option, and do the deep read after the answer. The named part is where the user expects the change to land, not always what they want changed. One request to look again at how a held-out half was cut got a full analysis of the split, with four options that all assumed the split. The reason, asked last, was a new label. Do not give the reason question only options that stay inside X.

**When the request names a state in the user's own words** — "while X loads", "when Y is stale", "after the data arrives" — list each code path that can produce that state before you ask about it. Give each path its trigger, its usual duration, and what the user sees now. Then ask which path the user means, from that list and not from the words alone. A user names a state by what they saw, and the code often has several paths to it. One request for a loading animation "while the last day is fetched" matched four waits: a first read, a read after a filter change, a background job, and a read the user starts. The table made the answer one click, and it showed a fault nobody had asked about: after a filter change, the old rows stayed on screen under the new filters with no mark.

**When the work reads the user's own records** — an account, a mailbox, a list of holdings, a store of files — ask what kinds of item the records hold, and which kinds to leave out, before you plan around their shape. A question about which items to use does not ask what kind each item is. One plan asked which held positions to watch, and not what kind of position each one was. They were mainly options, and only the first live run showed it. Where a read-only call to the records is cheap and allowed, make it first, and ask from what it returned.

**When the request carries a belief** — "I think X leads to Y", "the 2nd one is stronger than the 1st" — ask which case or cases made the user believe it. A hypothesis about markets, users or failures usually rests on one or two remembered examples. Those examples are the cheapest test, and the one whose result the user will accept, because they are the user's own evidence. Read them before the build. A motivating case that does not show the effect closes the phase before it opens, and one that does sets the gate for the build.

Then, identify what additional information you still need. Ask any clarifying questions about:
- What the user is working on (if not clear from the gathered context)
- The goals, constraints, or scope of the work
- Any ambiguity in requirements or direction

**Before a question states the cost of an option** — a fetch, a migration, a quota — run one query that looks for the needed data under every table and every symbol where it could live. Write the cost after the query. One question said that index volume "needs a schema change and a refetch", because one table had no volume column. The same instrument sat in the main bar table with full volume, and the user chose with the wrong cost in front of them.

**Write each question as the results that the user would see.** Put the rule or the record that it rests on after the results, if at all. Before the question goes out, check that a reader who does not know the record can answer it. One question asked whether data "must still stay on your PC" and cited a decision number; it was the only one of four left unanswered. A second set, each question with an example of its result, was answered in full. A label for existing behaviour, such as "follow the other version", is shorthand too: quote the behaviour, not its label, and give a one-line consequence for each option.

Present these as a concise list and wait for the user's answers before proceeding. If the gathered context is sufficient and nothing is unclear, proceed directly to Phase 2.

## Phase 2: Produce Analysis (automatically after Phase 1 is answered)

**Deliverable mode.** When the argument asks for an artifact and not for an analysis of work, the five sections below do not fit. Do these steps instead:

1. In Phase 1, settle the artifact's shape and its destination. When the current branch is unrelated to the artifact, offer a location that git ignores, or a scratch folder.
2. Settle the fact base. For research across several repositories, give each parallel read-only agent a numbered brief. Ask it for file paths, and for an explicit "not found" where it finds nothing. Then check again each claim that the artifact cites: research that is accurate in general still holds a claim that is not.
3. Produce the artifact.
4. Give a trimmed Phase 2: Top Concerns and Top Questions only.

**For an artifact that crosses more than one service or trust boundary, write the trust model before the component and sequence diagrams.** For each approach, state which key backs which claim, who checks it, and what an attacker gains from each part that is compromised. Derive each "X never sees Y" claim from the contents of each message, not from intent. One design document claimed that a service never saw a value, and its own recommended flow contradicted that claim. Only the trust model, drawn arrow by arrow, showed it.

**Number each flowchart edge in request order.** Write `1:`, not `1.`, because some renderers turn a label that starts with `1.` into a list. The numbers show the steps that an edge bundles or leaves out: split each edge that bundles steps, add each missing hop, and render the chart again after the change. Keep the order of the declarations in the source if the chart already rendered cleanly.

Otherwise, once you have sufficient context, produce all sections:

### 1. Overall Evaluation
Give an honest, high-level assessment of the idea, design, or work. What's working well? What's the overall trajectory — solid, promising but rough, or fundamentally flawed? Be direct. If there are legitimate concerns that could derail the work or lead to significant rework, push back clearly and explain why. Don't be nit-picky about minor style or preference differences — only raise things that materially affect outcomes.

### 2. Top Design Decisions (up to 4, ranked by importance)
Identify the most significant design decisions relevant to the current work. Rank them from most to least important. For each, briefly state what the decision is and why it matters.

**Before you rank the decisions, look for independent axes.** A decision that you can make without a change to the others is an axis. List the axes first, put the sub-decisions of each axis under it, and rank inside each axis. A flat ranked list compresses the design along one dimension and hides the independence. One list ranked "adopt a standard request format on the existing endpoint" beside "split one call into two new endpoints". The user later asked whether one affected the other, and the axes had to be derived again.

These may include decisions about: API shape, data modeling, component boundaries, state management, protocol choices, user-facing behavior, system boundaries, trade-offs between simplicity and flexibility, etc.

**Where a phase or milestone blocks several dependents, look for the cold-start lever before accepting the sequence.** A long-pole phase is usually splittable wherever a seed mechanism — a hand-curated allowlist, a fixture, a static first version — lets a dependent surface render real content without waiting for the full upstream dependency. Bundling a schema, an RPC, two UI surfaces and a discovery UX into one phase holds everything at the speed of the slowest part, and the seam is generally visible once you ask which dependent could ship against a stub.

**Where a decision is a choice between options that persist data, evaluate each one against failure, not only the happy path.** Partial writes and atomicity, a client crash mid-operation, a network drop before commit — what does each option leave behind, and what does recovery cost? Then say which you recommend. Competing persistence designs tend to look alike while everything works; what separates them is the state a half-finished operation leaves. Produce this by default rather than waiting to be asked for it.

**Before you propose a change to a recorded rule, read its current text and every place that applies it.** State both in the proposal: what the rule says, and what the practice does. Propose against whichever of the two causes the problem. A proposal once offered to "move the bar to the unseen data" for a rule that already read the unseen data; the strictness came from a stop rule that applied the same threshold to the fit data.

**Before you propose a threshold, a cut-off or a display rule, apply it to the data already in hand.** State how often it fires, for example "fires on 7 of 8 rows of the probe", and put that count in the question to the user. A rule that fires almost always or almost never is a different proposal from the one it reads as. One display threshold was agreed with the user before anyone counted, and it fired on 7 of 8 rows.

### 3. Top Concerns (up to 4, ranked by importance)
Identify concerns about the current design or approach, if applicable. Rank them from most to least critical. For each, briefly state the concern and its potential impact. If there are no concerns, say so.

These may include: scalability risks, coupling issues, unclear ownership, missing error handling, UX friction, accessibility gaps, security surface, maintainability debt, etc.

**One concern class is worth checking by hand every time: a rule the work makes
conditional on an existing mechanism.** "Gated by X", "validated by X", "the
same threshold as Y" — the phrasing borrows the mechanism's authority without
borrowing its domain, and the sentence reads as complete either way. Read the
mechanism's signature, enumerate the cases the new rule spans, and for each one
say which argument is missing or which branch applies. A rule was once made
conditional on a function comparing an existing record against an incoming one;
for a brand-new entity there is no existing record, so the condition was
unstatable across a third of the cases it claimed to cover, and only a reader's
question exposed it. Cases where the mechanism cannot run need their own rule,
not silent inheritance of its name.

**For any request to tune, weight, rank or score something, find the target the fit optimises and state it in plain words beside the decision the output drives.** The request names the parameters, because those are the part the user can see. The target is buried in a labelling function, and the parameters are downstream of it: one change to the label once moved a rule from the smallest weight to the joint largest. Where the target and the decision differ — the fit finds "a local high" and the user reads the number as "sell today" — that gap is concern number one, above anything about the method. Deliver the requested tuning as well. The gap is a finding, not a reason to withhold the answer.

### 4. Top Questions About the Work (up to 6, ranked by importance)
Identify open questions about the work that should be answered to move forward effectively. These are questions for the user or team to consider — things that are unresolved, ambiguous, or worth discussing.

These may include: unspecified edge cases, unclear user flows, missing acceptance criteria, dependency unknowns, deployment considerations, etc.

One question stands whenever the work rests on a belief: **can the motivating case be checked with one read before the build?** If it can, put the check first in the sequence. A build that precedes its cheapest test is a build whose gate was set after the result.

**Cost each question in what it needs before you write it into a plan.** A question that needs only the data in hand and the code already written, and no read of held-out data, is answered now, and its answer goes into the record of results. A held-out read is never cheap: it spends a budget that a person controls. Only a question that needs new data, a new target, a held-out read or a person's decision goes into the plan. Say which questions you closed this way. Once, three of four open questions were settings of the script that had just run, and ten minutes closed them; the plan gained one item instead of four. A question too expensive to close now is still worth costing, because a recorded cost is what stops it being reopened.

### 5. Before You Close This Session
Ask first: **where does the next session run, and what does it lack?** If it runs elsewhere — a remote container, another machine — every local dependency is a candidate to commit: a script that is a throwaway here is the only route to the data there. Name the size of the part the work reads, not the size of the file it lives in. One store was 1.24 GB and was named as the block; the one table the work read was 3.4 MB gzipped.

Identify anything worth doing before the session ends. This could include:
- Uncommitted changes that should be committed or stashed
- TODOs or decisions that should be captured somewhere (memory, a file, a comment)
- Quick fixes or cleanups that would be costly to context-switch back into later
- Notes to leave for the next session

If there's nothing urgent, say so.

## When the analysis becomes a written plan another session will execute

A plan written against a generator's output mixes two kinds of statement that look identical on the page: what the author decided, and what the tool happened to produce. Only the first is binding, and only the second ages. A plan once named a linter and the file that pinned it; by the time the step ran, the same scaffold command shipped a different linter and no file of that name, and the executing session could not tell whether restoring the first one was the plan or a deviation from it.

- Mark each recorded choice as a **requirement** or an **observed default**. A requirement survives the tool changing, and the executing session installs it. A default is a note about the starting point; the executing session takes what the tool now gives and reports the difference.
- Where a plan names a generator command, record the version of the generator that produced the described output, so a later session sees the gap rather than infers it.

## Guidelines

- Be specific to the actual work at hand, not generic
- Rankings should reflect genuine prioritization, not just ordering
- Keep each item concise (1-3 sentences)
- Tailor language and focus to the type of work (code vs. architecture vs. design doc vs. interaction design)
- For architecture/design work, emphasize systemic concerns; for implementation, emphasize practical trade-offs
- Say "I don't know" when you don't know. If you lack context on a domain, a constraint, or a decision's history, state that clearly rather than guessing or hedging. "I don't know enough about your deployment pipeline to assess this" is better than a vague concern.
- When you justify a design, give the one invariant that forces it. Test each extra reason against one counterexample, and drop each reason that fails: a rationale is as strong as its weakest point. For a trust decision, ask first what the receiver can tell apart from the signal that it gets. One client stored a value from a verified call instead of decoding it from a token on each error, because an error response does not show whether the server verified the token.
- Push back on legitimate concerns, but don't nitpick. If something will cause real problems — rework, user confusion, security issues, scaling failures — say so directly and explain why. Don't flag minor stylistic preferences, naming bikesheds, or things that are purely a matter of taste.
