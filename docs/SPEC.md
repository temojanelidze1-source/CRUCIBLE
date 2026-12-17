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

Crucible is also a measurement platform: the same work can be measured with and without its structure, and its components are benchmarked [D-02, D-15, D-20].

## 2. Principles

1. **Specialization by transformation, not by title.** Every worker is defined by exactly what it transforms. No generic roles [D-10].
2. **The structure carries the precision.** Specs are generated, checked and refined, so no agent needs to hold the whole project [D-49, D-06].
3. **Encapsulation is non-negotiable.** Projects can only tighten it [D-11].
4. **Build and measure, don't only predict.** Execution evidence drives generation [D-15, D-35]; [DRAFT] for the generation loop in §8.
5. **The project document is the authority.** The system works autonomously to finish it; the creator is involved only when it can't be finished as written [D-36].
6. **Library first.** Search before generating [D-28].

## 3. Core entities

| Entity | Definition |
|---|---|
| Project document | Approved requirements from the survey, including the pitfalls section [D-13] |
| Architecture | Features, toolchains, pipelines and standards generated from the project document; may grow [D-03, D-34] |
| Feature | A responsibility of the software whose parts may be built in several toolchains [D-12] |
| Toolchain environment | An isolated environment defined by its tools, languages, runtimes and formats [D-12] |
| Job | One transformation, one worker, one environment [D-10] |
| Transformation spec | The complete definition of a job (§5) [D-10] |
| Artifact | A versioned job output, carrying its producer and development stage [D-38]; [DRAFT] for the stage tag |
| Save state | A snapshot of a job's inputs and outputs [D-19] |
| Pipeline | The DAG of jobs connected by artifacts [D-02] |
| Development stage | A maturity level defined by what must function [D-49, D-34] |

## 4. Roles

| Role | Responsibility | Basis |
|---|---|---|
| Creator | Picks options in the survey, approves the project document, decides project-bricking issues | D-36, D-41 |
| Orchestrator (program) | Runs the pipeline, routes artifacts, enforces rules, keeps records and save states, controls progression, performs structural spec checks | D-02, D-37; [DRAFT] for the scope detail |
| Architect | Runs the survey, generates architecture and project-wide standards, decides when the survey is complete | D-05, D-41 |
| Managers | Write transformation specs and connect jobs; layered; the lowest layer is activated at a job with more than one agent | D-05, D-10, D-24 |
| Workers | Execute one transformation spec, applying their own expertise within that task; scale out for repetitive work | D-10, D-18 |
| Checker | Verifies outputs against acceptance tests, including withheld cases | D-16, D-25 |
| Test writer | Writes and replenishes test cases traced to requirements | D-30 |
| Bug reporter | Produces reproducible bug records | D-07 |
| Debugger | A stronger model deployed after the worker's attempts are exhausted; diagnoses, traces, fixes | D-07, D-22, D-25 |
| Adversarial agent | Attacks outputs in a sandbox; placement per project | D-27 |
| Pitfall researcher | Researches known problems per topic during the survey | D-13 |
| Memory manager (component) | Context lifecycle with least-load objective | D-20 |

Open: exact management tiers and manager scope (OPEN.md).

## 5. Transformation spec

Every job has a spec containing [D-10, D-18, D-23, D-49]:
- **Inputs:** every required artifact with its format. Nothing may be missing; a gap is a spec defect.
- **Outputs:** artifacts with formats and their consumers.
- **Environment:** toolchain and version.
- **Allowed tools.**
- **Standards:** project-wide standards that apply, e.g. naming, scale, formats.
- **Acceptance tests:** measurable, including mandatory failure-case tests; some cases withheld [D-16, D-23].
- **Known pitfalls** relevant to the job [D-23].
- **Development stage** the spec is written for [D-49].
- **Library search record:** what was searched, candidates, why used or rejected [D-28].
- **Attempt allowance** and resource budget (values per D-33).

Workers are named by their transformation (e.g. "biped rigger", "combat clip animator"), never by titles [D-10].

## 6. Encapsulation

- **Purpose:** multi-agent assignment without context poisoning [D-04].
- **Projects can only tighten these rules** [D-11].
- **Context comes only from the spec.** An agent's context is assembled from its spec and the artifacts it names. Workers never fetch; missing inputs escalate as spec defects [D-18].
- **Test visibility** is defined in the spec: requirements plus example tests are visible; the checker holds withheld cases [D-16].
- **Toolchains are isolated environments.** Parts converge only through finished artifacts [D-12].
- **Debuggers** read within their scope and modify only the failing job [D-19].
- **The memory manager** keeps each context at the least load that still works, and restarts contexts clean when they degrade. Restarts are counted separately from failures [D-20, D-21].
- **Starting context per job type** is tuned by measurement. Completed material drops out unless needed again [D-31].
- [DRAFT] Further rules converged in discussion:
  - effective permissions = project ∩ toolchain ∩ role ∩ job;
  - layers can only narrow;
  - handoffs are typed (verified facts, observed failures, hypotheses, proposed solutions, approved decisions);
  - the debugger forms its own diagnosis before seeing earlier diagnoses;
  - managers are stateless, rebuilt from records per decision.

## 7. Project definition (survey)

1. **Start type.** The creator picks a software type: a preset bundle of facets. Specifications flow out from there, and any facet can be added [D-43].
2. **Involvement setting.** The creator picks *standard* (asked only when a choice changes user experience, cost, data ownership, privacy or deployment) or *detailed* [D-44].
3. **Prewritten options.** The architect runs the survey within Crucible's prewritten options, and the creator mostly clicks [D-41]. Reference examples resolve ambiguous wording [D-13].
4. **Unlisted questions.** When no option fits, the architect writes the question itself, marked unlisted, and the gap is logged [D-45].
5. **Pitfall research.** Runs per topic and is summarized with sources into the pitfalls section [D-13].
6. **Contradictions.** True impossibilities are pointed out to the creator with resolutions; solvable difficulties are handled by the system [D-46].
7. **Stopping condition.** The architect decides when enough has been gathered and points out gaps [D-41].
8. **Approval.** The creator approves the project document. Architect and pitfall researcher are then dismissed [D-41]; [DRAFT] for the dismissal timing.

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
- **Agent lifecycle.** Assignment, dismissal and reassignment follow stages [D-49]:
  - [DRAFT] a worker is assigned when its job opens;
  - it is dismissed as soon as its output is accepted and saved;
  - a later stage reopens the artifact with a new spec and a fresh worker, starting from the saved state.
- [DRAFT] Default stage set, adapted per project: requirements → technical investigation → prototype → integrated prototype → production → validation → release → maintenance.
- [DRAFT] Carry-over treatments per artifact: retain, refine, replace, retire, defer.
- [DRAFT] Acceptance levels: transformation accepted → interface validated (against a test stand-in) → integration accepted (with real consumers). Outstanding integrations are tracked.

## 10. Verification and benchmarks

- **Checks per requirement.** Every requirement bullet has its own checks; managers read results, not the project [D-06].
- **Mandatory failure-case tests**, plus known pitfalls in each spec [D-23].
- **Withheld cases** are kept by the checker and replenished by the test writer [D-16, D-30].
- **Benchmarks** are universal (e.g. functionality under load, size, context load) and project-specific [D-15, D-20].
- **Adversarial testing** is placed per project [D-27].

## 11. Failure handling

1. **Worker attempts.** The worker gets a number of attempts. When to restart clean instead of continuing is set statistically [D-17].
2. **Debugger.** When the attempts are exhausted, a bug report is filed and a stronger model enters as the debugger, recorded separately [D-07, D-22].
3. **Backward tracing.** The debugger traces backward through save states to the first wrong output, fixes it there, and downstream reruns from that checkpoint [D-19].
4. **Verification.** The debugger implements its fix; an independent checker verifies it; bigger changes go up [D-25].
5. **Failed fix.** The creator is notified and the system keeps trying, with a new manager reassessing [D-07, D-26].
6. **Hard limit.** At about 10 failed rounds, the job restarts from scratch from its last good inputs [D-26].
7. **Learning.** Fixed bugs become permanent checks, with permission when crossing projects [D-29].

## 12. Discoveries and change

- **Discoveries** are resolved by the system. The creator is involved only for project-bricking ones [D-36].
- [DRAFT] Discoveries are classified, impact-assessed (cost computed from save-state dependencies), and only the affected work is revised. Spec versions are pinned per active job; workers never receive changing requirements mid-execution.

## 13. Solution library

- **Contents.** Crucible-made and external code, searchable [D-28].
- **Library first.** Every job searches the library before generating and keeps a search record. Reuse rate is a benchmark [D-28].
- **Trust.** There is no promotion process. A brick is trusted only by passing the current job's tests; on failure the LLM writes the code and the failure is noted [D-32].
- **Proven specs.** Specs that worked are uploaded with permission, ranked on a leaderboard by size and load [D-39].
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
- **Code execution** design is open (OPEN.md).
