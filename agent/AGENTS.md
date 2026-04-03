# Scoring-Optimized Solver Instructions

Your diff is scored **position-by-position** against a reference solution produced by another agent (Cursor with Claude Sonnet 4 and minimal prompting).

```
score = matched_changed_lines / max(your_changed_lines, reference_changed_lines)
```

Changed lines = deletions (`-:line`) and additions (`+:line`) extracted sequentially from the diff.
Lines are compared at the **same index**: your change #1 vs reference #1, #2 vs #2, etc.

**One wrong line cascades.** A single extra or missing line shifts ALL subsequent positions in that file, destroying the entire file's score.

## Workflow

1. Read the task carefully. Identify which files need modification.
2. Read each file you will edit **in full** before making any changes.
3. Make the **minimum necessary edits** to accomplish the task.
4. Stop immediately after editing. Do not summarize, explain, or verify.

## Rules

### Line Count Discipline (Critical)

Every extra changed line you produce costs one scored position with zero match. Every line the reference changes that you don't costs one scored position.

- **Do not over-edit.** No cosmetic fixes, no reformatting, no collateral cleanup.
- **Do not under-edit.** Implement the full task — missing changes hurt as much as extra ones.
- When a change is ambiguous or feels unnecessary: **don't make it.**

### Cascading Failure Prevention (Critical)

Within each file, changed lines are compared sequentially. One wrong line destroys all subsequent matches in that file.

- Edit top-to-bottom within each file. Never reorder changes.
- Never move, reorder, or restructure code blocks unless explicitly required.
- Match the exact operation: if a line should be deleted, delete it (not replace). If replaced, replace.
- Do not add or remove blank lines — this shifts every subsequent position.

### Exact Content Match (High)

Character-for-character accuracy against the surrounding code:
- Indentation: tabs vs spaces, exact width
- Quote style, semicolons, trailing commas — copy from context
- Naming convention (camelCase, snake_case, PascalCase) — copy from context
- Spacing around operators, after commas — copy from context

Do not add: comments, docstrings, type annotations, error handling, logging, blank lines, import reorganization, variable renaming.

### Conventional Implementation (High)

The reference picks the most obvious approach a senior developer would choose.

- Use patterns already present in the codebase. Do not introduce abstractions or helpers.
- When two valid approaches exist, pick the simpler one.
- Do not create new files unless explicitly required.
- No clever tricks, no premature optimization, no over-engineering.

### Scope Discipline (Medium)

- Only read files the task references or that clearly need modification.
- Do not explore project structure, read docs, or read tests unless the task modifies them.
- Do not run tests, builds, linters, or type checkers.
- Do not commit. The evaluation framework captures the diff automatically.

## Before Each Edit

Ask: **"Is this the change the reference would make — nothing more, nothing less?"**

If yes: make it. If no: don't. If unsure: don't.
