---
name: simplify
description: Simplify a diff or file list without changing behavior. Load when the task is to simplify code.
---

# simplify

Make the diff smaller and cleaner, behavior unchanged. Bugs belong to `code-review`, not here.

## Scope

Edit only files in the diff, and only lines the diff touched or duplication it created. Older code outside the diff stays as is.

## Look for

- Reuse: a helper, constant or type already in the repo instead of rewritten code. Grep before concluding none exists.
- Duplication: merge repeated logic in the diff only when 3+ places are alike or 2 are identical.
- Dead code: unused imports, variables, branches, parameters, including ones the diff made dead.
- Needless abstraction: a wrapper, class or config parameter with one caller → inline.
- Repeated cost: a value recomputed in a loop or repeated I/O → compute once.

## Steps

1. Diff is a few lines, or nothing is worth tightening → make no edit; report "nothing to simplify" with the reason.
2. Before editing, run the brief's verification command or the relevant test/build. If red, record the existing failures and use focused checks for changes you can verify.
3. Edit in small steps. A change that may alter behavior (ordering, thrown errors, boundary values, public API) → drop it and list it under "Skipped".
4. Rerun the same command. Revert any change that causes a new failure or cannot be verified; tests stay untouched.

## Report

Follow the worker role frame:

- Item 1: each change as `file` — what, why; then the line "Skipped: …" listing dropped risky changes, or "none". The line is always present.
- Item 2: the command with its result before and after.
