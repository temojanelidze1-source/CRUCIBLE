# Open items

Unresolved questions, parked topics and outstanding decisions. Each needs discussion (Issue) and then T's decision.

## Parked topics (need a discussion round)

1. **Code execution** (D-15; architecture decided in D-55 to D-57). Permissions decided in D-58 to D-62; resources in D-63 to D-66. Remaining steps: location (including which deployment modes to support), safety and recovery, evidence. Environments per toolchain; who can run what; result format (fixed-size result + evidence references); resource limits (CPU, RAM, GPU as an exclusive queued resource, disk, time); sandboxing of generated code; reproducibility; where execution physically runs (T's PC: RTX 5060 8 GB VRAM, 32 GB RAM; cloud; or mixed).
2. **Generation precision**: how specs gain precision level by level; where expert pipeline knowledge comes from (discipline templates in the library, research at blueprint time, or both). Partly converged as drafts — see SPEC §8.
3. **Remaining management detail** (scope decided in D-50 to D-54):
   - how isolation is enforced for namespace folders inside one assembly and for non-code asset folders (C# `internal` only enforces per assembly);
   - the exact boundary between manager and orchestrator duties;
   - how features that span several folders (e.g. "knight enemy", "checkout") are tracked across the tree;
   - cost estimation per file or unit type, including cross-project cost history and calibration on a project's first unit. Proposed, not decided.
4. **Development stages chart**: the combined lifecycle + agent activity chart exists in chat; it needs a version in the repo. Other views (feature progression, technical transformations, recovery and change) follow later.

## Questions not yet decided

- How contradictory creator answers are handled during the survey beyond D-46 (classification details).
- Contract/interface versioning strategy.
- How budgets are set and what an overrun triggers (related to D-33).
- Merge conflicts between parallel workspaces.
- Default development stage set (draft defaults in SPEC §9).
- Facet catalog: initial facets, relationships between facets, maintenance.
- MVP: **not chosen.**

## Parked by T

- D-33: how numbers are set — per component, when each component is specified.
