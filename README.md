# HankNDory

**A structured design-validate-implement method for building software with AI coding agents, named for Pixar characters: Dory, Marlin, Crush, Bruce, Mr. Ray, Jacques, and Gill from *Finding Nemo*, and Hank and Bailey from its sequel, *Finding Dory*.**

This is version 2.26. [CHANGELOG.md](./CHANGELOG.md) lists what changed in each version.

HankNDory is an **[Agent Skill](https://agentskills.io/specification)**: a `SKILL.md` file (plus supporting reference material) that an AI coding agent loads and follows as an explicit workflow, instead of designing and coding a feature in one continuous, memory-biased conversation. It exists to stop a common failure mode of AI-assisted development: an agent (and the human driving it) becoming anchored to unstated assumptions that only ever lived in one long chat, producing a design that looks solid in the room but falls apart the moment someone (or something) reads it cold.

Because it follows the open Agent Skills standard rather than a vendor-specific format, it works unmodified across GitHub Copilot, Claude, Codex, Pi, OMP, DeepSeek Harness, OpenCode, Antigravity, and any other compliant agent. See [Installing the skill](#installing-the-skill) below.

## The problem this solves

When you design and implement a feature in one sitting with an AI agent, the agent's understanding of *why* each decision was made lives only in that conversation's context. Nothing forces the design to be written down completely enough to survive outside it. Gaps get papered over by continuity ("we already covered that") rather than caught, and by the time the flaw surfaces (in code review, in production, or in a teammate's confused questions), the reasoning that would explain or fix it is gone.

HankNDory forces a hard separation between **designing with full context** and **validating with none**, so that the design document itself, not the conversation that produced it, has to carry the full weight of the plan.

## A hybrid for the age of AI

HankNDory combines early feedback with design and approval for changes that are hard to undo. A fresh reviewer starts without the design conversation, so the written design has to carry the reasoning. At fast and yolo pace, eligible work can overlap review; reversible work can be built first at any pace under the rules below. [DORA's 2025 report](https://dora.dev/research/2025/dora-report/) describes AI as amplifying existing strengths and weaknesses, not making coding cheap or improving delivery in every setting. These are HankNDory's workflow choices, not universal findings about AI agents.

- **Build a reversible course first (two-way door); design a committed course first (one-way door).** The [decision distinction comes from Amazon's 2015 shareholder letter](https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/whitepapers/approved/executive-insights/2015-letter-to-shareholders.pdf). HankNDory applies a stricter test: a revert must fully undo a reversible change, with no effects on shared state or external contracts. An isolated UI change or an experiment behind a switch might qualify; a public API, production-data migration, sign-in change, or billing change needs design and approval before building. See the [course rules](hankndory/reference/map-and-waypoints.md#reversible-and-committed-courses).
- **The Map, then the waypoints.** Before building, the design is a Map: the problem, the goals, the promises that hold across the whole build, and the waypoints in order, each one line long, with only the first waypoint in full. Each later waypoint is detailed when it starts, using what the last waypoint taught. The Map is not the charter. The charter says how the voyage is run; the Map says what is being built.
- **Requirements are checkable prose.** Each requirement states one obligation in a fixed sentence shape, with the reason beside it; each verification clause names one observable outcome; Ray's tests, Bruce's review, and a linter read the same IDs. Every number in a design carries its evidence, or it does not go in.
- **A demo at every milestone.** You see working software, not only documents: a URL, screenshot, or recording, what works now, how to try it, the checks that pass, the choices made, and what comes next. A demo without an artifact is not a demo. The next waypoint starts without waiting for you, unless the charter says that demo should wait for your reaction.
- **Demo proof names the landed commit.** Run the product check on the exact commit reviewed and merged. Where the harness can sign the receipt, keep that signed proof. An unsigned report is not signed proof, and a research result alone never counts as a product demo.
- **One character presents each demo.** The presenter is chosen by the product: Hank for code, Gill for architecture, Dory for design, Ray for tests, Bailey for measurement, Bruce for security, Crush for operations, Jacques for streams, Marlin for coordination. It speaks in half a page, in your chat pane, and explains the choices and tradeoffs.
- **The product contract comes before the document.** For anything a person will see or use, you agree on the reference and the reject conditions first, then the crew builds a playable slice before detailing internals. When you are absent or the pace is yolo, every seat joins a demo council that chooses the next user-visible outcome.
- **Rehearse before a long voyage.** Run a short shakedown on the same setup and brief. Write the GO checks before launch, stop on the first miss, and start the long voyage only on recorded evidence that the checks passed.
- **A retro when the voyage ends.** Three to six plain lines on what worked, which delays cost how many minutes, and what to try next. Use the event log for timing, say what was not measured, and label suspected causes as inference.

### The crew

These are HankNDory responsibilities. The role labels are analogies, not a claim that the crew implements Scrum or a formal review board.

| Character | Role | What they do |
|---|---|---|
| You | Product manager | Also the executive sponsor. You own the reserved decisions and the budget. |
| Gill | Architect | The tech lead who designs: the Map, the promises, the build order, and the verdict when the build and the tests disagree. |
| Hank | Coder | Implements the approved design, runs Ray's tests, keeps the Ship's Log (implementation log), and sends a broken promise back to Gill. |
| Dory | Design reviewer and demo voice | Reviews the design cold, like a new hire reading the spec on day one, acting as both the fresh-eyes reader and the architecture review board. She is also the voice of every update and demo, in plain words, because keeping it simple keeps everyone aligned, and she explains the choices behind each demo. |
| Marlin | Scrum master | Keeps one project moving: pace, budget, the digest, unblocking work, and the retro. |
| Crush | Program manager and operations | Two jobs: platform operations (who gets the shared machines, and when) and the portfolio office (one view across all projects). |
| Bruce | Code reviewer and red team | Security and the inspection (adversarial code review), reviewing as an attacker would. |
| Bailey | Data science | Runs soundings (spikes), experiments, and measures, and writes a one-page card for each. |
| Ray | Quality assurance | Writes the tests trials (acceptance tests) from the design's promises before seeing any of the code. |
| Jacques | Watchdog | Checks every running stream for visible progress, working artifacts, and scope, and flags a stall before it costs hours. |

### How it compares

Agile and Waterfall are the two approaches most teams know. Shape Up is Basecamp's method of shaped bets in fixed cycles. The Elephant-Goldfish Model, the method that inspired HankNDory, designs with a context-rich session and reviews with fresh ones. Each row pairs a HankNDory term with the closest practice in each approach, where one exists. These are parallels, not equivalents. A dash means there is no close parallel in that column.

| HankNDory | Agile | Waterfall | Shape Up | Elephant-Goldfish | What HankNDory does |
| --- | --- | --- | --- | --- | --- |
| Voyage | Product Goal: the long-term objective the Scrum Team works toward | A development project carried through phases from system requirements to operations (Royce) | Bet: a team commits one cycle to a shaped project and must ship within it (ch. 8) | — | A run toward one chartered objective, with no fixed Sprint length. |
| Charter | Project chartering: a one-page summary of the project's goal and key success factors, known and approved by the whole team | — | Appetite: a time budget for a standard team size, set before shaping (ch. 3) | — | Records the objective, budget and pace, and which decisions the crew makes and which stay with you. |
| Pace | — | — | — | — | Sets how much review and approval each design needs; the charter can override it. |
| Map | Product Backlog: an emergent, ordered list of what is needed to improve the product | Software requirements and program design documents, completed before coding (Royce, steps 1 and 2) | Pitch: problem, appetite, solution, rabbit holes and no-gos (ch. 6) | Design document drafted by the Elephant: problem, technical plan, alternatives considered, and an implementation plan naming the files to change | One document holds the requirements, the design promises and the waypoint order. |
| Ship's Log | — | — | — | — | A short running record that maps each change to the files it touched and the design section it serves. |
| Waypoints | Sprints: fixed-length events of one month or less, each with a Sprint Goal | Phases in sequence: system requirements, software requirements, analysis, program design, coding, testing, operations (Royce) | Scopes: parts of the project that can be finished independently of each other (ch. 12) | — | Ordered steps toward the objective. Later waypoints are detailed when work reaches them, and each ends with demo evidence. |
| Reversible course | — | — | — | — | When a full rollback is possible, build first on a non-shared branch, then review before merging. |
| Committed course | — | Preliminary program design, completed before analysis begins (Royce, step 1) | — | You approve the specification before it is implemented; the Elephant writes no code | Design and get approval before building the hard-to-undo part. |
| Sounding | Spike: a very simple program that explores a tough technical or design problem; most are not kept | Pilot model for novel work, so the version delivered is the second one ("do it twice", Royce, step 3) | Rabbit holes found during shaping are patched or declared out of bounds before the bet (ch. 5) | — | Tests a risky assumption and records the result on a one-page card. |
| Map check | — | A second person, who did not do the analysis, visually checks all of it (Royce, step 4) | Present to technical experts: the shaper asks about parts of the concept they aren't sure of (ch. 5) | Goldfish Protocol: stateless Goldfish run a Comprehension Check and an Antagonistic Review of the design, without the design conversation | A reviewer with no prior context reads the design cold and checks that it is complete and buildable. |
| Tests trials | Acceptance tests: the product's expected behavior written as examples; for user stories, also called story tests | Planned testing by test specialists who did not write the design, with every logic path checked before the customer accepts delivery (Royce, step 4) | QA is for the edges: QA hunts edge cases near the end of the cycle, and its findings are nice-to-haves by default (ch. 14) | — | Tests are written from the design's promises, without reading the code. |
| Inspection | — | A second person, who did not write the code, visually checks all of it (Royce, step 4) | Code review is optional: the team can ship without waiting for it (ch. 14) | — | An independent reviewer checks the code against the design, as an attacker would, for risks and missing evidence. |
| Status update | Daily Scrum: a 15-minute event where Developers inspect progress toward the Sprint Goal and adapt their plan | — | Hill chart: each scope moves uphill while the approach is worked out, then downhill during execution (ch. 13) | — | Sent hourly by default, and only when there is new progress. |
| Status: LGTM, Blocked, Defects | Impediments, whose removal the Scrum Master causes (closest to Blocked) | — | Hill chart history shows managers what is in motion and what is stuck (ch. 13) | — | LGTM: on course. Blocked: needs you. Defects: a problem the crew is fixing. |
| Digest | — | — | — | — | Batches questions for you, each with a recommendation; unrelated work goes on. |
| Fleet report | Scrum of Scrums: an ambassador from each team meets daily with ambassadors from the other teams | — | — | — | One view across all voyages, plus the shared machines. |
| Milestone | Increment: a concrete, usable stepping stone toward the Product Goal | — | Shipping at the end of the cycle (ch. 8) | — | Reached only with a demo artifact. |
| Demo | Sprint Review: a working session where the team presents its results to key stakeholders and they decide together what to do next | Formal customer involvement at set points between requirements and final delivery (Royce, step 5) | — | — | Shows working output at every milestone. |
| Load line | WIP limit: Kanban limits the work in progress and favors finishing over starting | — | — | — | No new draft or waypoint starts while the charter's number of finished pieces wait for review. |
| Timebox | Timebox: a period agreed in advance; when it ends, work stops and the result is evaluated | — | Circuit breaker: work not shipped within the bet gets no extension by default (ch. 8) | — | A sounding stops when its window closes; an unanswered question escalates instead of running on. |
| go/nogo checklist | Definition of Done: a formal description of the state of the Increment when it meets the required quality measures | — | Compare to baseline: decide whether work is ready to release against the current state, not an ideal (ch. 14) | Implementation Readiness Check: a final Goldfish makes a strict go/no-go check that the design is ready to code | One checklist for every waypoint: sea trials pass, hull inspection clean, demo runs, Ship's Log entry, wake trail whole. |
| Hazard chart | — | — | Rabbit holes and no-gos, called out in the pitch (ch. 6) | — | A short list of known hazards in the Map, each with an owner, a trigger and a mitigation. |
| Wake trail | — | — | — | — | Each requirement links to its design element, its Verify ID test and the demo that exercises it. |
| Retro | Sprint Retrospective: plan ways to increase quality and effectiveness | — | — | — | When the voyage ends, Marlin writes three to six plain lines: what went well, what slowed it and roughly how much time it cost, and what to change next time. |

<sub>**Sources.** Agile: Product Goal, Product Backlog, Sprint, Daily Scrum, impediments, Increment, Definition of Done, Sprint Review and Sprint Retrospective are from the [Scrum Guide (2020)](https://scrumguides.org/scrum-guide.html); the spike is from Extreme Programming ([spike solutions](http://www.extremeprogramming.org/rules/spike.html)); project chartering, acceptance tests, Scrum of Scrums, WIP limits and timeboxes are common Agile practice described in the Agile Alliance glossary ([project chartering](https://www.agilealliance.org/glossary/project-chartering/), [acceptance testing](https://www.agilealliance.org/glossary/acceptance/), [Scrum of Scrums](https://www.agilealliance.org/glossary/scrum-of-scrums/), [Kanban](https://www.agilealliance.org/glossary/kanban/), [timebox](https://www.agilealliance.org/glossary/timebox/)); the values behind them are in the [Agile Manifesto](https://agilemanifesto.org/). Waterfall: every entry is from [Royce's 1970 paper](https://www.praxisframework.org/files/royce1970.pdf), the paper usually cited for the sequential model. Royce called a single straight pass, with testing at the end, "risky" and said it "invites failure", and proposed the steps cited above. Shape Up: chapter numbers refer to [*Shape Up*](https://basecamp.com/shapeup) by Ryan Singer (Basecamp). Elephant-Goldfish: the [Google Open Source announcement](https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html) and the [plugin repository](https://github.com/google/elephant-goldfish-model), which says an EGM review does not replace code review or tests. Reversible and committed courses: [Amazon's 2015 shareholder letter](https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/whitepapers/approved/executive-insights/2015-letter-to-shareholders.pdf), which calls them two-way and one-way doors.</sub>

## The main characters

Gill, the tank's mastermind, plans, and Dory, the fish who forgets everything, judges the plan cold: each lends a defining trait to one half of the method. Hank, the septopus from *Finding Dory*, builds what Gill designed, and Bailey, the beluga, measures what the voyage needs to know. Marlin, Nemo's dad, keeps the whole trip moving, and Crush, the sea turtle, keeps the shared lanes clear:

### Gill, the design phase

Gill is the wary, context-rich phase where a feature is actually designed. In this phase, the agent:

- inspects the real repository (existing code, architecture, tests, conventions) before proposing anything;
- proposes an initial technical approach itself, rather than waiting to be told one, to test its own understanding and avoid anchoring on the user's first idea;
- challenges assumptions, asks hard questions, and argues against a design that is merely agreeable rather than sound;
- runs a short, throwaway experiment first when a cheap real test can settle the riskiest assumption;
- refuses to let production code for anything hard to undo be written until the plan is validated, and builds what is easy to undo first;
- writes everything down into one durable design document: problem, goals, current system, architecture, alternatives considered and rejected, the contracts each component must keep and the build order, risks, rollout.

Gill plans the escape before anyone swims: nothing proceeds until the plan accounts for failure modes, edge cases, and the messy reality of the existing tank.

### Dory, the validation phase(s)

Dory is the opposite of Gill by design: she has **no memory of the Gill conversation at all**. Every Dory phase must run in a fresh conversation with no history (never a continuation of the design conversation) because a single ongoing conversation cannot honestly certify its own amnesia. A sub-agent or a new chat in the same checkout is enough, as long as it starts with nothing from the design session. She needs a blank memory. She does not need a new copy of the repository. A Dory phase is handed nothing but the design document and the files it explicitly references, and must succeed or fail using only that.

There are three independent Dory checks, each a hard gate:

| Dory phase | Question it answers |
|---|---|
| **Comprehension** | Can a reader with zero prior context explain the problem, the current system, the proposed solution, and the parts that will change, using only the document? Does that explanation still hold up once rewritten in the plainest possible language, with nothing invented or lost? |
| **Critic** | Does the design have faulty assumptions, missing edge cases, contract or lifecycle gaps, or unresolved risks, reviewed adversarially? |
| **Readiness** | Does the document contain everything a coder needs to build it correctly on the first pass, with no outstanding material questions? |

At careful pace, comprehension and critic run at the same time, both reading the same commit of the document, because neither needs the other's result, and readiness runs last, once both have passed. At faster paces one reviewer runs them in one pass, as the pace table below shows. Before a batch reviews a new version, Gill runs his own checks on it once: a mechanical scan and, once there is an earlier reviewed commit to compare with, a diff check that asks whether the revision fixed what it was meant to fix, brought back an old defect, contradicted unchanged text, or quietly changed an obligation. He fixes what they find, then starts the batch, to keep mistakes a fix just added away from reviewers.

A critic round with no blocking findings passes, and its important findings are fixed once, without another round. A design gets two or three critic rounds in its whole life, by pace, including any after building starts, plus one for each later waypoint that is hard to undo (two at careful pace), and more need the user's OK.

If any Dory phase fails, work returns to Gill to fix the document, never to patch understanding verbally and move on. Building anything hard to undo begins only after the gates pass, and you approve, or the charter does at fast or yolo pace.

### Hank, the coding phase

Hank is the septopus who does the work with his own hands. In the method, Hank is the coding phase: after approval he implements the design in the smallest coherent units, tests alongside every change, runs Ray's tests trials without changing them, and keeps a Ship's Log outside the design document. He works from the document alone, because he never saw the design conversation, and a discovery that breaks one of the design's promises goes back to Gill instead of being settled in the code. A waypoint is done when Ray's tests pass and Bruce's review is clean; Marlin then sends the demo.

### Marlin, the one who keeps swimming

Marlin crossed an ocean to find Nemo and never stopped to wait. In the method, Marlin is a role. A deployment may play it from the main conversation or bind it to a dedicated per-voyage seat, and Nemo is the final objective. At kickoff, you and Marlin write a short **charter**: the final objective, milestones, deadline, budget (in agent-hours, counting every agent that runs, or in cost), pace, which decisions Marlin makes alone, which ones stay with you, any wording or small extension you accept as built, where Marlin backs up the work, where the status update goes, and how long a reversible question waits before Marlin takes its default (10 minutes unless you set another). After that, Marlin:

- decides what the charter hands over, and records it;
- sends you one **digest** at a time, holding every question and every piece of news. Each question leads with a recommendation, then two to four plain sentences on what it is, why it needs deciding now, and what each option costs you in time, money, or risk, and, where it can be undone, a default and when it takes effect;
- sends or posts **the status update**, a table of the status (LGTM, meaning looks good to me, Blocked, or Defects), what was just done, what is happening now in each piece of work, what comes next, and about how much is done with when it should finish, only when there is new progress; it checks every hour. It names anything waiting on you, and why. It is written for someone who remembers nothing: plain words, no document numbers, review numbers, step codes, or hashes;
- at every pace, starts at once everything the charter and your approvals already allow. Independent work runs side by side in several sub-agents or sessions: research, drafts, tests, reviews, and building inside approved designs. Only the work that depends on one of your answers waits for it. By default, at most three helpers or reviewers run at once, every helper runs on a much cheaper model than Gill, Hank, and the review gates, nothing checks on running work more than once an hour, a conversation that grows past about 300,000 tokens hands off to a fresh one, and everything stops if the spend cap you set is reached (`reference/cost.md`). At each check-in, Marlin makes sure nothing allowed sits idle beyond the cap below;
- sends you a demo at every milestone, and a retro when the voyage ends;
- tells you early when the deadline or budget is at risk, and never recommends another review round when nothing is blocking;
- pushes the designs, the charter, their history files, and the working branches to a backup remote at every gate, so losing a machine loses nothing. If the project's repository is public or isn't yours, use a private one.

### Crush, who knows every lane

Crush is the sea turtle who rides the current. In the method, Crush is one long-running conversation for all your projects, not part of any one of them. The skill creates it the first time a voyage starts, as its own top-level conversation detached from every voyage, and every later voyage finds and uses the same one. It asks you to approve its house rules, and until you do it only queues heavy work one job at a time and gathers updates. It does two jobs:

- **It routes heavy work onto the machines you share across projects.** Sessions ask Crush for machine time before loading a model, running a GPU job, or running a big memory, disk, or CPU job; light work like git and small tests doesn't. Crush runs as much side by side as fits, so the machines stay busy without collisions. You set its house rules: the limits it keeps, what it may do alone (such as pausing and restoring shared services, or moving files between drives), what stays yours (such as installing software, stopping a running job, or deleting anything), and a freeze switch for model loading and GPU work when you need a machine yourself. A grant gives machine time only, never permission.
- **It gathers every project's updates into one report.** Dory is the voice of each project's update table, which a project writes only when it has new progress; waiting is not progress. By default each project sends its update to Crush instead of posting its own table. Once an hour, at a time you set in its house rules (about five past by default), Crush posts one report, quiet or not; between slots it posts when there is urgent news, a machine's line changes, or a workstream has an event, so no news waits for the next slot, and an event post counts as that hour's report. Each report lists everything still waiting on you first, across all projects, new items marked, each listed once with plain context, how long it has waited, and a link to where you act on it; then a row for every project, its cells from its newest update, its Just done cell saying there is nothing new when that is so, with its status and about how much is done and when it should finish; then a line for every shared machine, changed or not. So Crush's report is the one place you read updates, once an hour, the whole board at a glance. Items that are only still waiting don't make a project's row show news, and you can ask Crush for the current list at any time. A project that is only waiting gets no reminder. One with work running and no new progress for 3 hours gets one, answers it in a line, and is marked as possibly stalled if it doesn't answer within an hour.

The charter also sets the **pace**:

| Pace | Dory review | Design approval |
|---|---|---|
| **Yolo** | no human in the loop: a design with only reversible courses skips the pre-build pass and is reviewed as built; otherwise one fresh reviewer runs comprehension and critic, and readiness unless the design says `risk: two-way`; a critic failure revises and reruns with no cap; Step 9 and the tests trials still gate the work | the charter approves once the pass closes, or at submit for a design with only reversible courses |
| **Fast** | a design with only reversible courses skips the pre-build pass and is reviewed as built; otherwise one fresh reviewer runs comprehension and critic, plus readiness unless the design says `risk: two-way`; two critic rounds in the design's life | the charter approves a `READY` design that stays inside it, or a design with only reversible courses at submit |
| **Balanced** | a design with only reversible courses skips the pre-build pass; otherwise one fresh reviewer runs comprehension and critic, then a separate readiness check; two critic rounds | you approve, possibly through the digest |
| **Careful** | a design with only reversible courses skips the pre-build pass; otherwise separate reviewers for each gate, clarity included; three critic rounds | you approve |

Design approval is not merge authorization. Work on a reversible course can start before approval, but the Map must be approved, acceptance tests and code review must pass, and the charter must delegate the merge or the user must approve it before merging.

**A pace is a table, not a label.** Four names are worth having only if every axis moves monotonically along them: gates, waves, critic rounds, retry caps, silence abort, gate timeout, seat wait, digest cadence, parallel streams, and the context fill at which a seat compacts. A pace whose name promises speed but whose timeouts match careful is decoration. Assert the ordering in a test, because it drifts: the fastest pace was found paying two submits for the gates the next pace ran in one, and a flat retry cap stopped the pace defined as never stopping. When a charter names a value, the charter wins; the pace fills only what it leaves silent.

Anything on the skill's "Always standard" list (public APIs or schemas, auth, migrations or deletions of user or production data, billing, security boundaries, cross-team contracts) runs at careful pace unless the charter names it. Without a charter, everything runs at careful pace. At fast and yolo pace, reviewers run at Gill's and Hank's reasoning effort unless the charter asks for more.

**Tooling note for the GitHub Copilot app:** task sub-agents there see the parent session's checkpoint titles and file list, so they can't be certified as fresh for a Dory review. Run each Dory reviewer as a new top-level session that doesn't pause for plan approval, and archive it once it returns. A sub-agent is fine for the inspection, which doesn't need a blank memory.

## Shipping is evidence

A close-out is not a summary. It is a set of claims, and a claim is worth what it points at: a file, a command with its exit code, or a gate verdict at the version being shipped. A claim that binds to none of those is marked `inference` and carries what it rests on. A confident sentence is the cheapest thing a model writes, so reading it more carefully cannot tell it from a measured one, and a claim that must name a file can be checked without reading any justification.

Every acceptance criterion ends as `pass`, `fail`, or `not-measured`. There is no fourth state: an absent verdict, an empty reply, or a timed-out instrument is `not-measured`, never `pass`, and a gap ships only as a named gap the user accepts in writing. A run against a mock engine, a fixture port, or a `spikes/` path says nothing about the shipped thing, so it cannot be the evidence for `pass`; the audit is to kill every fake and rerun the suite. The criteria come from the frozen document's own bytes, re-hashed at ship time, so the crew cannot narrow the test set to what it happened to measure. Before the close-out one seat answers in writing how this ship would pass if it were fake, and that answer travels with the gaps. See `reference/ship-evidence.md`.

The same rule reaches backward: work in flight when the process dies leaves nothing behind unless it was written down first. A gate wave is written to disk before dispatch and cleared when it answers; a leftover wave becomes a `gate-error` plus the exact re-run command on the next boot. A run with no trace cannot be told apart from one that never started.

## The full lifecycle

```mermaid
flowchart TD
    K[Marlin: charter<br/>objective, pace, what Marlin decides] --> A[Phase 1: Gill surveys the tank<br/>load context, challenge assumptions,<br/>test the riskiest one, propose first approach] --> B[Phase 2: Write the tank chart<br/>one durable design document]
    B --> C{Phase 3: Ask Dory<br/>one pass or separate gates,<br/>by pace}
    C -->|comprehension FAIL| A
    C -->|critic: blocking findings| A
    C -->|both pass| R{Readiness}
    R -->|NOT READY| A
    R -->|READY, no later revision| D[Approval<br/>by you, or by the charter at fast or yolo pace]
    D --> E[Phase 4: Implement with guardrails<br/>smallest coherent changes,<br/>tests alongside every change]
    B -->|reversible course: build first| E
    E --> F[Ray's tests trials and<br/>Bruce's inspection]
    E -->|discovery breaks a promise| P[Revise only that part<br/>Gill checks + one scoped critic round]
    P --> E
    F -->|defects found| E
    F -->|clean| H[Demo to you<br/>the next waypoint starts at once]
    H -->|more waypoints| E
    H -->|last waypoint| G[Done, then a retro]
```

1. **Phase 1: Gill surveys the tank.** Load and verify real repository context, enforce a strict no-production-code rule during discovery, apply an explicit "sycophant challenge" (state the strongest counter-argument, find the weakest evidence), test the riskiest assumption with a short throwaway sounding when a cheap test can settle it, then propose a first technical approach before asking the user for one.
2. **Phase 2: Write the tank chart.** Turn the discussion into one markdown design document, built section by section from a fixed template (`reference/design-doc-template.md`) covering problem, goals, current system, a glossary, requirements written in a fixed, lint-checked format with stable IDs, architecture, alternatives considered, detailed implementation, risks, rollout, and a one-line-per-review `Dory validation record`. The design states the promises the code must keep, such as contracts, invariants, and the build order, not the code itself, and it has a length limit. Each rule is written once and referred to by name everywhere else, and the revision and review history lives in a separate history file, while decisions and rejected alternatives stay in the design. Before handing off to Dory, Gill runs a plain-speech pass over the prose sections against `reference/plain-speech-checklist.md`.
3. **Phase 3: Ask Dory.** At careful pace, run the comprehension and critic checks at the same time, each in its own fresh conversation, both reading the same commit of the document, after one pass of Gill's own checks (`reference/gill-checks.md`), and run readiness once both pass. At balanced and fast pace, one fresh reviewer runs the gates in one pass, and fast pace skips Gill's diff check. Any failure sends the work back to Gill with a specific, actionable gap list, and Gill fixes everything from one batch in a single revision, written in a new conversation that picks up from a handoff entry in the history file, so Gill's conversation stays short through the review loop. A critic round with no blocking findings passes, and a design gets two or three critic rounds in its whole life, by pace. Every reviewer runs on a model at least as capable as Gill's. Any reviewer that runs the critic or readiness review runs at Gill's reasoning effort. A reviewer that runs only the comprehension test may run lower, but not below high or the tooling's nearest equivalent, or at Gill's effort if Gill runs below high. Gill's own checks run on the cheaper helper model.
4. **Phase 4: Hank builds with guardrails.** Only after approval, at fast or yolo pace on parts no blocking finding touches, or at once for a waypoint on a reversible course, Hank implements the smallest coherent units from the approved plan, with tests alongside every change. A discovery that keeps the design's promises is Hank's call, logged in one line. One that breaks a promise revises only that part of the design, which gets Gill's checks and one scoped critic round, or a scoped pass at fast pace, instead of restarting the whole review. Finish with a severe but constructive "mean" code review against the approved design. After the first round, re-reviews read the fix diff, unless a fix touched a shared contract.

A **bootstrap-context** mode is also available for onboarding an existing, under-documented codebase: it recursively generates and rolls up `README.md` files from the leaves of the source tree upward, so a later Gill phase has real material to load instead of starting cold.

## Operating modes

| Mode | Purpose |
|---|---|
| `new-feature-hank` | Co-design a new feature and produce or improve its design document. |
| `dory-comprehension` | Test whether a fresh reader can understand the feature from the document alone, including a plain-language rewrite check. |
| `dory-critic` | Adversarially review the design for omissions, faulty assumptions, and risk. |
| `dory-readiness` | Decide whether the document is sufficient for a correct first-pass implementation. |
| `dory-pass` | At balanced, fast, or yolo pace, run the Dory gates the pace names in one fresh conversation. |
| `implementation` | Implement strictly from an approved, validated design document. |
| `acceptance-tests` | As Ray, write a waypoint's tests trials from the design alone. |
| `mean-review` | As Bruce, perform a severe, actionable code review against the approved design. |
| `bootstrap-context` | Build a hierarchy of repository README files via bottom-up summarization. |
| `full-voyage` | Orchestrate every phase above, in order, end to end, with Marlin keeping it moving toward the final objective. |

Not every job needs the full method. Trivial changes (a copy fix, a log line, an isolated one-file bug fix) skip straight to a direct edit plus tests and a code review. One-off operations (a download, a conversion, a test run, a publish, a one-time cleanup) get a one-page checklist and a review of any script instead. Anything touching public APIs, schemas, auth, migrations or deletions of user or production data, billing, security boundaries, or cross-team contracts always gets the full method.

## Installing the skill

The entire skill lives in the [`hankndory/`](./hankndory) folder of this repository. Every agent below loads a skill the same way: the folder is copied (or symlinked) into that agent's skills directory, keeping the folder itself named `hankndory`, matching the `name:` field in its frontmatter, as the Agent Skills spec requires.

### Quick install (GitHub CLI)

If you have [GitHub CLI](https://cli.github.com/) 2.90.0 or later, this installs into the correct directory for whichever host you run it from, automatically:

```sh
gh skill install ajaxdude/HankNDory
```

Pass `--agent <host> --scope <user|project>` to target a specific agent/location instead of the interactive prompt, e.g. `gh skill install ajaxdude/HankNDory --agent claude-code --scope user`.

Without a version, `gh skill install` installs the latest tagged release. To pin one, name it: `gh skill install ajaxdude/HankNDory hankndory@v2.14`, or pass `--pin v2.14`. `gh skill update hankndory` moves an unpinned install to the newest release and skips pinned installs unless you add `--unpin`.

### Manual install, by agent

| Agent | Personal (all projects) | Project (this repo only) |
|---|---|---|
| **GitHub Copilot / Copilot CLI** | `~/.copilot/skills/hankndory/` or `~/.agents/skills/hankndory/` | `.github/skills/hankndory/`, `.claude/skills/hankndory/`, or `.agents/skills/hankndory/` |
| **Claude / Claude Code** | `~/.claude/skills/hankndory/` | `.claude/skills/hankndory/` |
| **Codex (ChatGPT & Codex CLI)** | `~/.codex/skills/hankndory/` | `.codex/skills/hankndory/` |
| **Pi** | `~/.pi/agent/skills/hankndory/` or `~/.agents/skills/hankndory/` | `.pi/skills/hankndory/` or `.agents/skills/hankndory/` |
| **OMP** | Reads Claude-compatible skills directly. Install the same way as Claude Code, above | same as Claude Code, above |
| **DeepSeek Harness (`dsh`)** | `~/.dsh/skills/hankndory/` or `~/.agents/skills/hankndory/` | `.dsh/skills/hankndory/` or `.agents/skills/hankndory/` |
| **OpenCode** | `~/.config/opencode/skills/hankndory/`, `~/.claude/skills/hankndory/`, or `~/.agents/skills/hankndory/` | `.opencode/skills/hankndory/`, `.claude/skills/hankndory/`, or `.agents/skills/hankndory/` |
| **Antigravity** | `~/.gemini/config/skills/hankndory/` | `.agents/skills/hankndory/` (default) or `.antigravity/skills/hankndory/` |

Two things fall out of this table worth calling out directly:

- **`~/.agents/skills/` (personal) and `.agents/skills/` (project) are a shared, tool-agnostic convention** that several of these agents read directly: Copilot, Pi, OpenCode, Antigravity, and DeepSeek Harness. Installing HankNDory there once can cover multiple agents at once instead of duplicating the folder per tool.
- **DeepSeek Harness** (`dsh`, [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)) discovers skills through its `skill-filesystem` provider, which requires the same one-level `<name>/SKILL.md` layout this repository already uses. No restructuring needed. Its own docs note the project is in developer preview with compatibility-breaking changes expected, so these paths may shift.
- **"OMP"** isn't yet an independently-documented Agent Skills client as of this writing; it's listed here because it's known to read Claude-compatible skills/plugins without requiring Claude Code itself. If it refers to something more specific, the fallback is the same either way: any client that follows the Agent Skills spec will find HankNDory wherever it expects skills to live, since the format itself is what's portable.

Once installed, the skill is discovered by its frontmatter `name` (`hankndory`) and `description`, so it activates automatically whenever a request matches, or it can be invoked explicitly, e.g. *"use HankNDory to design the new export feature."*

To see which version an agent has, check the title line of its installed `SKILL.md` or the `metadata.version` field in its frontmatter. Agents that follow the skill also report the version in their phase status, which makes a stale install easy to spot.

## Repository layout

```
HankNDory/
├── CHANGELOG.md
├── LICENSE
├── README.md
└── hankndory/
    ├── SKILL.md
    ├── agents/
    │   └── ui_metadata.yaml
    ├── reference/
    │   ├── bootstrap-context.md
    │   ├── cost.md
    │   ├── crew.md
    │   ├── crush.md
    │   ├── design-doc-template.md
    │   ├── gill-checks.md
    │   ├── gill-handoff.md
    │   ├── map-and-waypoints.md
    │   ├── marlin.md
    │   ├── one-off-checklist.md
    │   └── plain-speech-checklist.md
    └── tools/
        └── design-lint.py
```

- **`CHANGELOG.md`**: what changed in each version, newest first.
- **`hankndory/SKILL.md`**: the method itself, covering rules, modes, the charter and pace, the four-phase lifecycle, the design document structure, and the failure-recovery guidance the agent follows.
- **`hankndory/agents/ui_metadata.yaml`**: display metadata (name, one-line description) used by tooling that surfaces installed skills in a UI.
- **`hankndory/reference/bootstrap-context.md`**: the steps the `bootstrap-context` mode follows, kept out of `SKILL.md` to keep it short.
- **`hankndory/reference/cost.md`**: the default cost policy: a strong model only for Gill, Hank, and the review gates, a much cheaper one for every helper, at most three running at once, no polling, and handing off a long conversation.
- **`hankndory/reference/crew.md`**: Hank's build rules, Ray's tests trials, Bruce's inspection, Bailey's soundings, measures, and cards, Jacques's stream checks, and the restart discipline every stream follows.
- **`hankndory/reference/crush.md`**: Crush's house rules, how sessions ask for and give back machine time, and the combined report.
- **`hankndory/reference/design-doc-template.md`**: the canonical starting template for every design document the Gill phase produces, with per-section guidance comments.
- **`hankndory/reference/gill-checks.md`**: the mechanical scan and the diff check Gill runs once on each new version before Dory reviews it.
- **`hankndory/reference/gill-handoff.md`**: how Gill hands the review loop to a new conversation after each batch, so its conversation stays short.
- **`hankndory/reference/map-and-waypoints.md`**: reversible and committed courses, the Map, and how each waypoint is designed, built, and reviewed.
- **`hankndory/reference/marlin.md`**: the charter, how Marlin sorts decisions, the digest that replaces one-at-a-time questions, the plain-words rule with good and bad examples, the status update, demos, the retro, and starting all allowed work at once, in parallel.
- **`hankndory/reference/one-off-checklist.md`**: the one-page checklist used instead of the design method for a one-off operation, such as a download or a one-time cleanup.
- **`hankndory/reference/ship-evidence.md`**: how a close-out is written: claims bound to files, commands and gate verdicts, the three verdicts, why a fake cannot prove the product, the frozen criteria that stop a narrowing ratchet, the attacker pass, and what must be written down before work runs.
- **`hankndory/reference/shakedown.md`**: rehearse before a long voyage, decide GO from evidence, and test harness changes against archived runs.
- **`hankndory/reference/plain-speech-checklist.md`**: the checklist Gill applies to prose sections at the end of Phase 2, adapted from the [unslop](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md) skill for design-document writing.
- **`hankndory/tools/design-lint.py`**: a standard-library checker for a design document's `Requirements and acceptance criteria` section: one `shall` per requirement in an EARS-shaped sentence with a `Because` reason, stable requirement and Verify IDs, `Verify` blocks whose `Expect` clauses each name one observation, and vague words, sentence length, and numbers with bounds and sources inside `Expect` clauses. Gill's pre-flight scan runs it on every candidate commit; false findings are reported, never satisfied by renaming a thing. `python3 tools/design-lint.py --self-test` checks the checker itself.
- **`hankndory/`** is deliberately nested one level below the repository root (rather than living at the root itself) because `gh skill` and several other skill-discovery tools only scan for `*/SKILL.md`, not a `SKILL.md` at the very top of a repository.

## Why this matters in practice

The method's core discipline is simple to state and easy to skip under time pressure: **a design is not done because the room agrees on it; it is done because a stranger with no memory of the room can read it and build the right thing.** Gill brings the context and the caution. Dory brings the amnesia that keeps everyone honest. Marlin keeps everyone swimming toward Nemo. Crush keeps the shared lanes clear and the whole board in view. Ray, Bruce, Bailey, and Jacques test, attack, measure, and watch what gets built.

## Publishing a release

1. Update the version in the README and in the skill's title and metadata. Add
   the release notes to [CHANGELOG.md](CHANGELOG.md). Check the skill and
   get the exact change reviewed against the current `main`.
2. Connect to Fedora2 by SSH and use its signed-in `ajaxdude` GitHub CLI
   account for the HTTPS Git remote, `https://github.com/ajaxdude/HankNDory.git`.
   Push the reviewed commit to `main` and the `v<version>` tag to GitHub. Put the
   tag on the exact release commit, not whatever happens to be at `main` later.
3. Use `git ls-remote` against that GitHub URL to verify `main` and the tag
   (the peeled commit for an annotated tag). Publish the GitHub release from
   the matching changelog entry. Never force-push or put secrets in commits,
   tags, or release notes.

## License

[MIT](./LICENSE). © 2026 CostePartners.com. Use, copy, modify, and redistribute freely, including in commercial and closed-source projects, provided the copyright notice is retained.
