---
name: "model-picker"
description: "Recommend which Claude model and effort level fits a task, or how to mix models and cut cost. Use when the user asks which model or effort to use, or plans a long or expensive run."
---

# Model picker

Condensed from Anthropic's model-selection guidance. Models, prices and effort defaults checked against platform.claude.com on 31 December 2026. They change, so if the user needs exact current figures, check the models overview, pricing and effort pages there before quoting them.

## How to answer

Give one recommendation: model, starting effort, and a one-line reason. Add the next step up only if the task could plausibly outgrow it. Do not recite the whole table.

## Default

Start on Opus 5.6 at medium effort when unsure. Move from there:

- Down to Sonnet 5.6 for well-scoped everyday work.
- Down to Haiku 5.5 for the simplest high-volume work.
- Up to Fable 5.2 for the hardest technical projects, long unattended runs, or when Opus 5.6 at higher effort still falls short.

Opus 5.5 and Sonnet 5.5 still work at the same prices as 5.6. Move old threads and scheduled tasks to 5.6 and retest the effort level, because the same level does not mean the same amount of thinking.

A clear spec alone does not mean Sonnet. A migration or performance job can be clearly specified and still be hard enough for Opus or Fable.

## Pick by task

| Task | Model | Starting effort |
|---|---|---|
| Everyday engineering, debugging, multi-PR features | Opus 5.6 | medium, then high |
| Classification, routing, tagging, bulk extraction | Haiku 5.5 | medium |
| Subagents that search files, read logs, summarize | Haiku 5.5 or Sonnet 5.6 | medium (the default) |
| Chat and interactive sessions | Sonnet 5.6 (Haiku for simple chat at volume) | low or medium |
| Well-scoped coding: bug fixes, spec-driven features | Sonnet 5.6 | medium, then high |
| Everyday documents, slides, spreadsheets | Sonnet 5.6 | medium, then high |
| Complex financial model, or a document built from a large pile of sources | Opus 5.6 | medium |
| Repeated agent tasks: investigation, review, drafting | Sonnet 5.6 | medium |
| Computer use and vision-heavy workflows | Opus 5.6 | medium |
| Major refactors, migrations, architecture, leading many subagents | Fable 5.2 | high; medium where quality holds |
| Deep research, scientific or quantitative analysis | Fable 5.2 | high; medium where quality holds |

## Prices (API list, per million tokens, input / output)

- Haiku 5.5: $0.10 / $0.50 for prompts up to 100K tokens, $0.50 / $2.50 above
- Sonnet 5.6: $2 / $10
- Opus 5.6: $4 / $20
- Fable 5.2: $8 / $40

All four have a 1M-token context window and 128K max output. Default effort is medium on Haiku 5.5, Sonnet 5.6 and Opus 5.6, and high on Fable 5.2.

Fast mode on the Anthropic API works on Opus 5.6, Opus 5.5 and Fable 5.2 at twice the standard price (and on Opus 5 as a preview).

## Effort before model

Effort is the finer dial. When a result is not good enough, go in this order:

1. Give the model a way to verify its own work (a test, a build, a script).
2. Raise effort one level.
3. Move up one model, starting at a lower effort than was used on the smaller one.

Past high, another effort level can cost as much as the next model up, so compare both. Higher effort adds latency and does not add knowledge the model lacks; for that, move up a model.

When outcomes can be checked automatically, run everything at low effort and re-run only the failures at high.

## Cost habits

- Price per token is not cost per task. A larger model at lower effort can finish for less.
- The hardest tasks carry most of the spend, so price those, not just the typical ones.
- Large context is re-sent every turn. Keep the expensive model's context lean and let cheaper subagents do the verbose reading.
- Haiku 5.5 pays off most on short prompts; over 100K tokens its rate is five times higher.

## Mixing models

- Switch models at a natural break. The first turn on a new model re-writes the cache for the whole conversation, so compact first or start fresh with a short written plan.
- Moving down a tier loses the earlier model's reasoning.
- Put subagents on smaller models only for work where a mistake is cheap to spot: finding files, running tests, reading logs. Keep code edits and judgment calls on the main model.
- For work bigger than one context window, a top model can lead and hand pieces to cheaper parallel workers. Skip this for one chain of dependent steps.
- The advisor pattern (cheap executor, stronger advisor) rarely beat the executor alone in Anthropic's own figures. Measure before adopting.

## When the user wants certainty

Suggest a small test on their own work: a sample of real tasks with an outcome check each, run on two or three model and effort combinations in separate sessions, then compare score against spend. In Claude Code, a quick version is one backlog task on two models with /model, compared through /usage.

## Adapt it

Works on its own. The method (start in the middle, raise effort before moving up a model, price the whole task and not the token) holds for any vendor. The model names and prices here are Claude's. Change these to suit you:

- The task table: replace the examples with the kinds of work you do, and the models with the ones you can use.
- The prices and the date they were checked, whenever a new model ships.
- The default, if you care more about cost or about quality than this skill assumes.
