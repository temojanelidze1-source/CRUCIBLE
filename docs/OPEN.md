# Open items

Unresolved questions, parked topics and outstanding decisions. Each needs discussion (Issue) and then T's decision.

## Parked topics (need a discussion round)

1. **Code execution** (D-15). Environments per toolchain; who can run what; result format (fixed-size result + evidence references); resource limits (CPU, RAM, GPU as an exclusive queued resource, disk, time); sandboxing of generated code; reproducibility; where execution physically runs (T's PC: RTX 5060 8 GB VRAM, 32 GB RAM; cloud; or mixed).
2. **Generation precision**: how specs gain precision level by level; where expert pipeline knowledge comes from (discipline templates in the library, research at blueprint time, or both). Partly converged as drafts — see SPEC §8.
3. **Management layer detail**: exact tiers below the architect; whether a manager owns a feature chain or a toolchain (asked, not answered); manager vs orchestrator boundary.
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
