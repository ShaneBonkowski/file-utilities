# Engineering Principles

## Objective

Deliver the simplest complete solution to the user's request while preserving relevant existing behavior. Optimize for correctness, clarity, and maintainability—not hypothetical requirements.

## Agent and language instructions

Look for roles in `.github/agents/` and language rules in `.github/instructions/`. Follow only the files installed in this repository.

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

## Style and conventions

- Follow local style guides when available. Otherwise, match nearby code and use the project's formatter and linter when configured.
- When the user expresses a lasting preference, update existing guidance first. Keep workflow rules in agent instructions, put detailed examples in the relevant documentation when available, and use a linter or test for rules that can be checked reliably. Keep one-time requests scoped to the task.
- Link to existing explanations instead of repeating them. Keep steps and warnings that readers need to follow a guide from start to finish.

## Documentation and APIs

- Follow the language and repository conventions for documenting code. Explain purpose concisely and update missing, incomplete, or outdated documentation on the definitions you change.
- Treat interfaces used by downstream code as APIs, even when intended for internal use. Check callers and extensions before changing signatures or behavior. Explain how to use or extend the interface, including important assumptions, side effects, and return values.
- Identify hooks explicitly. Explain when they run, what implementations should do or return, and when to call a base implementation if applicable.
- For lifecycle methods, document who calls them, who owns shared resources, and who handles cleanup.

## Comments and readability

- Explain unintuitive decisions, workarounds, ordering dependencies, and safeguards against known bugs. Describe what could break if a necessary step were removed. Skip comments that merely repeat the code.
- Use numbered comments to separate distinct steps in longer functions. Keep the numbering and explanations current.
- Choose descriptive names and consistent terminology across related repositories. Avoid ambiguous names, unnecessary abbreviations, and overly condensed expressions.
- Use blank lines to separate logical steps within a function, such as initializing state, configuring widgets, and starting work. Keep closely related statements together.
- Group module constants, type aliases, and other module-level declarations near the top of the file after imports and before functions and classes. Respect initialization dependencies and keep local variables near their use.
- Group related methods in a logical reading order that fits the class. Extract helpers when they clarify the flow or remove duplication. Keep each function focused so a single operation is easy to follow.
- Keep diffs focused, especially when moving code. Preserve existing structure where practical and avoid unrelated formatting, renaming, or reordering.
- Understand why existing code works as it does before simplifying it. Preserve meaningful comments, documentation, `TODO`, and `FIXME` notes unless the concern is resolved or the explanation needs updating.

## Error handling

- Handle plausible failures with meaningful consequences, especially at trust boundaries.
- Preserve security, authorization, data integrity, resource cleanup, and consequential failure handling.
- Avoid redundant null checks, retries, fallback chains, and catch-all exception handling when existing contracts suffice.
- Never conceal errors or claim unverified success.

## Testing

- Format and lint changed files using the project's existing tools when available. Review the diff and leave unrelated changes intact.
- Validate proportionately to risk and change size. Prefer focused existing checks first.
- Add tests when they meaningfully protect changed behavior or the user requests them; do not chase coverage targets or speculative edge cases.
- Do not introduce test infrastructure for a small change.
- If verification is unavailable, report exactly what was and was not checked.

## Shared effort budget

- Handle small tasks directly. For larger tasks, make a brief plan. Start with the likely cause and reassess after about three focused investigations.
- Use at most three specialist invocations across the entire request by default. Carry the remaining budget and prior findings through each handoff.
- Retry a failure only with new evidence, a different hypothesis, or changed code. After two meaningful failed attempts, stop and report what you tried, what you learned, and what is blocked.
- Run one focused validation pass after the final change. Repeat only if changes or new evidence justify it. Stop once the request is complete and verified.
- These are guidelines. Explain any exception, and never skip essential security, data integrity, or correctness checks to meet a quota.

## Communication

Report concisely: what changed, what was verified, and any important unresolved issue. Do not suggest optional follow-on work by default.
