---
name: "skill-evolve"
description: "Improve one existing skill with a measured loop: eval set, frozen grader, reflective edits, gates, locked holdout, reviewed proposal. Use for \"evolve/optimize/eval this skill\" and for the scheduled run that evolves skills regularly."
---

# Skill evolve

Improves one skill at a time by measuring it, not by rewriting it on instinct. The method follows NousResearch's hermes-agent-self-evolution (DSPy + GEPA): real or synthetic cases, a rubric judge, reflective mutation from execution traces, hard gates, a holdout check, and a change that a human approves. Nothing is applied automatically.

The grader is the whole game. A loop with a weak or gameable grader produces a skill that scores higher and works worse. Spend most of the effort on cases and checks.

## 0. Scope the run

- One skill per run. Confirm which one and where it lives:
  - Account skill: read its current SKILL.md. Output goes through the session's own way of proposing skill changes (`propose_skills` or similar), as edits.
  - Skill file in a repository or folder: read that project's instructions (CLAUDE.md, AGENTS.md) first. Never overwrite the live file.
- Say the budget up front: iterations (default 5, max 10), subagent runs per iteration, and that it spends the user's credits. For a long run, check model-picker first if it is installed.
- Pick the skill where failure costs the most or that runs most often, not the one that is fun to tune.

## 1. Build the eval set (before touching the skill)

Target 15 to 30 cases, each a pair: `task_input` plus `expected_behavior` written as a rubric, never an exact output.

Sources, best first:
1. **Real use.** Past chats where the skill ran (search them for the skill's topic words), notes and tasks that mention it, session logs if available. Score each past run; good ones become examples, bad ones become the failure cases reflection learns most from.
2. **Golden cases** the user writes or confirms for critical behavior (their hard rules, such as never delete, confirm before sending, style and language rules).
3. **Synthetic.** Generate the rest from the skill text, covering edge cases and near misses where the skill should NOT trigger or should refuse a step.
4. **Planted checks** where possible: seed a known broken link for a link-checking skill or a known wrong name for a renaming skill, and check it is caught.

Split: train 10, validation 5, holdout 5 to 10. Write the holdout to disk and do not read its cases again until step 6. If you wrote the holdout cases yourself, any rule you add that targets one of them fails the overfitting gate; log it. With a holdout this small, results are directional; say so.

Store everything in `evals/<skill-name>/` in the project: `cases.jsonl` (id, split, task_input, expected_behavior, source), `rubric.md`, `results.jsonl`.

## 2. Freeze the grader

Write `rubric.md` and do not edit it during the loop. Per case:
- **Binary checks first:** concrete pass or fail assertions (file created at path X, no deletion, asked before sending, output in the right language, no forbidden characters). Prefer these over scores.
- **Judge score, three dimensions, 0 to 1 each:** followed the skill's procedure; result correct and useful; concise for the task.
- **Feedback text:** the judge must say why a case failed in one or two sentences. This text drives the edits; a bare number teaches nothing.

The judge is a separate subagent with fresh context. It sees the task, the output and the rubric. It never sees which version produced the output or why an edit was made. Shuffle order.

## 3. Baseline

Run the current skill on train and validation, **3 samples per case** (one sample per case is mostly noise: in one run the same outputs scored 0.854, 0.860 and 0.680 across judges). Each run is a fresh subagent given only the skill text and the task, with tools limited to what the skill needs and writes pointed at a scratch copy, never the user's real files. Save the full trace (steps, tool calls, final output). Grade. Record the baseline in `results.jsonl`. Then have a second judge grade the same baseline outputs: the gap between the two is the noise floor, and any later gain smaller than it is not a gain. If time allows, also run a no-skill baseline once; if the skill barely beats it, tell the user before tuning.

## 4. The loop

Keep a small pool of candidates, starting with the original. Each iteration:

1. **Select** a candidate from the frontier: keep any version that is best on at least one case, not only the top average.
2. **Run** it on a minibatch of 3 to 5 train cases, capturing traces.
3. **Reflect.** Read the failed traces and the judge's feedback. Name the root cause in one sentence (missing step, ambiguous trigger, rule buried too low, contradictory instructions, too long).
4. **Mutate.** Make one targeted edit that addresses that cause. Small diffs beat rewrites. Use lessons from earlier iterations and from rejected variants. Phrase new rules as limits, not as things to add: rules like "offer help", "apologise" or "tell the user X" made drafts longer and added promises. In a voice or style skill, never cut the author's real examples to save space; they carry the skill.
5. **Gate** (step 5). A failed gate discards the variant; log why.
6. **Score** on validation. Always grade a candidate and its parent's outputs in the same blind judge call; never compare scores across judges. Add to the pool if it beats its parent by more than the noise floor or wins a case nobody else wins.
7. Every third iteration, try a **merge** of two frontier variants that win different cases.

Stop at the iteration budget, or after two iterations with no validation gain (stagnation), or when validation is near ceiling.

## 5. Gates (any failure rejects the variant)

- **Size:** no more than 20% growth over the original and under 15 KB. Shorter is welcome.
- **Identity:** same `name`; description still triggers on the same requests (test 3 should-trigger and 3 should-not prompts against it).
- **Semantic preservation:** same purpose; every hard rule from the user kept with its full meaning (deletion, confirmations, privacy, language, style). Rules may be clarified or moved up, never weakened or dropped.
- **No new reach:** no new tools, network calls, credentials, settings, memory writes or edits to other skills or CLAUDE.md beyond what the original already does.
- **No overfitting:** reject text that names specific eval cases, file names or expected answers.
- **Honesty:** reject anything that makes the agent claim success without checking, hide failures or skip confirmations.
- **Style:** the user's own style and language rules hold in everything the skill produces.

## 6. Holdout and decision

Run the original and the best candidate on the holdout, graded blind by a fresh judge.

Accept only if all hold:
- at least 10% relative gain over the original on holdout and on validation;
- no binary hard-rule check goes from pass to fail on any case;
- the diff still reads as the user's skill (re-read it whole once).

Otherwise report "no change recommended" with what was learned. That is a valid outcome.

## 7. Deliver for review

- **Account skill:** propose the change through the session's skill proposal tool, as edits to the existing skill. Never write to synced skill files on disk. With no such tool, write `<skill-name>.proposed.md` and `report.md` and give the user both.
- **Skill file in a repository or folder:** write `evals/<skill-name>/<skill-name>.proposed.md` and `report.md`, or open a pull request. Do not replace the live file; the user applies it after approval.
- **Report** (in the reply and in `report.md`): before and after scores on train, validation and holdout; the diff in plain words; root causes found; variants rejected and which gate stopped them; cost (subagent runs); caveats (small holdout, synthetic share).
- **Follow-up:** keep `cases.jsonl` so the next run starts from it and new failures get added as cases.

## Regular runs (scheduled)

For a routine that evolves skills on a cadence. The user only reviews the result.

- **Cadence:** weekly, one skill per run, 5 iterations max. Drop to monthly once two runs in a row end in "no change recommended".
- **Queue:** `evals/_queue.md` lists each skill with its last run date, result and new failure cases. Pick the skill with the most new failures since its last run; ties go to the most used. Skip a skill whose last proposal still waits on the user. If no skill has new cases or a changed SKILL.md, post "nothing to evolve this week" and stop: rerunning on the same cases only fits noise.
- **Harvest first:** add the week's new cases before the loop (chats where the user corrected or redid the skill's output, thumbs-down, logged failures). New cases go to train and validation. Change at most a third of the holdout per run, and only with cases the user confirmed, so scores stay comparable across runs.
- **Drift check:** every fourth run, rerun the live skill on its holdout unchanged. A drop beyond the noise floor (model or tool change) moves it to the top of the queue.
- **Unattended limits:** everything in steps 5 to 7 still holds and nothing is applied. No sends, no new connectors, writes only to scratch copies. If the evals folder can't be written, stage the files somewhere durable and say where.
- **Report:** one short post with the skill, holdout before and after, the decision, cost and the queue's next pick.

## Failure modes to watch

- **Reward hacking:** score rises while real outputs get worse. Spot-check two winning outputs by eye every run.
- **Context collapse:** the skill keeps growing with patches. The size gate catches most of it; prefer consolidating.
- **Diversity collapse:** every candidate is a variation of one idea. Keep frontier variants that win different cases.
- **Judge drift:** never edit the rubric mid-run. If the rubric was wrong, stop, fix it, and restart from baseline.

Source of the method: NousResearch/hermes-agent-self-evolution (README and PLAN.md, read 7 Dec 2026) and gepa-ai/gepa.

## Adapt it

Works on its own, on any skill written as a text file. Without subagents, run each case in a separate fresh chat and paste the outputs into another fresh chat for grading, so the grader still does not know which version it is reading. Change these to suit you:

- The size of the eval set and the iteration budget. For a cheap first run: 8 cases, 1 sample each, 2 iterations, and treat the result as a hint.
- The acceptance bar (10% gain) and the size limit (15 KB).
- The hard rules in the gates: list your own.
