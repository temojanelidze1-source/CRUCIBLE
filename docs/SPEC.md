# Crucible — Specification v0.1

Status: **draft for T's approval.**
Every statement carries its basis:
- **[D-xx]**: T's decision (see DECISIONS.md).
- **[DRAFT]**: Claude and ChatGPT converged on it, but T has not explicitly decided it.

On conflict, T's decisions win.

---

## 1. Purpose

Crucible is a general-purpose environment in which LLM agents build software from a creator's requirements [D-02, D-42]. It prevents the failure modes of single-context agents (context overfill, context wipe, task drift, generic "do everything" roles) by:
- encapsulating work;
- defining every job precisely;
- running orchestration as a separate program outside any model's context [D-02, D-10].

Agents are assigned dynamically as the roadmap evolves and as work needs checking [D-02]. Tool environments are spun up on request [D-02]. Multiple models explore multiple approaches [D-02].

Crucible's components are benchmarked [D-06, D-15, D-20]. [DRAFT] Measuring the same work with and without Crucible's structure is a goal of the playground; the MVP that would do this is not chosen.

## 2. Principles

1. **Specialization by transformation, not by title.** Every worker is defined by exactly what it transforms. No generic roles [D-10].
2. **The structure carries the precision.** Specs are generated, checked and refined, so no agent needs to hold the whole project [D-49, D-06].
3. **Encapsulation is non-negotiable.** Projects can only tighten it [D-11].
4. **Build and measure, don't only predict.** Execution evidence drives generation [D-15, D-35]; [DRAFT] for the generation loop in §8.
5. **The project document is the authority.** The system works autonomously to finish it. For technical discoveries, the creator is involved only when the spec can't be finished as written [D-36]. Artistic results in visual software are a separate matter: the creator keeps real influence there [D-80].
6. **Library first.** Search before generating [D-28].

## 3. Core entities

| Entity | Definition |
|---|---|
| Project document | Approved requirements from the survey, including the pitfalls section [D-13] |
| Architecture | Features, toolchains, pipelines and standards generated from the project document; may grow [D-03, D-34] |
| Feature | A responsibility of the software whose parts may be built in several toolchains [D-12] |
| Toolchain environment | An isolated environment defined by its tools, languages, runtimes and formats [D-12] |
| Job | One transformation in one environment, defined by one transformation spec. Repetitive or intensive jobs may be split across parallel agents on the same spec [D-10, D-18, D-24] |
| Transformation spec | The complete definition of a job (§5) [D-10] |
| Artifact | A versioned job output with its producer [D-02, D-19]. [DRAFT] It also carries the development stage it was built for |
| Save state | A snapshot of a job's inputs and outputs [D-19] |
| Pipeline | The DAG of jobs connected by artifacts [D-02] |
| Development stage | A maturity level defined by what must function [D-49, D-34] |

## 4. Roles

| Role | Responsibility | Basis |
|---|---|---|
| Creator | Picks options in the survey, approves the project document, decides project-bricking issues | D-36, D-41 |
| Orchestrator (program) | Runs the pipeline, routes artifacts, enforces rules, keeps records and save states, controls progression, performs structural spec checks | D-02, D-37; [DRAFT] for the scope detail |
| Architect | Runs the survey, decides when it is complete, holds the project goals and documentation, generates the architecture | D-05, D-06, D-41; [DRAFT] for project-wide standards |
| Managers | Write transformation specs and connect jobs; layered; the lowest layer is activated at a job with more than one agent | D-05, D-10, D-24 |
| Workers | Execute one transformation spec, applying their own expertise within that task; scale out for repetitive work | D-10, D-18 |
| Checker | Verifies outputs against acceptance tests, including withheld cases | D-16, D-25 |
| Test writer | Writes and replenishes test cases traced to requirements | D-30 |
| Bug reporter | Produces reproducible bug records | D-07 |
| Debugger | A stronger model deployed after the worker's attempts are exhausted; diagnoses, traces, fixes | D-07, D-22, D-25 |
| Adversarial agent | Attacks outputs to expose failures; placement decided per project | D-27; [DRAFT] for sandbox design |
| Pitfall researcher | Researches known problems per topic during the survey | D-13 |
| Memory manager (component) | Context lifecycle with least-load objective | D-20 |

Manager and worker scope are defined by the project tree (§4a) [D-50].

## 4a. Work structure: the project tree

The work structure **is** the project tree. There are no title-based roles [D-50].

| Level | Owner | Owns |
|---|---|---|
| Solution | Architect | Solution layout, the projects/folders, references between them |
| Folder (C# project / `.csproj` or namespace folder; asset folder for non-code) | Manager | The folder's internal structure, its public interface, its shared files, its specs |
| File (or class, or small group of files) | Worker | The file's implementation, per its transformation spec |

- **The manager is the architect of its own folder:** layout, internal structure, public interface [D-53].
- **Information tiers** [D-82]:
  - **Global** is architect-owned, eligible everywhere and selectively loaded.
  - **Local** is folder-owned.
  - A folder uses its own local, plus controlled inheritance from its ancestors, plus selected global. Never another folder's local.
  - Enforced for code by a dependency gate in every build (Roslyn analyzers, backed by architecture tests), and for agents by context assembly.
- [DRAFT] **Promotion.** A local item another folder needs is promoted: its contract goes to global or to the nearest common parent, and the implementation stays local, through the D-81 chain. Promotion exposes only the necessary contract or shared type; the implementation stays local. The global tier's scope is as decided in D-82 (contracts and shared types, standards, glossary, pitfalls, project document). Its loaded size is measured. Global changes re-verify only affected consumers. Semantic duplicates are detected before promotion.
- **Encapsulation is enforced by the build where the boundary is an assembly** [D-50]:
  - a folder that is its own C# project (`.csproj`) keeps everything `internal` except its declared public interface;
  - references between projects are wired by the architect;
  - crossing such a boundary fails compilation.
- **Project boundaries are an architect decision** made from architecture needs, independent of manager creation [D-82].
- **Same-assembly folders (C#)** [D-82]. C# `internal` restricts access per assembly only, so inside one assembly the required dependency gate is decided: Roslyn analyzers in every build, backed by architecture tests. It fails the build on references the declared structure does not allow. This gate is C#-specific.
- **Non-code folders** [D-82]. Where no qualified dependency gate exists, the boundary is ownership plus mounts only. Mounts control writes; they do not verify asset dependencies. This is recorded as a limitation until a per-stack gate is qualified.
- **Contracts are real code**, e.g. interfaces and DTOs in a contracts project, built first so every worker compiles against them [D-50].
- **Size is counted in the tree:** files and classes per folder, folders per manager. An oversized folder splits into subfolders with their own managers [D-50].
- **Non-code follows the same rule,** e.g. `Assets/Characters/Knight/Mesh`, `Rig`, `Animations/…` [D-50].

Example (order service):
```
Orders.sln                         architect
├── src/Orders.Contracts/          contracts, built first
├── src/Orders.Domain/             manager; Entities/*.cs → workers
├── src/Orders.Api/                manager; Endpoints/*.cs → workers
├── src/Orders.Infrastructure/     manager; Payments/, Email/ → workers
└── tests/Orders.Tests/            test writer, mirrors src/
```

### Architecture and evolution [D-81]
The architect (a stronger model working from a schema) aims to write the complete architecture upfront.
- **Source of precision:** the actual file and type structure, plus the target stack's own required components, types, schemas and validators, not agents' general knowledge.
- **Compatibility with §8:** job specs are still refined progressively (§8, D-49), *within* that upfront architecture.

When the architecture missed something, agents escalate it, and every level validates the escalation [D-83]:
1. **Orchestrator:** revision, scope, evidence, duplicates.
2. **Folder manager:** resolves local problems itself.
3. **Architect:** only changes to structure it owns.
4. **Orchestrator before commit.**

Only confirmed, deduplicated omissions count against the architect.

**What is hidden** [D-83]. Evaluations *of the agent itself* are hidden from that agent: its scores, benchmarks, miss counts, and the mechanics of how its escalations are validated. When reporting a gap, it sees only its report channel and the outcome.

**What is not hidden.** Material needed for the assigned job stays visible under the earlier decisions:
- D-16 public examples;
- D-58 scoped diagnostics;
- for managers, child results under D-06.

Example: an integration manager sees its children's failures, but never its own omission score. D-83 supersedes no earlier visibility decision.

### Features [D-84]
- **A feature is a view over its requirements, owned through the tree.** There is no feature-manager type.
- **Integration obligations** are recorded per stage: requirement IDs, integration spec, owner, and the exact snapshot set. Where no existing folder fits as owner, the architect assigns a concrete integration job or integration folder.
- **Responsibility handoff** (D-76, D-86):
  - the integration folder's manager coordinates the continuous integration checks while parts are written;
  - the independent checker records verification;
  - the orchestrator controls publication;
  - the architect is not involved except for structural escalations.
- **Verification** requires the applicable stage requirements plus integration checks passing on one consistent snapshot set. When any component changes, previous integration evidence becomes historical until the new combination is verified.
- **Artistic approval** (D-80) is tracked separately and owned by the creator.

### Cost [D-85]
- Recorded at the operation that incurred it.
- Predicted from file count and type, toolchain, stage and input size.
- Calibration runs only where uncertainty matters.
- History is shared across projects with permission.

### Managers vs. orchestrator [D-86]
- **Rules go to the orchestrator:** detection, validation, scheduling, enforcement, records.
- **Judgment goes to managers:** decomposition, specs, classifying discovered work, approvals within policy, adequacy of the folder's checks.
- A manager's decisions take effect only after orchestrator validation.

### Orientation [D-87]
Every agent gets a fixed-size, mechanically generated orientation block:
- creator intent, taken from the requirements (independent of the architecture);
- the project in one paragraph;
- the requirement IDs and feature its job serves;
- its data-flow position: producers and consumers by name and interface, plus **what consumers need** from its output, after D-58 visibility is applied and without exposing evaluation checks (e.g. the payment job needs the total the customer confirmed);
- the stage and its definition of done.

Knowing is not permission. Orientation never describes checks, and its effect is measured.

**Bootstrap case.** During the survey (D-41), there is no approved intent and no complete DAG yet, so the D-87 block cannot exist for the survey architect.
- [DRAFT] Fallback: its orientation is the creator's raw answers plus the survey coverage report.
- It switches to D-87 orientation once the project document is approved.
- Open (OPEN.md).

### Discovered work [D-51]
A worker that finds work beyond its spec reports to its folder's manager. The manager decides:
- assign a new file;
- escalate a missing interface to the contracts owner;
- create an experiment job (D-35).

Workers never invent interfaces.

### Shared files [D-52]
Every shared file has exactly one owner, by default the manager of the folder it lives in (this default was part of the option T chose). Examples: dependency-injection registration (`Program.cs`), route tables, configuration, migration ordering.
- Workers never edit shared files. They submit declarations in their output (e.g. "register `CreateOrder` at `POST /orders`").
- The owner applies the declarations, checks for clashes, and builds.

### When managers run [D-53]
Managers do not run continuously. The orchestrator wakes the responsible manager on detected conditions only, and rebuilds it from the folder's records each time:
1. A file required by the tree has no worker.
2. The build fails on an interface mismatch.
3. Declarations clash (route, migration slot, registry key).
4. An acceptance test has no owning folder. This includes the initial decomposition.
5. A folder has several workers needing coordination.
6. A debugger's fix failed.
7. The folder's files are complete: the manager checks the data flow between its files and runs the folder's functional tests before the folder counts as finished.
8. A worker reports discovered work (D-51), including before any build exists.
9. Declarations for a shared file the manager owns are pending (D-52).
10. A package request is pending for the folder (D-60, D-61), including one raised by a bundle probe before any worker exists.

### Finding unplanned work [D-54]
1. **Acceptance tests first, per stage.** Before implementation starts at each development stage, the test writer turns that stage's requirements into executable acceptance tests. Requirements discovered later get their tests before their implementation. This is consistent with progressive precision (D-49).
2. **Walking skeleton.** Each stage starts with the smallest end-to-end build that runs, with stubs, and expands as the stage progresses. Substitutes are recorded with their limitations.
3. **Two maps compared:**
   - responsibility: requirement → test → transformation spec → responsible folder and files;
   - execution: test → executed code paths → actual artifacts consumed, with their versions.

   A test with no responsible owner is missing work, and the architect is woken. A mismatch where an owner does exist is also flagged: the test exercises correctly owned code but consumes a wrong artifact, or runs paths outside its spec. Ownership alone does not prove completeness.
4. **Test results are classified**, so expected failures in unfinished code do not deploy debuggers:
   - passed against implementation;
   - passed against substitute;
   - failed against unfinished code (expected work);
   - failed against finished code (bug);
   - blocked by a prerequisite;
   - no owner;
   - defective test.

## 5. Transformation spec

Every job has a spec containing [D-10, D-18, D-23, D-49]:
- **Inputs:** every required artifact with its format, traceable to the creator's requirements through the architect. Nothing may be missing; a gap is a spec defect.
- **Outputs:** artifacts with formats and their consumers.
- **Environment:** toolchain and version.
- **Allowed tools.**
- **Standards:** project-wide standards that apply, e.g. naming, scale, formats.
- **Acceptance tests:** measurable, including mandatory failure-case tests; some cases withheld [D-16, D-23].
- **Known pitfalls** relevant to the job [D-23].
- **Development stage** the spec is written for [D-49].
- **Library search record:** what was searched, candidates, why used or rejected [D-28].
- **Attempt allowance** and resource budget (values per D-33).

Workers are identified by their transformation, never by a title [D-10]. Examples:
- "rigged biped glTF from mesh glTF + skeleton standard";
- "combat clip glTF + timing data from rigged glTF + clip spec".

## 6. Encapsulation

- **Purpose:** multi-agent assignment without context poisoning [D-04].
- **Projects can only tighten these rules** [D-11].
- **Workers' context comes only from their spec.** A worker's context is assembled from its spec and the artifacts it names. Workers never fetch; missing inputs escalate as spec defects [D-18]. Other roles have their own access rules: survey research, management, and debugger access to save states [D-13, D-19].
- **Test visibility** is defined in the spec: requirements plus example tests are visible; the checker holds withheld cases [D-16].
- **Toolchains are isolated environments.** Parts converge only through finished artifacts [D-12].
- **Debuggers** read within their scope and modify only the failing job [D-19].
- **The memory manager** keeps each context at the least load that still works [D-20]. [DRAFT] It restarts contexts clean when they degrade.
- **Restarts and failures** are counted separately. Both consume the job's resource budget [D-21].
- **Starting context per job type** is tuned by measurement. Completed material drops out unless needed again [D-31].
- [DRAFT] Further rules converged in discussion:
  - effective permissions = project ∩ toolchain ∩ role ∩ job;
  - layers can only narrow;
  - handoffs are typed (verified facts, observed failures, hypotheses, proposed solutions, approved decisions);
  - broader manager responsibilities beyond §4a.
- **The debugger forms its own diagnosis before seeing earlier diagnoses** [D-89].
- **Managers are rebuilt from the folder's records each time they're woken** [D-53].

## 7. Project definition (survey)

1. **Start type.** The creator picks a software type: a preset bundle of facets. Specifications flow out from there, and any facet can be added [D-43].
2. **Involvement setting** [D-44]:
   - *standard*, the default: the creator is asked only when a choice changes user experience, cost, data ownership, privacy or deployment;
   - *detailed*: the creator is asked about every technical consequence.
3. **Prewritten options.** The architect runs the survey within Crucible's prewritten options, and the creator mostly clicks [D-41]. Reference examples resolve ambiguous wording [D-13].
4. **Order.** The survey goes broad to narrow. Core functionality comes before content layers (story, characters, locations), and the document is built up incrementally as answers come in [D-13].
5. **Unlisted questions.** When no option fits, the architect writes the question itself, marked unlisted [D-45]. The gap is logged and classified as one of:
   - a missing option;
   - a missing question;
   - a missing interaction between facets;
   - a new facet.

   The project document keeps the creator's original answer, the architect's interpretation and the resulting requirements as separate records [D-45].
6. **Pitfall research.** Runs per topic and is summarized with sources into the pitfalls section, which is approved with the document [D-13].
7. **Contradictions.** True impossibilities are pointed out to the creator with resolutions; solvable difficulties are handled by the system [D-46].
8. **Stopping condition.** The architect decides when enough has been gathered and points out gaps [D-41].
9. **Approval.** The creator approves the project document [D-41]. [DRAFT] The architect and pitfall researcher are dismissed at that point.

[DRAFT] Facets carry:
- activation conditions;
- creator-facing options;
- engineering implications;
- relationships (requires, excludes, modifies, introduces, constrains);
- pitfalls;
- test categories.

The project document keeps three separate records: the creator's original answer, the architect's interpretation, and the resulting requirements.

## 8. Generation and precision

- **Progressive precision.** Precision builds level by level: architect → managers → worker specs. No agent holds the whole picture [D-49].
- **Growing architecture.** The architecture may grow when tests or benchmark targets can't be met [D-34].
- **Experiment jobs.** Uncertainty becomes experiment jobs whose output is measured knowledge, assigned automatically [D-35].
- **Spec checks.** New specs get a full check before assignment (structure check by the orchestrator, technical review, executable probe where possible); proven specs get a lighter check [D-37].
- [DRAFT] Pipelines are generated from four sources:
  - forward decomposition (what the inputs must undergo);
  - backward decomposition from required functionality (mandatory per feature);
  - independent technical review against discipline templates and pitfalls;
  - execution probes.
- [DRAFT] Specs are judged on three questions:
  - producer feasibility;
  - consumer sufficiency;
  - technical completeness.

## 9. Development stages and lifecycle

- **Stages are defined by function.** Each stage is defined by what must actually work at that stage [D-34]; [DRAFT] for the stage definition fields.
- **Independent features.** Features progress independently, ordered by causality [D-34].
- **Acceptance per stage.** Each stage's own tests decide acceptance, whatever an artifact's origin [D-38].
- **Agent lifecycle.** Assignment, dismissal and reassignment follow stages [D-49].
- [DRAFT] Proposed lifecycle mechanics (all three are draft):
  1. A worker is assigned when its job opens.
  2. It is dismissed as soon as its output is accepted and saved.
  3. A later stage reopens the artifact with a new spec and a fresh worker, starting from the saved state.
- [DRAFT] Default stage set, adapted per project: requirements → technical investigation → prototype → integrated prototype → production → validation → release → maintenance.
- [DRAFT] Carry-over treatments per artifact: retain, refine, replace, retire, defer.
- [DRAFT] Acceptance levels: transformation accepted → interface validated (against a test stand-in) → integration accepted (with real consumers). Outstanding integrations are tracked.

## 10. Verification and benchmarks

- **Checks per requirement.** Every requirement bullet has its own checks; managers read results, not the project [D-06].
- **Acceptance requires execution.** Functional acceptance is decided by executing the produced artifact and comparing the observed results with the expected outputs [D-06, D-15]. Agent assertions and feasibility probes never substitute for verifying the produced artifact.
- **Mandatory failure-case tests**, plus known pitfalls in each spec [D-23].
- **Withheld cases** are kept by the checker and replenished by the test writer [D-16, D-30].
- **Benchmarks** are universal (e.g. functionality under load, size, context load) and project-specific [D-15, D-20].
- **Adversarial testing** is placed per project [D-27].

## 11. Failure handling

1. **Worker attempts.** The worker gets a number of attempts. When to restart clean instead of continuing is set statistically [D-17].
2. **Debugger.** When the attempts are exhausted, a bug report is filed and a stronger model enters as the debugger, recorded separately [D-07, D-22].
3. **Backward tracing.** The debugger traces backward through save states to the first wrong output, fixes it there, and downstream reruns from that checkpoint [D-19].
4. **Verification.** The debugger implements its fix; an independent checker verifies it; bigger changes go up [D-25].
5. **Failed fix.** The unsuccessful debugger is terminated and a fresh manager is assigned [D-07]. The creator is **notified**, and the system keeps trying [D-26]. Notification is not intervention: the creator only decides on project-bricking discoveries [D-36].
6. **Restart.** After about 10 failed rounds, the job restarts from scratch from its last good inputs [D-26].
7. **Learning.** Fixed bugs become permanent checks, rules or library checks, with the creator's permission when this crosses projects [D-29].

## 12. Discoveries and change

- **Discoveries** are resolved by the system. The creator is involved only for project-bricking ones [D-36].
- [DRAFT] Discoveries are classified, impact-assessed (cost computed from save-state dependencies), and only the affected work is revised. Spec versions are pinned per active job; workers never receive changing requirements mid-execution.

## 13. Solution library

- **Contents.** Crucible-made and external code, searchable [D-28].
- **Library first.** Every job searches the library before generating and keeps a search record. Reuse rate is a benchmark [D-28].
- **Trust.** There is no promotion process. A brick is trusted only by passing the current job's tests. On failure, the LLM writes the code and the failure is recorded against that specific brick [D-32].
- **Proven specs.** Specs that worked are uploaded with permission and ranked on a leaderboard by size and load, which models can access when choosing specs [D-39].
- [DRAFT] Library search happens during spec preparation, so selected bricks are part of the spec. This keeps D-28 and D-18 consistent.

## 14. Large artifacts

Multi-gigabyte files must be accounted for [D-08].
- [DRAFT] Content-addressed storage; agents get handles and metadata, never raw files in context.
- [DRAFT] Tools run on the files inside their environments, and checks return fixed-size results with references to the evidence.

## 15. Technology

- **Core:** C#/.NET [D-48].
- **Adapters:** use the languages their tools require, e.g. Python for Blender scripting [D-48].
- **Heavy generation** runs through external APIs [D-14].
- **Agents** run through model APIs now, local models later [D-02].
- **Code execution:** architecture (§16, D-55 to D-57), permissions (§17, D-58 to D-62) resources (§18, D-63 to D-66) location (§19, D-67 to D-70) safety and recovery (§20, D-71 to D-75) and evidence (§21, D-76 to D-79) are decided.

## 16. Execution architecture

- **Capability-based runners** [D-55]. Runners advertise capabilities; specs declare requirements; the orchestrator matches them. No match means the run is blocked, never downgraded. Runners can be local (downloadable app) or hosted (web app backend).
- **Isolation** [D-56]. The goal is to reduce the risk of damage to the host device. Execution of generated code is blocked unless the selected runner provides a VM boundary or an explicitly qualified equivalent. Advertising a capability is not qualification. Plain containers are allowed only for trusted operations that execute no generated code.
- **Attempts and runs** [DRAFT]. Each attempt gets a private workspace with scratch and staging space, created from immutable inputs. Build, probe and test requests are separate runs with their own IDs. Agents never execute anything directly: the orchestrator resolves spec-authorized operations on the trusted side. Only declared inputs are visible. Shared package caches are read-only. Publication goes through the orchestrator.
- **Frozen candidate, clean verification** [D-57]. Outputs are frozen as content-addressed snapshots and tested in a fresh environment. Withheld tests stay outside the worker's environment. Results reference the snapshot, stage, spec, test suite and environment. Downstream jobs consume a specific verified snapshot ID.
- **Reproduction key** [DRAFT]: image digest + input snapshot IDs + operation + dependency lockfiles + runner capability record.

## 17. Permissions

- **Three grants per attempt** [D-58]:

  | Grant | Covers | Enforced by |
  |---|---|---|
  | Visibility | what enters the agent's context | context assembly |
  | Process access | what a run can read, write and reach | VM mounts, egress firewall |
  | Publication | owned outputs and typed reports | orchestrator check |

  The manifest is bound to the attempt, the spec revision and the input snapshots.
- **Revocation** [D-58]. On reassignment, the prior manifest loses all authority. Late results or reports from the old attempt cannot be published, even if their IDs match; they are kept only as historical evidence.
- **Build visibility example.** A worker sees its own file and the interfaces it uses. The build runs in a separate VM against the assembled project inputs. The worker receives only diagnostics scoped to its file, plus interface mismatches [D-58].
- **Role boundaries** [D-59]:
  - test writers never see implementation;
  - managers never edit worker implementation;
  - debuggers trace one edge at a time, and repairs are new assignments to the producing job.
- **Packages** [D-60, D-61]:
  - offline-only, with pinned, verified per-job bundles proven by a clean offline build probe;
  - the folder manager approves requests within project policy, and the orchestrator enforces that policy independently;
  - bundles are versioned with spec revisions, so plan changes are supported.
- **Package request path** [D-60, D-61]:
  1. A missing package, found by a worker or by a bundle probe before any worker is assigned, pauses the affected job at its save state and creates a package request.
  2. The responsible folder manager is woken (§4a, condition 10).
  3. The manager approves or rejects the request within policy, and the orchestrator checks the policy.
  4. The trusted fetch service retrieves the package and verifies it against its lockfile hash. Install hooks and recipes run only inside qualified isolation (D-56).
  5. A revised bundle is built and must pass a clean offline probe.
  6. Only then does the job resume, from its save state, bound to the revised spec revision and inputs under a new manifest (D-58). Approval alone never resumes a job with a stale bundle.
- **External APIs** [D-62]:
  - calls go only through the orchestrator-side proxy, and keys never enter the sandbox;
  - each grant binds an approved operation, its permitted inputs and a per-job quota;
  - the proxy logs every call without secrets or payloads;
  - the user is notified of external API use: services called, call counts, and cost against quota. Notification cadence is open.
- [DRAFT] Full role permission table: Issue #6.

## 18. Resources

- **Creator protection** [D-63]:
  - **Reserved share:** a share of CPU, RAM and disk that Crucible never uses, checked against actual host load before each launch.
  - **Ceiling:** a user-adjustable ceiling on Crucible's total use.
  - **Pause:** immediately prevents new launches and new paid calls; running work is asked to checkpoint; status shows **draining** until resources are actually released.
  - **Stop:** terminates the VMs, discards unfinished staging, preserves the last committed save state.
  - **Hard-limit termination** (timeout, memory, disk) takes the Stop path.
- **Capacity** [D-64]. With insufficient capacity, work runs slower.
- **Feasibility check at project start** [D-64]. Requirements are compared with runner capabilities, and anything the machine can't run at all is reported to the creator immediately.
- **Scheduling** [D-64]. Ordering is internal. The default is longest estimated remaining duration along the dependency chain to the next milestone.
- [DRAFT] Scheduling details:
  - aging against starvation;
  - repairs inherit the urgency of the work they block;
  - GPU work one job at a time within Crucible, checked against the runtime VRAM budget;
  - runs declare resource requests and runners report capacity, with the VM footprint measured, not assumed;
  - admission is atomic, so two runs can't claim the same free memory.
- **Hosted spending** [D-65]:
  - The hosted version is a paid service.
  - Each project has a hard ceiling covering compute, storage, transfer and APIs.
  - Charges are reserved before they occur.
  - Reaching the ceiling blocks work without counting as a failure, and the user is notified.
  - Retention costs of protected snapshots are reserved in advance.
  - [DRAFT] Status name `budget_exhausted`.
- **Storage** [D-66]:
  - A global ceiling per store, with an emergency reserve.
  - Per-project retention and quota.
  - **Protected:** anything referenced by accepted work, open jobs, trace history, pending checks or recorded decisions.
  - **Collection:** everything else is collected after a grace period with a final reference check.
  - **User-kept items:** items the user keeps for future projects are protected and **count against their quota**.
  - **Full store:** if protected data fills the store, new work is blocked and the user gets an explanation of what is occupying the space. No silent eviction, no indefinite wait.
- [DRAFT] Reservation lifecycle: reserve → admit → measure → reconcile → release, with distinct rules for reusable capacity, consumed funds and persistent storage.
- [DRAFT] Outcome states, none consuming a failed-test allowance:
  - `waiting_capacity`
  - `blocked_capability`
  - `budget_exhausted`
  - `resource_exceeded` (demand recorded as a lower bound)

## 19. Location

- **Local first** [D-67]. The downloadable version is built first, on T's machine as the reference. Hosted and hybrid come later through the same runner interface.
- [DRAFT] **Topologies:** local, hosted, hybrid (a runner pool with members in both places). Remote runners connect outbound only.
- **Placement authorization** [D-68]. Technical matching (*can* it run there) and placement authorization (*may* it go there) are separate checks.
  - There is no automatic paid fallback.
  - A job that requires a paid remote runner waits, before any input is uploaded or any spending is committed, until one of two authorizations applies:
    - **per-job approval** for that one job;
    - a **standing approval** scoped to service, operation, permitted data and spending limit, which enables that route for later jobs.
  - Sending more or different data to an approved service needs renewed authorization.
- **Data residency** [D-69]:
  - **Prior authorization.** Every outbound transfer, including model and generation APIs in local mode, requires prior creator authorization covering that destination and data scope. A valid standing grant can cover repeated transfers. Declining makes the route unavailable.
  - **Shown at project start:**
    - every destination;
    - the data categories;
    - region and retention where known;
    - estimated volume;
    - estimated cost.
  - **Inspectable before dispatch:** the actual prompt text and the manifest of file versions.
  - **Fresh approval** is needed for:
    - a new destination;
    - broader data scope at an existing destination.
  - **Not a substitute:** D-62 usage notifications after a call do not replace this check.
- **Executable-capable assets** [D-70]:
  - The original generated script-capable file is always opened inside D-56 isolation.
  - Only validated data exported inside isolation may leave it, and only to a pinned trusted reconstruction operation qualified for that specific format and operation.
  - Qualifying one export, e.g. a mesh export, never authorizes opening the original file outside isolation.
- [DRAFT] **Toolchain distribution.** A signed catalog maps toolchain versions to image digests or local build recipes. Active attempts are pinned to their image. Revoked versions block new runs.
- [DRAFT] **Windows GPU qualification.** Booting, GPU backend access and D-56 isolation are separate claims. The first D-35 experiment after building starts verifies them on T's RTX 5060, with CPU fallback disallowed and isolation recorded separately.

## 20. Safety and recovery

- [DRAFT] **Event log.** The orchestrator's state is an append-only event log, written durably before effects (local-first: SQLite WAL). Recovery replays the log and reconciles runs, VMs and reservations. Idempotency keys identify logical operations.
- **Crash safety** [D-71]:
  - at most one accepted publication per logical operation;
  - external effects are recorded as intent → outcome; after a crash, intent without outcome is `uncertain`;
  - no blind retry: reconcile with the provider, otherwise the operation stays blocked for the creator;
  - the reservation is held until reconciled.
- **Suspect runners** [D-72]:
  - silence means suspect: publication and API authority are revoked on lease expiry;
  - the runner self-stops even when offline; capacity is reclaimed only after confirmed teardown;
  - **resumption** happens from the last committed save state, and only on a healthy, eligible (D-55), authorized runner, respecting Pause/Stop (D-63), placement authorization (D-68) and data authorization (D-69); if no runner qualifies, the work waits;
  - D-71 uncertain operations stay blocked;
  - a returning runner's late results are kept as evidence only;
  - repeat offenders are quarantined;
  - infrastructure losses are excluded from both worker attempts (D-17) and failed-fix rounds (D-26); actual resource consumption is still accounted.
- **Conflicting test results** [D-73]:
  - **Separate path.** This is a separate path from ordinary debugger deployment (§4, §11): conflicting verdicts trigger investigation immediately, without exhausting worker attempts first.
  - **Handling.** Acceptance is withheld, both comparable results are preserved, and bounded repeats run in fresh environments. Never retry until green.
  - **Investigation chain:**
    1. the orchestrator detects the conflict and runs the repeats;
    2. a debugger classifies the cause with evidence;
    3. routing:
       - a defective test goes to the test writer;
       - nondeterministic code goes to the debugger, or to a repair assignment for the producing job;
       - environment drift goes to runner qualification, and that runner's results are excluded until it requalifies.
  - **Non-verdicts.** A disconnected runner or a timeout supplies no functional verdict.
  - **Escalation.** The folder manager is woken only for structural causes; the result stays unresolved at the investigation limit.
- **Damaged history** [D-74]:
  - **Read-only recovery mode:** dispatch, publication and deletion stay disabled throughout recovery.
  - **Restore:** the newest verified history snapshot is restored into a separate location; only a verified contiguous tail is replayed; charges and reservations are reconciled before writes are enabled.
  - **Fresh consent:** after damaged-history recovery, the creator must grant every data-transfer approval again (D-69). Nothing is restored automatically, including for reconciliation requests that would send data. An ordinary restart with intact history keeps valid approvals.
  - **Salvage:** if no trustworthy history remains, only separate unverified salvage into a new project is allowed.
  - **Regular history snapshots:** Crucible takes consistent snapshots of its own history automatically and keeps several past ones.
- **Rollback and backup** [D-75]:
  - **Atomic repointing.** Rollback atomically repoints to earlier verified, compatible snapshots. History is preserved; the rollback itself is an event.
  - **Downstream consistency.** Downstream results must correspond to the restored inputs. If rollback swaps input B back to A, outputs built from B are not re-checked as if they matched A. Either the matching earlier downstream result built from A is restored, or the output is rebuilt against A, then re-verified under D-57.
  - **Irreversible effects.** Payments, transfers and external writes are shown to the creator.
  - **Backups** are self-contained bundles, re-verified by hash on restore. Off-device backups need D-69 approval.
- [DRAFT] **Storage integrity:** atomic writes (temp, fsync, rename); durable-before-reference; in-flight protection from GC; incremental hash scrubbing; corrupted objects quarantined, with dependents marked stale.
- [DRAFT] **Acceptance cases:**
  - power loss after provider acceptance but before the receipt is stored;
  - a disconnected runner returning after reassignment;
  - an older backup containing a since-revoked authorization.

## 21. Evidence

- **Per-phase records** [D-76]:

  | Phase | Owner |
  |---|---|
  | Admission | orchestrator |
  | Execution | runner (orchestrator if the runner is gone) |
  | Verification | checker |
  | Publication | orchestrator |

  Investigations and uncertain effects are linked records and never edit run records. Unknown is never recorded as zero.
- **Authority** [D-76]. The runner attests execution, the checker evaluates, the orchestrator decides publication, and evidence agents (D-78) prepare views without authority to rewrite any verdict. Separately: a hash proves the bytes are unchanged, not that a report is truthful.
- **Completeness** [D-77]:
  - Before execution, the checker fixes the required test-case identities, bound to the D-57 snapshot, stage, spec revision, test suite and environment.
  - Acceptance needs a result for every identity, matched by identity, not count.
  - A missing result is neither pass nor fail. It blocks acceptance, and each missing case is named and investigated, while all received results are preserved.
  - Duplicates or skips without a verdict never satisfy a required identity, e.g. case 39 reporting twice while case 40 is missing.
- **Role views** [D-78]:
  - **Visibility first.** Visibility is applied before counting, ranking or truncating. Totals and references cover only evidence the recipient may access.
  - **Labeling.** Shortened views are labeled with that scoped total and a reference. Incomplete capture is flagged separately, and its total may be unknown.
  - **Uncovered requirements** always reach an authorized responsible role, without disclosing withheld cases to the worker.
  - **No effect on verdicts.** A partial view never changes the checker's completeness decision.
  - **Evidence agents.** Views are handled by dedicated evidence agents (§21a).
- **Creator view and controls** [D-79]. Defined as data now; the UI is open.
  - **View:**
    - progress per stage and feature;
    - blocked items with reasons;
    - costs against ceilings;
    - data transfers and approvals;
    - pending creator-only decisions;
    - notifications.
  - **Controls:**
    - Pause, Stop;
    - resource ceilings;
    - approvals and standing authorizations;
    - items kept for future projects.
- **Artistic authority** [D-80]. For visual and artistic software (games; websites with visual design), a functionally passing result can still need creator input. The creator has real influence over artistic results. This is separate from D-36, which limits creator involvement in *technical* discoveries.
- **Game asset pipeline** [D-80]:
  - reference image → image model → parametric three.js code as the source of truth for geometry → glTF;
  - Blender only bakes detail into textures, never editing geometry;
  - a skeleton-only animation pipeline, with reference motion from pose estimation and measurable weight criteria (e.g. foot sliding, center of mass); retargeting is separate;
  - a screenshot feedback loop for visual checks.
- **Open:** where the review gates sit (games and visual websites) and how creator choices revise specs (OPEN.md).
- [DRAFT] **Bounded records:** manifests, per-case results and evidence indexes live in storage; the record holds digests, references, counts and a summary.
- [DRAFT] **Formats:** TRX/JUnit (tests), SARIF (diagnostics; a common format across disciplines), Cobertura (coverage), JSON (benchmarks).
- [DRAFT] **Diagnostic grouping** is by deterministic signature, which is not proof of a common cause.

## 21a. Evidence agent

D-88 to D-92 settle the role's responsibilities and policies. The exact input/output schema, environment and caching mechanics remain proposals, marked [DRAFT] below.

- **Two sections per view** [D-88]:
  - **Factual**, rendered mechanically by the orchestrator: excerpts, required items, totals, case identities, conflict pairs.
  - **Interpretation**, written by the evidence agent: ranking, grouping, mapping, labeled hypotheses.

  The agent cannot author or alter facts, and cannot change verdicts.
- **Worker views are observation-only** [D-89]:
  - exact scoped diagnostics;
  - visible expected vs. actual values;
  - for a *completed* withheld test that failed, only the authorized requirement-level information;
  - "verification incomplete" is reserved for *missing* evidence.

  Inferred file mappings, causal groups and hypotheses stay out of worker views, and out of the debugger's independent first pass. A conflicting verdict still triggers immediate investigation (D-73).
- **Mandatory pages** [D-90]:
  - deterministic, owned by the orchestrator, and never reordered by ranking;
  - delivery is tracked per assignment and evidence revision under the current grant, the fallback included;
  - delivery is complete only when every page has been delivered once. Example: page 2 arriving twice while page 3 is absent is still incomplete;
  - a budget too small for the required items triggers paging, not a retry or silent omission;
  - completion clears only the delivery blocker.
- **Failure policy** [D-91]:
  - one retry, for a repairable defect, while the same scoped input is still authorized;
  - if the retry fails, a mechanical view is rendered;
  - if the grant is revoked or the inputs change, the old view is discarded and revalidated before anything is rendered, the fallback included;
  - with no current grant, nothing is delivered. Example: a reassigned worker never receives its predecessor's diagnostics through a delayed fallback;
  - no extra visibility is granted to fix a view, and a failed view has no effect on verdicts or wake-ups.
- **Model tier** [D-92]:
  - a cheaper model is allowed only if benchmarks **per role** show equal downstream outcomes;
  - evidence for worker views doesn't authorize a cheaper model for debugger views;
  - automatic switch-back if quality drops.
- [DRAFT] **Transformation spec:**
  - input: the visibility-scoped evidence index, bounded run records, consumer role and budget, the orchestrator's required items and totals;
  - no execution, no network;
  - output: a schema-versioned view.
- [DRAFT] **Generation and caching.** Views are generated on demand and cached by evidence revision, grant, spec revision, role, investigation phase, budget and view-policy version, rechecked at delivery. A debugger's stage-two view never appears during its first pass. Remote summarizers need D-69 authorization.
