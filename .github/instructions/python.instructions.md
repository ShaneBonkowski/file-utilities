---
name: Python conventions
applyTo: "**/*.py"
---

# Python conventions

Follow [AGENTS.md](../../AGENTS.md) and the language conventions below.

- Follow the repository's Python version, formatter, linter, typing level, and package structure.
- Prefer standard-library solutions and existing dependencies where practical.
- Prefer simple functions and clear control flow; use classes when state or established patterns justify them.
- Use type annotations consistently with nearby code; do not undertake repo-wide typing cleanup.
- Use context managers for owned resources and specific exceptions for expected failure modes.
- Do not add broad `except Exception`, silent fallbacks, or redundant validation without a concrete reason.
- Prefer the narrowest relevant existing test or check; add tests only for meaningful changed behavior.

## Docstrings

- Write a docstring for every new class, function, and method, including tests, nested functions, and callbacks. Trivial nested callbacks may omit one.
- When modifying a definition, add a missing docstring and correct outdated or incomplete guidance.
- Match nearby docstrings. Use a one-line summary when it suffices. For longer explanations, include `Parameters` and `Returns` sections when they clarify usage.
- Document methods used by downstream applications even if their names start with an underscore. For overrides, explain when to call `super()` and what the base implementation handles.
