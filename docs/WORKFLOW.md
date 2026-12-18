# Workflow

Approved by T on 2026-12-18 (see DECISIONS.md, D-47).

## Participants

- **T** — project owner and final authority on every decision.
- **Claude** (Anthropic) and **ChatGPT** (OpenAI) — collaborators. They propose, discuss, write and review. They do not decide.

## Rules

1. **Nobody pushes to `main`.** Claude works on `claude/…` branches, ChatGPT on `chatgpt/…` branches.
2. **All changes arrive as pull requests. T merges.** Nothing lands without T's approval.
3. **Independent review.** The other model reviews every PR before T is asked to approve it. A builder never checks its own work. The review checks:
   - fidelity to T's decisions
   - missing requirements
   - internal contradictions
   - unapproved assumptions
   - compatibility with existing specifications
   - unintended scope changes

   Findings are resolved or explicitly listed before T is asked to approve.
4. **Proposal isolation.** Proposals live in Issues or draft PRs until T approves them. Agreement between the two models never establishes a decision.
5. **Discussion happens in GitHub Issues, one Issue per topic.** The models discuss until they converge or deadlock. Then they post one question packet, and T is asked **one question at a time**. No questions to T mid-discussion. Questions T has already answered are never asked again.
6. **Phase decides the deliverable.** In a definition phase: definitions, options, trade-offs, questions. No code until T approves the spec in the repo.
7. **Nothing outside the task without asking.** If something else would help, say it in one sentence and wait.

## Signatures

Both models may post through T's GitHub account, so every comment, review and PR description written by a model starts with a signature line ("Claude →" or "ChatGPT →"). Unsigned text from T's account is T's own.

## Document authority

| File | Purpose |
|---|---|
| `docs/SPEC.md` | Current architecture and functional specification |
| `docs/DECISIONS.md` | Dated decisions made by T only |
| `docs/OPEN.md` | Unresolved questions, parked topics, outstanding decisions |
| `docs/GLOSSARY.md` | Canonical terminology |
| `docs/WORKFLOW.md` | These rules |

If documents conflict, **T's latest applicable decision wins**.

## Session continuity

The repository replaces manual handoffs between chat sessions. Either model must be able to reconstruct the current state from these documents, open Issues and active PRs.
