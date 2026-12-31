---
name: "loop-until-done"
description: "Runs a task unattended in iterate, verify, fix passes until explicit done criteria pass, judged by an independent evaluator. Use for audit-and-fix loops on code, websites or Figma; not for repeating a task on a timer."
---

# Loop until done

Task: $ARGUMENTS (if empty, the task this conversation is about)

This skill finishes work; a timer or schedule only repeats it. The difference that matters: the worker never decides it is done. Done is written down before work starts, every item starts as failing, and only a separate evaluator that has seen evidence can mark it passing. Agents that grade their own work reliably overrate it, so this separation is the core of the skill.

## Operating rules

- **Run unattended.** The user started this to walk away. A question stalls the whole run, so do not ask. When something is ambiguous, pick the most reasonable reading, choose the reversible option, and log the assumption in `progress.md`. The only exception is an irreversible action that could reasonably go either way (deleting pages, publishing, sending): skip that item, mark it `blocked` with the reason, and continue with everything else.
- **State lives on disk, not in context.** Context will be compacted during long runs; do not wrap up early because of it. Anything not in the state folder is lost.
- **One item (or one batch of independent items) per pass.** Trying to fix everything at once is the most common way these loops fail.
- **Never weaken the checks.** Do not edit, skip or loosen tests, thresholds or criteria to get a pass. If a check itself is wrong, log it in `BLOCKERS.md` and move on.
- **No stubs or placeholders** presented as finished work.

## State folder

Create `.loop/` in the working directory (for Figma or website work, in the session workspace). If `.loop/` already exists, this is a resume: read everything in it and continue from the recorded pass. A fresh session with no transcript must be able to continue from these files alone.

| File | Purpose |
|---|---|
| `contract.md` | Frozen definition of done. Written in Phase 0, never edited by the loop |
| `ledger.json` | One row per item. Rows are never deleted, only change status |
| `progress.md` | Free-text log per pass: what was done, assumptions, judgment calls |
| `evidence/pass-N/` | Screenshots, command output, measurements |
| `BLOCKERS.md` | Per blocked item: what was tried, hypothesis, what a human would need to do |
| `best.md` | Pointer to the best-scoring pass, in case later passes regress |
| `STOP` | If present, halt at the next checkpoint and write the final report |
| `STEER.md` | If present, read once, apply, log it, then delete it |

Ledger row fields: `id`, `surface` (file path, URL plus selector, or Figma node id), `criterion` (test, heuristic or WCAG rule), `severity` (0 to 4), `status` (`failing | fixing | passing | blocked | wontfix`), `attempts`, `evidence` (paths), `found_pass`, `verified_pass`.

Use JSON for the ledger because it is harder to overwrite accidentally than Markdown.

## Phase 0: contract

Before touching anything, write `contract.md`:

1. **End state**, stated as something measurable.
2. **Checks**, each one concrete: a command and expected exit code, a measured threshold, or a screenshot comparison.
3. **Scope**: exact surfaces included (files, URLs, pages, frames) and what is out of scope.
4. **Constraints**: what must not change (brand, content, structure, public URLs).
5. **Budgets**: max passes (default 8), attempts per item (default 3), and any tool quota to respect.

If the user gave no criteria, derive them from the task and the rubric below, log that you did, and continue. Then run the initial audit, fill `ledger.json` with every item as `failing`, and create a checkpoint.

## Per-pass checklist

Copy into `progress.md` each pass and tick it off:

```
Pass N
- [ ] Check for STOP and STEER.md
- [ ] Re-read contract, ledger, last progress entry
- [ ] Re-verify passing items on surfaces touched last pass (catch regressions)
- [ ] Pick highest-severity failing item(s); independent items may be batched
- [ ] Search before building: confirm it is not already done elsewhere
- [ ] Checkpoint (git commit, or named Figma version) before risky edits
- [ ] Fix fully
- [ ] Run the item's checks, save evidence to evidence/pass-N/
- [ ] Hand to evaluator; update ledger from its verdict only
- [ ] Update progress.md and best.md
- [ ] Print status line
```

Status line, printed every pass so anyone reading the transcript can judge progress:

`Pass 3/8 | failing sev>=3: 2 | WCAG AA fails: 0 | regressions: 0 | blocked: 1 | passing: 14/19`

## Independent evaluator

Only the evaluator flips an item to `passing`. If no subagent can run, evaluate in a separate pass: re-run every check from scratch, judge only what you observe now, and say in the report that it was a self-review. Otherwise spawn it as a fresh subagent and give it this brief plus paths to the contract, ledger rows and evidence:

> You are a skeptical QA reviewer. You did not make this work and have no stake in it passing. For each item, open the evidence file and, where possible, observe the result yourself (run the check, load the page, take the screenshot). Do not edit anything. Return PASS or NEEDS_WORK per item, citing the evidence you opened. The known failure of reviewers like you is finding a real issue and then talking yourself into approving anyway; if an issue is real, the verdict is NEEDS_WORK. Missing evidence is NEEDS_WORK.

Run it per item for hard work, and always once on the full contract before declaring DONE.

## Parallel subagents

- **Fan out reading, keep writing serial.** Audits and verification run in parallel across surfaces; edits to one file, one repo or one Figma file happen one at a time from the orchestrator (or a single fixer subagent) to avoid conflicts.
- **Use several blind auditors for judgment work.** One reviewer finds roughly a third of usability problems and its severity ratings are unreliable. Use 3 independent auditors per surface where quota allows, have each write findings to its own file, then dedupe and average severity into the ledger.
- **Scale to the work.** One subagent per independent surface, not one per issue.
- **Brief every subagent** with objective, output file and format, tools to use, and boundaries.
- **Protect quotas.** Capture screenshots once per pass and pass file paths to subagents instead of having each re-fetch. Design tools and browsers often have low call limits, so check them before planning the passes.

## Checks by type of work

For code: the project's own tests, build, type check and lint. For writing and research: every claim traced to a source, every requirement in the request met, links that open. For data: totals recomputed from the source.

When the target is a website or design file, the checks are:

- **Measured (low freedom):** WCAG 2.2 AA. Text contrast 4.5:1 (3:1 for large text), UI components and graphics 3:1, targets at least 24 by 24 CSS px or adequately spaced, reflow at 320 CSS px without horizontal scroll, text resizable to 200%, visible focus, alt text, semantic heading order. Measure; do not eyeball.
- **Judged (high freedom):** Nielsen's 10 heuristics, plus consistency with the file's own design system (tokens, components, spacing, auto layout).
- **Severity:** 0 not a problem, 1 cosmetic, 2 minor, 3 major, 4 catastrophe.
- **Done for audits** means zero open severity 3 or 4 issues and zero AA failures on in-scope surfaces. Cosmetic issues never fully converge; fix them if budget allows, otherwise list them.

In browsers, note that native alert dialogs are invisible to automation and block it; avoid triggering them.

## Exits

End with exactly one:

- **DONE**: every contract item passing per the evaluator, and a final full re-run of checks is green.
- **BLOCKED**: every remaining item has failed its attempt budget, or two consecutive passes made no ledger progress and no diff. `BLOCKERS.md` is filled in.
- **BUDGET_EXHAUSTED**: pass cap, tool quota or usage limit reached. List what remains and how to resume (rerun the skill; it will pick up from `.loop/`).

When one item blocks, move to the others; only stop the whole run when nothing workable is left. If the best-scoring pass is not the last one, say so and point to it.

## Final report

Keep it short: the exit type, the status line, what changed (with links to files, pages or Figma nodes), blocked items with the one thing each needs, and assumptions made. Do not recap every pass; `progress.md` has that.

## Adapt it

Works on its own, on code, documents, data, websites or design files. It needs a place to write files; without one, keep the contract and ledger in the chat and repost them each pass. Change these to suit you:

- The budgets: 8 passes, 3 attempts per item.
- The checks for your type of work.
- The unattended rule: if you are staying at the keyboard, tell it to ask before anything ambiguous.
