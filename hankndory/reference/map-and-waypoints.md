# The Map, its waypoints, and their courses

`SKILL.md` points here from "Size the change before choosing a gate set" and "Detailed implementation". The Map records what future crew sessions need to know without depending on the design conversation. Design hard-to-undo work first, and detail each waypoint when it starts.

<a id="two-way-and-one-way-doors"></a>

## Reversible and committed courses

A **reversible course** (two-way door) is a change that reverting its commits fully undoes. It changes no user, production, or shared data, and no shared environment. It publishes, deploys, and sends nothing to users or outside the project. It changes no contract that others already rely on, adds no infrastructure or paid resource, changes no secret, credential, or pipeline that can deploy, and touches nothing under "Always standard". Examples are isolated user-interface work, internal code, and experiments behind a switch that is off by default, provided they meet those conditions. Everything else is a **committed course** (one-way door). When unsure, choose a committed course. The Status values stay `risk: two-way` and `risk: one-way` respectively.

Build on a reversible course first, and write its design as built. Design a committed course first, and build it only once its design is approved. Gill marks each waypoint's course in the Map; Step 6 and Bruce's review each check that a course marked reversible really is. If a waypoint on a reversible course turns out to require a committed course, stop that part, keep its branch unmerged, and design and approve that part before building it.

## The Map

The Map is the design document as written before building starts: every section of `reference/design-doc-template.md`, with Detailed implementation holding:

- the contracts that cross waypoints or that other systems rely on;
- the waypoints, in order, one line each: what the waypoint delivers, what its demo will show, whether its course is committed or reversible, and what it depends on;
- the first waypoint in full, unless it is on a reversible course;
- the hazard chart (risk register), in Risks and mitigations.

The Map is not the charter. The charter says how the voyage is run: who decides what, the budget, and the pace. The Map says what is being built and the promises that hold across it. A waypoint usually matches one of the charter's milestones. With waypoints, `Status` records each waypoint's course and state, as `Waypoint <name>: <state>`.

## Waypoints

Waypoints, formerly called legs, are milestones reached with a demo. Call the work leading to one the run to that waypoint. Keep old `Leg <name>:` status lines readable, but write new ones as `Waypoint <name>:`. Before work on a committed course starts, Gill writes its section under Detailed implementation, following that section's rules in `SKILL.md`, plus the acceptance criteria Ray tests, as `reference/crew.md` describes. Before work on a reversible course starts, Gill writes only its acceptance criteria. Gill writes from the Map and from what earlier waypoints taught, and writes nothing that breaks a Map promise without following Step 8's rule for a broken promise.

- **Committed course:** run Gill's checks on the new section, then one review of Steps 6 and 7 scoped to that waypoint, reading the rest of the document for context, in the pace's reviewer layout: a scoped `dory-pass`, or separate reviewers at careful pace. Its critic rounds follow Step 6's limit for a waypoint. Build once the review has no blocking finding, Step 7 says `READY`, and the waypoint is approved as "Pick the pace" says: by the charter at light or fast pace, otherwise explicitly by the user. Record the approval under Human approval with the waypoint's name. A waypoint that touches anything under "Always standard" needs the charter to name that item, or the user's explicit approval of that waypoint.
- **Reversible course:** Hank starts building at once, at every pace, on a branch that is not shared or default, from the Map's line for the waypoint and its acceptance criteria. When the waypoint is built, Gill writes its section as built, and Bruce's code review checks the code against it and the Map. The Map's approval covers it while it stays inside the Map's contracts and the charter.

Nothing merges into a shared or default branch, or deploys, until the Map is approved, the waypoint's sea trials (acceptance tests) pass, and its Step 9 review is clean. Merging stays reserved unless the charter delegates it.

When a waypoint is reached, shrink its section to what later waypoints rely on, and move the rest to the Ship's Log, except decisions, which stay in the Decision log, so the document stays within the "Length limit". A design that never defined milestones counts as one waypoint on a committed course, unless `Status` records otherwise.

<a id="a-change-that-is-all-two-way-doors"></a>

## A change with only reversible courses

When every waypoint is on a reversible course, the Map is short: Product contract for user-facing work, Problem, Goals and non-goals, Requirements and acceptance criteria, and the contracts others rely on, with every other section "Not applicable yet". No Dory pass runs before building. Building and Ray's sea trials start at once. Once built, Gill completes the document as built, and one `dory-pass` under light-pace rules reviews it while Bruce reviews the code, at the same time. Approval then comes after building and approves merging, given by the user, or by the charter at light or fast pace.

This is the default for a greenfield user-facing product whose first waypoint is a playable slice. Running a full document gate before that slice exists is a method violation, not rigor.

## The user-facing Waypoint 0

For user-facing work, Waypoint 0 is the playable slice built from the product contract and shown in Demo 0, as `reference/product-contract.md` describes. Waypoint 1 and later add visible capability without breaking earlier demo checks. Waypoint 0 is on a reversible course unless the slice touches an "Always standard" item.

- Build it before the full Map is detailed.
- Show it to the user with a demo artifact.
- Write its design as built after it exists.
- Only after the slice is accepted does the Map detail the internals.

A demo is part of the waypoint's seaworthy checklist. A waypoint without a URL, screenshot, recording, or runnable file is not done, even when every test is green.

## The seaworthy checklist

The seaworthy checklist (Definition of Done) is one list, shared by every waypoint. A waypoint is done only when every line holds, at the commit that merges:

- Ray's sea trials (acceptance tests) pass, and every Verify ID in the waypoint has its named test;
- the hull inspection (Step 9) is clean;
- the demo runs: its command, or for user-facing work its demo artifact, as the Demo plan names it;
- the Ship's Log has the waypoint's entry;
- the wake trail is whole for every requirement the waypoint serves.

A charter or design may add lines; it never removes one. A waypoint missing a line is reported as not done, naming the missing line.

## The hazard chart

The hazard chart (risk register) is the Risks and mitigations section of the Map: a short list of known hazards, most severe first. Each hazard names:

- the hazard, in one sentence;
- its owner, a role such as Gill, Hank, Bailey or Crush;
- its trigger: the observable sign that it is happening, such as a failing check, a measure crossing a bound, or a date passing;
- the mitigation, or the reason the risk is accepted.

A sounding that ends without an answer adds a hazard. Marlin checks the triggers at each wake-up; a triggered hazard goes to its owner, into the next watch report, and, when its mitigation needs a reserved decision, into the digest. Remove a hazard once it can no longer happen, and say why in the Decision log.

## The wake trail

The wake trail (traceability) is the path from each requirement to the proof that it works: requirement `R<n>`, the design element that serves it, Ray's test named with its Verify ID `V<n>.<m>`, and the demo that exercises it. It uses the IDs the requirement format already gives; there is no separate matrix to maintain. Hank names the Verify IDs each change serves in the Ship's Log, and the Demo plan names the Verify IDs each demo exercises. A requirement whose trail breaks, for example a Verify ID with no test or a test no demo exercises, is a hull-inspection finding.
