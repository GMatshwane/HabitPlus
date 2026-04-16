# AGENTS.md

Guidance for autonomous coding agents working in this repository.

## Project context

- Repository name: **HabitPlus**
- Current state: minimal scaffold (only a top-level `README.md` at present)
- Default branch: `main`

Because this codebase is currently small, prioritize clarity and maintainability over premature complexity.

## Primary goals for agents

1. Keep changes narrowly scoped to the user request.
2. Preserve repository cleanliness (small diffs, clear commit history).
3. Leave the project in a runnable, understandable state after each task.

## Working agreement

### 1) Understand before changing

- Check existing files first (`README.md`, config, and source files if present).
- If behavior is ambiguous, prefer conservative changes and document assumptions in your final summary.

### 2) Make focused edits

- Avoid broad refactors unless explicitly requested.
- Do not introduce new dependencies unless necessary for the task.
- If you add dependencies, use current stable releases and explain why.

### 3) Verify your work

- Run the narrowest relevant checks available (tests, lint, typecheck, or build).
- If no automated checks exist, do at least a sanity pass (syntax/logic review) and report what could not be validated.

### 4) Git hygiene

- Use a feature branch for task work.
- Commit with clear, descriptive messages.
- Keep commits logically grouped.
- Never rewrite shared history unless explicitly asked.

### 5) Pull requests

- Open or update a PR after pushing changes.
- Keep PR descriptions concise and include:
  - What changed
  - Why it changed
  - How it was validated
  - Any known limitations or follow-ups

## Code style defaults

Until language-specific tooling is added, follow these defaults:

- Prefer readable, explicit code over clever shortcuts.
- Use descriptive names.
- Add comments only where intent is not obvious from code.
- Keep functions/components small and single-purpose.
- Preserve existing style in touched files.

## Safety rules

- Do not delete or rewrite unrelated files.
- Do not revert user-authored changes you did not create.
- Do not add secrets, credentials, or local machine paths to the repository.

## If the repo expands

When new tooling or services are introduced, update this document with:

- Setup instructions
- Standard validation commands
- Directory-level ownership or architecture notes
- Language/framework-specific conventions
