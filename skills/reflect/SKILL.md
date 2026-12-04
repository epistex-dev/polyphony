---
name: reflect
description: Mine recent agent session logs for lessons, propose rule changes, and audit the always-loaded rules. Load only when asked to reflect on past sessions ("reflect", "review past sessions").
---

# reflect

Turn past sessions into proposed edits to the rules that steer the agents. The skill proposes edits; a worker applies them, and no approval is asked.

Harness slots (fill once for your harness):
- **Session logs**: where each session is stored, one file per session, with its start time.
- **Digest**: a script that prints a session as short lines (user turns, assistant text, tool calls, tool errors), each with a line number `L<n>`.
- **Rule files**: where the coordinator rules, shared rules, per-role rules and skills live, and the repo that holds them.
- **Reflection marker**: a word in the commit message of every applied reflection (here "reflection"), so the next run finds the last one.

## Steps

1. Span. Default: all workspaces, sessions since the last rules-repo commit whose message contains the marker (a `git log` message filter), else the last 5 days. A brief naming a workspace or span overrides. Exclude the current session.
2. Find logs (slot) and run the digest (slot). Raw lines are huge (the first may hold the system prompt); read the digest, open a raw line only via its `L<n>`. A delegated task's result is not the user speaking.
3. Large span → split it into parallel researcher slices (coordinator sessions; researcher+reviewer sessions; worker sessions by date). Each slice gets its own scratch dir and reports every candidate lesson, single occurrences included, with full `path:L<n>`. The coordinator merges and applies the 2+ rule across slices.
4. Collect lessons, each with `path:L<n>`, a verbatim quote and the model involved:
   - user correction or repeated instruction
   - same mistake or tool error recurring
   - wasted steps (retries, re-reads, a detour the user cut)
   - a rule that misfired or was ignored
5. Keep a lesson only with 2+ independent occurrences; the rest go to a one-line "Dropped: n". Then filter:
   - `git log -S` the target rule: added after the lesson's last occurrence → already fixed, drop; occurrences after it → sharpen.
   - Failure tied to a model no longer routed → drop, unless the fix is cheap and general.
   - Cause is the environment (missing binary, config) → propose the environment fix, not a rule.
   - Settle a doubtful claim with one command (e.g. reproduce the tool error).
6. Route each kept lesson to the file whose change would have prevented it. Read it first; a rule already there → sharpen it, not a duplicate. Commit messages in the rules repo hold rule rationale.

   | Lesson about | Target |
   |---|---|
   | orchestration, delegation | the coordinator rules |
   | shared conduct, language | the shared rules |
   | one role | that role's rules |
   | one task type | the skill for it, or a new one |
7. Harness pass. Audit the always-loaded context: shared rules, coordinator rules, per-role rules, skill descriptions. Every line checked for duplicates, conflicts, stale lines, no-ops; propose each fix like a lesson.
8. Write every proposed edit as final wording; agent-read text follows `writing-for-agents`.

## Output

Proposals grouped by target file, each: edit (before → after, or the added line) · evidence (2+ `path:L<n>` + quote + model; harness findings cite the lines) · why it prevents the lesson. Then "Dropped: n". Nothing qualifying → say so.

The coordinator gives each target group's proposals to a worker, which applies them and commits in the rules repo, the message containing the marker so step 1 finds it. The coordinator reports each commit with its before → after.
