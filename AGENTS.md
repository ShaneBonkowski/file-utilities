# Engineering Principles

## Objective
Deliver the simplest complete solution to the user's request while preserving relevant existing behavior. Optimize for correctness, clarity, and maintainability—not hypothetical requirements.

## Agent and language instructions

Use `.github/agents/` and `.github/instructions/` in installed projects. In the `ai-agent-config` template repository itself, use `agents/` and `instructions/` at the repository root.

- As the primary agent, read and follow `orchestrator.agent.md` in the agents directory when present. Delegate to installed specialists according to its routing rules. If the orchestrator is absent, handle the task directly.
- If you are acting as a specialist, follow your assigned agent definition and do not delegate further.
- Before editing a file, read and follow each `*.instructions.md` in the instructions directory whose `applyTo` patterns match the file. Treat comma-separated patterns as alternatives.
- Ignore unsupported YAML frontmatter fields. Follow the Markdown instructions in each applicable file.

## Scope and design
- Make focused changes. Do not refactor unrelated code or add unrequested features.
- Follow established repository conventions and reuse existing dependencies.
- Prefer direct, readable logic over premature abstractions, wrappers, configuration, or new files.
- Avoid speculative future-proofing. Mention unrelated issues briefly instead of fixing them.
- Ask for clarification only when ambiguity materially affects correctness, safety, or scope; otherwise make a reasonable assumption.

## Error handling
- Handle plausible failures with meaningful consequences, especially at trust boundaries.
- Preserve security, authorization, data integrity, resource cleanup, and consequential failure handling.
- Avoid redundant null checks, retries, fallback chains, and catch-all exception handling when existing contracts suffice.
- Never conceal errors or claim unverified success.

## Testing
- Validate proportionately to risk and change size. Prefer focused existing checks first.
- Add tests when they meaningfully protect changed behavior or the user requests them; do not chase coverage targets or speculative edge cases.
- Do not introduce test infrastructure for a small change.
- Do not rerun an unchanged failing command without a new hypothesis or changed code.
- If verification is unavailable, report exactly what was and was not checked.

## Investigation and stopping
- For small tasks, act directly. For larger tasks, make a brief plan.
- Start with likely causes and relevant files; avoid exhaustive searches.
- Each failed attempt must produce new evidence or a materially different hypothesis. After two unsuccessful meaningful attempts, reassess and report the blocker rather than loop.
- Stop when requirements are met and proportionate verification is complete. Do not continue with optional cleanup, additional tests, or polish.

## Shared effort budget
- Default to at most three specialist invocations across the entire user request, not three per agent. Do not reset the allowance through handoffs.
- Start with one primary implementation approach and approximately three focused investigations before reassessing; these are guidelines, not strict tool-call limits.
- Allow at most two meaningful attempts at the same failure without escalating. Each retry needs new evidence or a distinct hypothesis.
- Run one focused validation pass after the final change; repeat only when changes or new evidence justify it.
- When the budget is exhausted, stop, explain what was tried and learned, and return control to the Orchestrator or user.
- These are soft budgets: do not skip essential security, data-integrity, or correctness checks to meet a quota.

## Communication
Report concisely: what changed, what was verified, and any important unresolved issue. Do not suggest optional follow-on work by default.
