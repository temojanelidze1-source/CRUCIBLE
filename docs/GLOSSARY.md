# Glossary

Crucible uses standard software-engineering vocabulary (D-09). Earlier working terms (module, domain, node) are retired.

This file defines terms only. Whether a mechanism described here is decided or still a draft is governed by the [D-xx] / [DRAFT] tags in SPEC.md.

| Term | Meaning in Crucible |
|---|---|
| **Creator** | The person whose software Crucible builds. In this project, T. |
| **Project document** | The approved requirements specification produced by the survey (a GDD for games). The authority for autonomous development. |
| **Survey** | The guided requirements-gathering process the architect runs with the creator. |
| **Facet** | A technical aspect of software (e.g. UI, real-time, persistence, concurrency, hardware access). Surveys are assembled from facets; a software type is a preset bundle of facets. |
| **Pitfalls section** | Part of the project document: summarized known problems for each topic, with sources. |
| **Architecture** | The project's generated structure: features, toolchains, pipelines and their connections. May grow during development. |
| **Feature** | A responsibility of the software (e.g. "knight enemy", "checkout") whose parts may be produced in several toolchains. |
| **Toolchain / environment** | An isolated execution environment defined by its languages, runtimes, tools and file formats (e.g. C++ engine build, Blender headless, .NET SDK). |
| **Job** | One transformation in one environment, defined by one transformation spec. May be split across parallel agents on the same spec. |
| **Transformation spec** | The full definition of a job: inputs, outputs, environment, allowed tools, standards, acceptance tests, known pitfalls, development stage. |
| **Artifact** | A versioned output of a job, stored with its producer (stage tagging: draft). |
| **Save state** | A snapshot of a job's inputs and outputs, used for recovery and backward tracing. |
| **Pipeline / dependency graph** | The data flow (a DAG) of jobs passing artifacts to each other. |
| **Development stage** | A maturity level a feature must reach (e.g. greybox, vertical slice, production), defined by what must actually function. |
| **Acceptance tests** | The measurable pass/fail checks a job's output must pass. Some cases may be withheld from the worker. |
| **Benchmark** | A measurement under defined conditions. Universal (all projects) or project-specific. |
| **Orchestrator** | The program (not an LLM) that runs the pipeline, enforces rules, routes artifacts, keeps records and controls progression. |
| **Architect** | The top management agent: runs the survey, generates architecture and project-wide standards. |
| **Manager** | A management agent that writes transformation specs and connects jobs. Management is layered; the lowest layer is activated at a job with more than one agent. |
| **Worker** | An agent executing a job's transformation spec. Identified by its transformation, never by a job title. |
| **Checker** | An agent or program verifying outputs against acceptance tests. |
| **Test writer** | An agent writing and replenishing acceptance test cases, including withheld ones. |
| **Bug reporter** | Turns an observed failure into a reproducible bug record. |
| **Debugger** | A stronger agent deployed after a worker's attempts are exhausted; diagnoses and fixes. |
| **Adversarial agent** | Attacks outputs to expose failures. Placement decided per project; sandbox design open. |
| **Memory manager** | The component managing each agent's context lifecycle: assemble, monitor, renew, retire. |
| **Experiment job** | A job whose output is measured knowledge that resolves a technical uncertainty. |
| **Solution library** | A searchable store of reusable building blocks (Crucible-made and external code), reusable specs, checks and procedures. |
| **Discovery** | A new requirement, limitation, defect or opportunity found during development. |
