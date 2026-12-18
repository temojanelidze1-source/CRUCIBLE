# Decisions

Decisions made by T only. Dated. Recorded from the design sessions of 2026-12-17/18.
Model proposals are not recorded here unless T approved them.

## Working rules

- **D-01** (2026-12-17) Working directives: in a definition phase, deliver definitions, options and questions, no code until the spec is approved. T decides; models propose. Nothing outside the task without asking. Questions are asked one at a time, all open questions are finished before new topics, and settled questions are not asked again. T's words: "asks one by one so we can cover them all and after we have covered them all then we can move on". T can still park a question himself (e.g. D-33).
- **D-47** (2026-12-18) Repository working protocol approved, including ChatGPT's amendments (see WORKFLOW.md).
- **D-48** (2026-12-18) Core language: C#/.NET. Other languages only inside tool adapters where the tool requires them (e.g. Python for Blender scripting). T delegated the choice.

## Overall concept

- **D-02** (2026-12-17) Crucible is an encapsulated environment for multi-agent development, preventing context overfill, context wipe and task drift. Orchestration is a separate program outside the models' context. The development plan is generated and evolves under fixed rules. Data flows between parts as a DAG. Agents are assigned dynamically "based on how the tree of the project aka the roadmap evolves what needs to be checked". Tool environments are spun up on request. Separate specialists where needed. Multiple models and multiple approaches. APIs now, local models later.
- **D-42** (2026-12-18) Crucible is general-purpose, not a game framework. Games are used as the test case because their pipelines are the hardest.
- **D-03** (2026-12-17) Each project's architecture is generated from that project's requirements, including its scalability. One schema does not fit every project.
- **D-09** (2026-12-18) Standard software-engineering vocabulary replaces the module/domain/node framing.
- **D-14** (2026-12-18) Heavy generation (e.g. image-to-3D) runs through APIs, not locally. Crucible defines the framework; agents work out project-specific details.

## Structure and roles

- **D-05** (2026-12-17) Management layers: an architecture manager (architect), lower managers, and workers. Managers are needed because of complexity and to prevent context poisoning at every level.
- **D-10** (2026-12-18) Workers are defined by transformation specs (input, output, environment, allowed tools, standards, acceptance tests), never by job titles such as "coder" or "designer". Avoiding generic roles is why Crucible exists. Managers stay; their practical job is writing specs and connecting jobs.
- **D-18** (2026-12-18) Every input a worker needs must be in its spec, which traces back to what the architect got from the creator. A missing input is a spec defect and escalates; workers never fetch. Workers apply their own expertise within their one task. Intensive or repetitive jobs scale out to parallel agents on the same spec.
- **D-24** (2026-12-18) Management layers coordinate jobs with multiple agents; the lowest layer sits at the job.
- **D-12** (2026-12-18) Different toolchains require separate environments (T's example: C++ engine code and the Blender/three.js model pipeline do not belong in the same place). Parts converge only through finished outputs passed along the data flow.

## Encapsulation and context

- **D-04** (2026-12-17) Encapsulation must be explicitly defined. Its purpose: multi-agent assignment without context poisoning.
- **D-11** (2026-12-18) Projects can only tighten isolation, never loosen it.
- **D-16** (2026-12-18) What a worker sees of the tests is defined in its spec at creation: requirements plus example tests. The checker keeps withheld cases.
- **D-20** (2026-12-18) The memory manager handles the context lifecycle (assemble, monitor, renew, retire). Its objective is the least context load that still works; this is one of the universal benchmarks. Shared knowledge stays in the project document, specs, library and save states.
- **D-31** (2026-12-18) Measurement decides what a job type gets in its starting context. Material from completed work drops out unless needed again.

## Verification and benchmarks

- **D-06** (2026-12-17) Benchmarks and functional confirmers are set so that managers never parse the whole project. Accuracy comes from expected outputs; the architect holds project goals and documentation; every requirement bullet has its own checks.
- **D-15** (2026-12-18) Code execution is a required core component (definition pending). Benchmarks are universal (e.g. functionality under load, size) and project-specific.
- **D-23** (2026-12-18) Failure-case tests are mandatory in every spec. Specs also carry the known pitfalls relevant to the job.
- **D-30** (2026-12-18) A dedicated test writer refills the withheld test pool; every case traces to a written requirement.
- **D-27** (2026-12-18) Where and when the adversarial agent runs depends on the software; decided per project.

## Failure handling

- **D-07** (2026-12-17) The debugger is the most important role. Every level and every development stage has a bug reporter and a debugger. A new strong agent reads the code and the bug and fixes it; if the fix fails, it is terminated and a new manager is assigned.
- **D-17** (2026-12-18) Workers get a number of attempts before the debugger is deployed. When to switch from continuing in the same context to a clean restart is set statistically from measured data.
- **D-19** (2026-12-18) Debuggers read within their scope and fix only the failing job. Save states: every job's inputs and outputs are snapshotted, so failures are traced backward through the pipeline to the first wrong output; the fix happens there and downstream reruns from that checkpoint.
- **D-21** (2026-12-18) Context restarts and failures are counted separately; both draw on the job's resource budget.
- **D-22** (2026-12-18) Escalation goes to a stronger model, which enters as the debugger with the bug reports; its work is recorded separately.
- **D-25** (2026-12-18) The debugger implements its own fix; an independent checker verifies it. Bigger changes go up to management.
- **D-26** (2026-12-18) When a fix fails, the creator is notified and the system keeps trying. At about 10 failed rounds the job restarts from scratch from its last good inputs. Token spend matters less than what it buys.
- **D-29** (2026-12-18) Fixed bugs become permanent checks, rules or library checks, with the creator's permission when this crosses projects.

## Solution library

- **D-08** (2026-12-17) A large solution library repo so context isn't bogged down; nodes are built like Lego from given pieces. Multi-gigabyte files must be accounted for.
- **D-28** (2026-12-18) The library includes external code ("a million Lego bricks" searchable by models). Library first: every job searches before generating and keeps a search record. Reuse rate is a benchmark.
- **D-32** (2026-12-18) No promotion process. A library brick is trusted only if it passes the current job's acceptance tests; if it fails, the LLM writes the code and the failure is noted on the brick.

## Development stages and generation

- **D-49** (2026-12-18) Development has stages; assignment, dismissal and reassignment follow them. Precision builds up progressively, not all at once.
- **D-34** (2026-12-18) Features move through stages independently, ordered by causality (dependencies). The architecture outline may be inaccurate; components are added when functional tests or benchmark targets can't otherwise be met.
- **D-35** (2026-12-18) Uncertainty generates experiment jobs, assigned automatically like any other job.
- **D-36** (2026-12-18) The creator is involved only in discoveries that would brick the project (the spec can't be finished as written). Everything else the system resolves; the goal is finishing the spec.
- **D-37** (2026-12-18) New specs get a full check before assignment (structure, technical review, executable probe where possible). Specs with a proven track record get a lighter review.
- **D-38** (2026-12-18) Each stage's own tests decide acceptance, whatever the artifact's origin.
- **D-39** (2026-12-18) With the user's permission, specs that worked go to the library, ranked on a leaderboard by size and load that models can access.
- **D-40** (2026-12-18) First chart: combined lifecycle and agent activity.

## Project definition (survey)

- **D-13** (2026-12-18) The project document comes from a guided survey. It runs broad to narrow, core functionality before content layers (story, characters, locations), and the document is built up incrementally as answers come in. The creator picks reference examples where wording is ambiguous; the AI interprets answers. Researched pitfalls are summarized into a parameters section, with sources, and approved with the document.
- **D-41** (2026-12-18) The architect runs the survey within Crucible's options; the creator mostly clicks choices. Option structures are prewritten to make the architect's job easier. The architect decides when enough has been gathered and points out gaps. The creator approves the project document.
- **D-43** (2026-12-18) The creator starts by picking a software type (a preset bundle of facets); specifications flow from there; any facet can be added.
- **D-44** (2026-12-18) Creator involvement is a setting chosen at the start: standard (default; asked only when a choice changes user experience, costs, data ownership, privacy or deployment) or detailed (asked about every technical consequence).
- **D-45** (2026-12-18) When no prewritten option fits, the architect writes the question itself, marked unlisted. The gap is logged and classified as a missing option, a missing question, a missing interaction between facets, or a new facet. The project document keeps the creator's original answer, the architect's interpretation and the resulting requirements as separate records. Prewritten options exist for efficiency, not restriction.
- **D-46** (2026-12-18) The architect points out true impossibilities to the creator with resolutions; difficult-but-solvable contradictions are handled by the system.

## Work structure and managers (Issue #2)

- **D-50** (2026-12-18) The work structure is the project tree. No title-based roles (T: "you cant just make an art director … and get it to work"). The architect owns the solution layout and project references. A manager owns a folder (project or namespace folder) and its public interface. A worker owns files. Encapsulation is enforced by the build: separate projects, `internal` by default, declared public interfaces, references wired by the architect. Contracts are code, built first. Size is counted in files and classes per folder; oversized folders split into subfolders with their own managers. Non-code assets follow the same structure.
- **D-51** (2026-12-18) A worker that finds work beyond its spec consults its folder's manager, and the manager decides: assign, escalate a missing contract, or create an experiment job. T: "its why we have managers".
- **D-52** (2026-12-18) Each shared file has one owner, by default the manager of the folder it lives in (part of the chosen option). Workers submit declarations; the owner applies them, checks for clashes and builds.
- **D-53** (2026-12-18) Managers are woken only by detected conditions and rebuilt from the folder's records. A manager does for its folder what the architect does for the project. When its folder's files are complete, it is woken to check the folder's data flow and run its functional tests before the folder counts as finished.
- **D-54** (2026-12-18) Acceptance tests are written before implementation, per stage. Each stage starts with an expandable walking skeleton. Missing work is detected by comparing requirement responsibility with actual execution, and test results are classified so that expected failures don't trigger debuggers.

## Code execution (Issues #4, #6, #8, #10, #12, #16)

- **D-55** (2026-12-18) Runners advertise capabilities (OS, isolation boundary, toolchain versions, GPU/driver/graphics API, display mode, network policy); specs declare requirements; if no runner matches, the run is blocked, never silently downgraded. Crucible can be a downloadable app (runners on the user's machine) or a hosted web app whose backend provides runners; the capability model applies to both.
- **D-56** (2026-12-18) Generated code always runs behind a VM boundary or an explicitly qualified equivalent, never in a plain shared-kernel container, to reduce the risk of damage to the host device (T: "so we dont brick the device"). Execution of generated code is blocked unless the selected runner provides a VM boundary or an explicitly qualified equivalent. No alternative qualifies merely by advertising a capability.
- **D-57** (2026-12-18) A worker's output is frozen as a content-addressed snapshot and tested in a fresh, separate environment; withheld tests stay outside the worker's environment; results reference the exact snapshot, stage, spec, test suite and environment. Verified snapshots move along the data flow: downstream jobs consume a specific snapshot ID.

- **D-58** (2026-12-18) Each attempt's permission manifest has three separate grants, each enforced mechanically: visibility (what enters the agent's context; enforced by context assembly), process access (what a run's process can read, write and reach; enforced by VM mounts and the egress firewall), and publication (what may leave the attempt: owned outputs plus typed reports such as discovered work, declarations, bug reports and dependency requests; enforced by the orchestrator). The manifest is bound to the attempt, spec revision and input snapshots; on reassignment, obsolete permissions die.
- **D-59** (2026-12-18) Role boundaries: test writers never see implementation; managers never edit worker implementation (only specs, layout and declarations to shared files they own); debuggers trace one edge at a time along the recorded path, stop at the first wrong output, and the repair is a new assignment to the producing job.
- **D-60** (2026-12-18) Packages are offline-only inside sandboxes. Each job gets a pinned, verified dependency bundle that must pass a clean offline build probe before it is ready. A missing package pauses the job at its save state and creates a package request; after approval, the trusted fetch service retrieves and verifies the package, a new bundle is built and probed, and the job resumes. Bundles are versioned with spec revisions, so plan changes are supported (T: it has to account for plans changing). Install scripts and recipes run only inside qualified isolation.
- **D-61** (2026-12-18) The folder's manager approves new external packages within project policy (licenses, sources, known vulnerabilities); the orchestrator enforces the policy independently.
- **D-62** (2026-12-18) External APIs are used only through an orchestrator-side proxy: keys never enter the sandbox; grants bind the approved operation, permitted inputs and a per-job quota; calls are logged without secrets or payloads. The user is notified of external API use (services, call counts, cost against quota).

- **D-63** (2026-12-18) The creator's machine is protected like with any other app: a reserved share of CPU, RAM and disk that Crucible never uses (checked against actual host load), a user-adjustable ceiling on Crucible's total use, **Pause** (no new launches or paid calls; running work checkpoints; status shows draining until resources are actually released) and **Stop** (forced containment: VMs terminated, unfinished staging discarded, last save state kept). Hard-limit terminations take the Stop path.
- **D-64** (2026-12-18) With insufficient capacity, work simply runs slower; ordering is an internal optimization, defaulting to longest remaining dependency chain first. If the machine cannot run something at all (a required capability is missing), that is checked against the project's requirements at the start and pointed out to the creator immediately.
- **D-65** (2026-12-18) The hosted version is a paid service. Each project has a hard spending ceiling covering compute, storage, transfer and APIs; charges are reserved before they occur; at the ceiling, jobs are blocked (not failed) and the user is told. Retention costs of protected snapshots are reserved in advance.
- **D-66** (2026-12-18) Storage: a global ceiling per store with an emergency reserve, plus per-project retention and quota. Anything referenced by accepted work, open jobs, trace history, pending checks or recorded decisions is protected; everything else is collected after a grace period with a final reference check. The user may choose to keep items for future projects; kept items are protected and count against their quota. If protected data fills the store, new work is blocked and reported.

- **D-67** (2026-12-18) Local first: the downloadable version is built first, with T's machine (RTX 5060, 32 GB RAM) as the reference. Hosted and hybrid deployments come later through the same runner interface.
- **D-68** (2026-12-18) No automatic paid fallback. A job that can only run on a paid remote runner waits for the creator's authorization, standing (scoped to service, operation, permitted data and spending limit) or per job. Sending more or different data to an already approved service requires renewed authorization.
- **D-69** (2026-12-18) Data leaving the machine (option titled "full visibility and approval"): every outbound transfer, including model and generation APIs in local mode, requires prior creator authorization covering that destination and data scope; a valid standing grant can cover repeated transfers. At project start the creator sees every destination, data category, region and retention where known, estimated volume and estimated cost; outgoing content (prompt text, manifest of file versions) can be inspected before dispatch; a new destination or broader data scope needs fresh approval; declining makes that route unavailable.
- **D-70** (2026-12-18) Generated asset files whose formats can carry scripts (e.g. `.blend`) are treated as executable and opened only inside isolation. The only exception is a data-only conversion (export inside isolation, validate, reconstruct with a pinned trusted operation), qualified separately for each format and operation.

- **D-71** (2026-12-18) Crash safety: Crucible publishes at most one accepted result per logical operation. External effects (paid calls, transfers) are recorded as intent then outcome; after a crash, an operation with intent but no outcome is uncertain and is never blindly retried. Crucible reconciles with the provider (via idempotency keys where supported); otherwise the operation stays blocked and the creator decides. The reserved charge stays held until reconciled, even if the creator abandons the operation.
- **D-72** (2026-12-18) A silent runner is suspect: its publication and API authority are revoked on lease expiry, it stops itself even when offline, capacity is reclaimed only after confirmed teardown, work resumes on a healthy runner from the last save state, a returning runner's results are rejected (kept as evidence), repeat offenders are quarantined, and infrastructure failures don't count against the job's failure allowance.
- **D-73** (2026-12-18) Conflicting test results: acceptance is withheld, both results are kept, and bounded repeats run in fresh environments. Never retry until it passes. Investigation chain (T: important): the orchestrator detects the conflict and runs the repeats; a debugger investigates and classifies the cause with evidence; a defective test goes to the test writer, nondeterministic code to the debugger or a repair assignment to the producing job, and environment drift to runner qualification (that runner's results are excluded until it requalifies); the folder manager is woken only for structural causes. If the cause can't be found within the limit, the result stays unresolved.
- **D-74** (2026-12-18) Damaged history: Crucible starts read-only (no dispatch, publication or deletion), restores the newest verified history snapshot into a separate location, replays only a verified contiguous tail, and reconciles charges and reservations before enabling writes. All data-transfer approvals must be granted again; ordinary restarts keep valid approvals. Files salvaged without trustworthy history go into a new, unverified project. Crucible automatically takes regular consistent snapshots of its own history and keeps several past ones.
- **D-75** (2026-12-18) Rollback repoints folders or features to earlier verified snapshots, moving related pointers atomically and re-verifying everything downstream; history is never rewritten. Payments, transfers and external writes cannot be undone, and the creator is shown which occurred. Backups are self-contained bundles re-verified on restore; off-device backups need D-69 approval.

- **D-76** (2026-12-18) Run outcomes are recorded per phase, each written only by its owner: admission (orchestrator), execution (runner; orchestrator if the runner is gone), verification (checker), publication (orchestrator). Investigations and uncertain external effects are separate records linked by ID that never edit run records. A dead runner's record is closed by the orchestrator, with unavailable measurements recorded as unknown, never zero.
- **D-77** (2026-12-18) Nothing is accepted with missing test results. The checker fixes the required test-case identities before execution; acceptance needs a result for every identity (matched by identity, not count); a missing result is neither pass nor fail, blocks acceptance, and is named and investigated while the other results are kept. T: accepting with missing results "would brick the whole thing".
- **D-78** (2026-12-18) Each role receives evidence sized to its job. Visibility is applied before counting or truncation; shortened views are labeled with the total and a reference; missing (never collected) evidence is flagged separately from shortened evidence; an uncovered requirement is always visible. T: dedicated agents must handle exactly this.
- **D-79** (2026-12-18) The creator's view and controls are defined now as data, the UI later. View: progress per stage and feature, blocked items with reasons, costs against ceilings, data transfers and approvals, pending creator-only decisions, notifications. Controls: Pause, Stop, resource ceilings, approvals and standing authorizations, items kept for future projects.
- **D-80** (2026-12-18) Visual and artistic software (games; websites with visual design) needs more than functional status: the creator must have real influence over artistic results. For games, the asset pipeline stays close to what T described: reference image → image model → parametric three.js code as source of truth → glTF → Blender only bakes detail into textures, never editing geometry; animation as a skeleton-only domain with reference motion from pose estimation and measurable weight criteria (e.g. foot sliding, center of mass), retargeting separate; a screenshot feedback loop for visual checks.

## Parked by T

- **D-33** (2026-12-18) How numbers (thresholds, budgets, counts) are set: no single rule; decided per component.
