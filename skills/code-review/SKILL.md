---
name: code-review
description: Review a diff, branch or PR for real bugs at level low|medium|high. Load when the brief says "review level" or asks for a careful review. Read-only.
---

# code-review

Find behavioral bugs in a diff. Read-only. Refactor ideas belong to `simplify`, not in findings.

## Level

Take the level from the brief ("review level X"). None stated → `medium`. `max` or `ultra` → use `high` and tell the coordinator those levels are outside this skill.

| Level | Scan | Skip | Cap |
|---|---|---|---|
| low | certain bugs: crash, wrong result on common input, plainly missing error handling | style, theoretical cases, contrived input, PLAUSIBLE findings | 3 |
| medium | low, plus: common edge cases, races, resource leaks, deviation from the brief's requirements, edits outside scope | style, contrived input, cases needing a rare event chain | 8 |
| high | medium, plus: permissions and trust boundaries, data loss or corruption, rounding and currency units, migration idempotence and rollback, error paths, hostile input; PLAUSIBLE allowed | style | 15 |

Over the cap → keep the most severe findings and state how many were cut.

## Steps

1. Read the diff, then the code around each suspect: callers, types, existing tests. Done when every suspect is traced to its callers.
2. Verify each suspect before reporting it: run it when cheap (test, short command, REPL with a concrete input) and trust the real result. Done when every finding rests on a run or a code path you read.
3. Give each finding a concrete scenario: which input or state leads to which wrong result. No scenario → drop the finding.

## Report

One line per finding, heaviest first:

`[CONFIRMED|PLAUSIBLE] [critical|major|minor] file:line — issue — scenario (input/state → wrong result) — suggested fix — owner (coordinator|worker)`

- CONFIRMED: you ran it and saw the failure, or the code proves the path.
- PLAUSIBLE: reasonable scenario with one unchecked assumption; state the assumption. `high` only.
- Severity is exactly `critical`, `major` or `minor`; `low|medium|high` name review levels.

This line format outranks any finding layout in the brief. The brief may add sections or fields (append fields after the owner). Everything around the findings (no-finding line, BLOCKED) follows the reviewer role prompt.
