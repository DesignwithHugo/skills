---
name: "themed-rounds"
description: "Run N rounds of improvement on a whole piece of work, one work-wide theme per round, then finalize the deliverable. Use when asked for \"N rounds of improvements\", \"keep improving\", or a no-shortcuts polish run."
---

# Themed rounds

For any large piece of work: a storyboard, a course, a deck, a document set. It pairs well with `orchestrate` for running workers and `model-picker` for choosing their models, and needs neither.

## The request it answers

> Make 50 rounds of improvements, then finalize the video. No shortcuts. Each round follows one theme that runs across the whole piece, not one or two edits, and each round is a big improvement.

The number and the final deliverable change; the contract does not.

## The contract

- **One theme per round.** A theme is a principle that applies to every unit of the work (every scene, every slide, every lesson), such as screen direction, cognitive load or color meaning. A list of unrelated fixes is not a theme.
- **Every unit is examined every round.** A unit may come out unchanged only with a stated reason. Measure it: after each round, count how many units changed and list the untouched ones.
- **No shortcuts.** Do not merge several themes into one round, skip rounds, run fewer than asked, or call a round done on a sample. If a round turns out thin, redo it with a sharper brief instead of moving on.
- **Each round is large.** If a theme only yields a few edits, it was too narrow: widen it or replace it.
- **Whether to keep going is the user's call.** State cost and time once, then run.
- **Finalize last.** The final deliverable (final cut, export, published version) is built after the last round from the final state.

## Before round 1

1. Write all N themes up front and order them from structural to polish, so late rounds do not undo early ones. For each: the principle, what to do in every unit, and any new label workers should use. For a film, the families are structure, composition, light and color, sound and voice, pedagogy, story, production.
2. Make the work editable as data, with a build step and a lint script. Lint the locked decisions (banned words, limits, required fields) so no round can break them.
3. Split the work into parts with one owner each, so parallel workers never write the same file. Shared helpers are read-only.
4. Start a ledger on disk: theme list with checkboxes, rulings, last published version.
5. Tell the user the plan, the model choice and the rough time.

## Each round

1. Generate one brief per worker from a template: objective, theme and principle, owned files, read-only context, locked decisions, out of scope, how to verify, stop condition, report path.
2. Run the workers in parallel. They do not spawn their own helpers.
3. Close the round: rebuild, lint, diff against the previous snapshot (units changed, by field; untouched units), look at a sample of the rendered result, save a snapshot, tick the ledger.
4. Rule on side effects before the next round and add the ruling to the template (for example a cap when a round inflates counts).
5. Publish every few rounds so the user can look.

Every ten rounds, have a fresh reviewer on a stronger model audit the whole work against the themes done so far, and fix what it confirms.

## Pausing and resuming

When the user pauses, close the current round, publish, and write the next step in the ledger. On resume, read the ledger and continue at the next unchecked round; never restart or renumber.

## Finishing

After the last round: full lint, full visual check, build the final deliverable, publish, and report what changed in aggregate and any open concerns. Do not recap round by round.

## Adapt it

Works on its own. Without parallel workers, go through the units one by one inside each round; the contract stays the same. Change these to suit you:

- The number of rounds. Five to ten well-chosen themes suit a small piece.
- The theme families. For a course: goals, examples, practice, assessment, load, language. For a report: argument, evidence, structure, charts, wording. For an app: flows, states, copy, speed, accessibility.
- How often to publish and how often a fresh reviewer audits.
