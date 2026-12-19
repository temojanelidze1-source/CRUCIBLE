# Open items

Unresolved questions, parked topics and outstanding decisions. Each needs discussion (Issue) and then T's decision.

## Parked topics (need a discussion round)

1. **Code execution** (D-15). Decided policies: architecture (D-55 to D-57), permissions (D-58 to D-62), resources (D-63 to D-66), location (D-67 to D-70), safety and recovery (D-71 to D-75), evidence (D-76 to D-79). All six execution steps are decided. Unresolved details within the decided steps:
   - implementation of the reservation lifecycle and outcome states (SPEC §18 drafts);
   - **hosted retention funding:** what happens when advance funding for protected or user-kept data runs out. D-65 requires a hard ceiling and D-66 protects the data, so the funding period and renewal behavior stay open. Neither unapproved charges nor deletion is assumed.
2. **Generation precision**: decided in D-81 (structure, target-stack schemas and validators; architect upfront, evolution as fallback).
3. **Management detail**: decided in D-82 to D-87.
4. **Development stages chart**: the combined lifecycle + agent activity chart exists in chat; it needs a version in the repo. Other views (feature progression, technical transformations, recovery and change) follow later.

5. **Evidence agent role** (D-78): its transformation spec. Inputs: raw evidence references within the consumer's visibility. Output: per-role views. Checked against the mechanical rules (visibility first, labeled truncation, missing vs. truncated, uncovered requirements visible).
6. **Artistic review and creator influence** (D-80): where art review gates sit in the asset and animation pipeline (concept variants, style reference approval, turntable and animation previews) and how creator choices become spec changes; the equivalent for visual web design.

7. **Orientation bootstrap** (D-87): the survey architect has no approved intent or complete DAG yet. Proposed fallback (draft): the creator's raw answers plus the survey coverage report.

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
