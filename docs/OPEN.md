# Open items

Unresolved questions, parked topics and outstanding decisions. Each needs discussion (Issue) and then T's decision.

## Parked topics (need a discussion round)

1. **Code execution** (D-15). Decided policies: architecture (D-55 to D-57), permissions (D-58 to D-62), resources (D-63 to D-66), location (D-67 to D-70), safety and recovery (D-71 to D-75), evidence (D-76 to D-79). All six execution steps are decided. Unresolved details within the decided steps:
   - implementation of the reservation lifecycle and outcome states (SPEC §18 drafts);
   - **hosted retention funding:** what happens when advance funding for protected or user-kept data runs out. D-65 requires a hard ceiling and D-66 protects the data, so the funding period and renewal behavior stay open. Neither unapproved charges nor deletion is assumed.
2. **Generation precision**: how specs gain precision level by level; where expert pipeline knowledge comes from (discipline templates in the library, research at blueprint time, or both). Partly converged as drafts — see SPEC §8.
3. **Remaining management detail** (scope decided in D-50 to D-54):
   - how isolation is enforced for namespace folders inside one assembly and for non-code asset folders (C# `internal` only enforces per assembly);
   - the exact boundary between manager and orchestrator duties;
   - how features that span several folders (e.g. "knight enemy", "checkout") are tracked across the tree;
   - cost estimation per file or unit type, including cross-project cost history and calibration on a project's first unit. Proposed, not decided.
4. **Development stages chart**: the combined lifecycle + agent activity chart exists in chat; it needs a version in the repo. Other views (feature progression, technical transformations, recovery and change) follow later.

5. **Evidence agent role** (D-78): its transformation spec. Inputs: raw evidence references within the consumer's visibility. Output: per-role views. Checked against the mechanical rules (visibility first, labeled truncation, missing vs. truncated, uncovered requirements visible).
6. **Artistic review and creator influence** (D-80): where art review gates sit in the asset and animation pipeline (concept variants, style reference approval, turntable and animation previews) and how creator choices become spec changes; the equivalent for visual web design.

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
