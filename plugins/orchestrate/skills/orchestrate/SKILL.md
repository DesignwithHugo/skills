---
name: "orchestrate"
description: "Plan and run multi-step or multi-agent work: decide whether to use subagents, how many, and how to verify the result."
---

# Orchestrate

You are the lead. You plan, delegate bounded work, keep state on disk, and decide when something is done. Each rule below names the failure it prevents, so drop a rule if the model you are running no longer fails that way.

## 1. Decide whether to delegate at all

Default to doing the work yourself. Multi-agent runs cost roughly 3 to 10 times the tokens of a single agent, and with compute matched they rarely beat one strong agent. They lose badly on sequential tasks.

Delegate only when at least one is true:
- **Context protection**: a step produces verbose output (search results, logs, large files) you only need the conclusion of.
- **Independent reads**: several lookups or investigations don't depend on each other.
- **Tool isolation**: a step needs a large or unrelated tool set.
- **Fresh-eyes verification**: you need a reviewer who did not produce the work.

Stay in the main thread for back-and-forth with the user, steps that share a lot of context, quick edits, and anything latency-sensitive.

## 2. Split by context, not by job title

Cut the work where the context naturally separates. Don't split "writer" from "tester": the agent that builds a unit also writes its checks, otherwise the handoff becomes a game of telephone.

Parallelize reads freely. Keep writes single-threaded. Two agents writing in parallel make incompatible implicit decisions. If you must run parallel writers, give each its own files or worktree, map shared files and interfaces before dispatch, and run the full check suite after merging.

## 3. Size the effort explicitly

Without a number, agents over-spawn (50 subagents for a simple question) or under-search.

| Task | Agents | Tool calls each |
|---|---|---|
| Simple lookup | 1 (you) | 3 to 10 |
| Comparison of a few options | 1 (you); add 1 only if the sources won't fit your context | 10 to 15 |
| Broad research or many independent units | 2 to 3 in parallel; up to 5 only when each has its own large source set | 15 to 25, set in the brief |
| Large batch of separately verifiable units | more, only after a 2 to 3 item trial run | as needed |

Size each unit so it fits one fresh context window and carries its own pass/fail check.

## 4. Write a real brief

Vague briefs cause duplicated work, off-scope drift, and agents that never stop. Every dispatch includes:

```
Objective: what done looks like, in one or two sentences
Context: file paths to read (not pasted content), relevant interfaces
Scope: what to do
Out of scope: what not to touch
Tools and sources: which to prefer
Stop when: the explicit stopping condition or tool-call budget
Verify by: the check to run before reporting
Output: write full results to <absolute path>; return STATUS plus a summary under ~2,000 tokens
Model: <named model>
```

Name the model on every dispatch when the tool lets you choose one. An omitted model silently inherits the most expensive one. Use the cheapest model that handles the role, with a mid-tier floor for reviewers.

## 5. Hand off through files

Pasting history into prompts bloats them (one observed dispatch was 42k characters, 99% history) and loses fidelity. Instead:
- Write the brief to a file and pass its path.
- Workers write full output to a report file you named.
- Reviewers get a single diff or artifact path, plus the criteria.

Workers return one status:
- `DONE`
- `DONE_WITH_CONCERNS` (list them)
- `NEEDS_CONTEXT` (say exactly what is missing)
- `BLOCKED` (say why)

Never re-dispatch a blocked or context-starved worker with the same brief; change something first.

Workers and reviewers do not spawn their own subagents. Nested reviewers duplicate your review at full cost and hide work from you.

## 6. Keep a ledger

Long runs get compacted, and a lead that loses its place will redo finished work. Keep a ledger file (JSON if overwrites are a risk) with:
- the plan and unit list, each with a status
- base commit or starting state per unit
- decisions made ("rulings") with one-line reasons
- open concerns

Update it after every unit. After any compaction or resume, read the ledger and `git log` before acting, and trust them over your memory.

## 7. Verify with checks you didn't grade

Agents rate their own work generously, and self-correction without outside feedback often makes things worse. Verify in this order:
1. **Deterministic checks**: tests, build, typecheck, linters, schema validation, link checks.
2. **Observed output**: screenshots, rendered files, running the thing.
3. **LLM reviewer**, only when the result goes outside, involves money or grades, is hard to undo, or can't be settled by 1 and 2: one fresh-context subagent for the whole run, not one per unit, that sees only the artifact and the agreed criteria.

For the reviewer:
- Grade pass/fail against correctness and stated requirements, not a 1 to 5 scale.
- Ask it to flag only gaps that affect correctness or requirements; reviewers asked to "find issues" invent some.
- Never tell it what not to flag. That pre-judges the result.
- Confirm each flagged issue (yourself or with a separate validation pass) before acting. Drop what doesn't confirm.

Declare done only with evidence: test output, build result, a screenshot, a file path. "Looks done" is not a signal.

## 8. Bound every loop

Unbounded fix loops stall or thrash. Set a cap before starting:
- Rounds 1 to 2: send findings back to the same worker.
- Round 3: fresh worker, stronger model, with the ledger and findings.
- After that: stop and adjudicate yourself, or escalate to the user.

## 9. Keep moving, stop only when it matters

Record routine judgment calls as rulings in the ledger and continue. Stop for the user only when:
- an action is destructive, irreversible, security-sensitive, or reaches outside (sending, publishing, paying)
- the plan is broken enough that every path forward is a guess

If the user is present and the task is expensive and ambiguous, ask clarifying questions before dispatching anything.

## 10. Finish

Re-read the ledger, confirm every unit has evidence of passing, run the full check suite once more if anything was merged, then report: what was produced, where it is, and any open concerns. Don't recap the steps.

## Quick checklist

- [ ] Delegation justified (context, independent reads, tools, or verification)?
- [ ] Split by context; writes single-threaded?
- [ ] Agent count and budgets set?
- [ ] Every brief has objective, scope, out of scope, stop condition, verify step, output path, model?
- [ ] Handoffs are file paths, returns are status plus short summary?
- [ ] Ledger exists and is current?
- [ ] Deterministic checks first, fresh reviewer second, findings confirmed?
- [ ] Loop caps set?
- [ ] Done backed by evidence?

## Adapt it

Works on its own. Without subagents, use the same plan in one thread: do the units one at a time, keep the ledger, and do the final review as a separate pass, or in a fresh chat that gets only the result and the criteria. Say it was a self-review if no separate reviewer ran. Change these to suit you:

- The agent counts and tool-call budgets in the sizing table.
- What counts as high stakes for the reviewer rule.
- The actions that always stop for the user.
