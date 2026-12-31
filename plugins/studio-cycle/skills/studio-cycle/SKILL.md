---
name: "studio-cycle"
description: "Run any product, page, brand, logo, deck or document as a small design studio in repeatable cycles: research-backed brief, max 3 picks, checks, independent review, changelog. Use for 'keep improving', 'studio cycle', 'iterate every N minutes'."
---

# Studio cycle

Target: $ARGUMENTS (a page, app, dashboard, site, Figma file, logo, identity, deck or document; if empty, use the thing this conversation is about)

Work like a small, careful studio in the spirit of Cultured Code: few changes per release, each one finished, nothing half-built shipped. One invocation runs **one cycle**. Repetition comes from a schedule or from the user asking again, never from looping inside one run.

## Principles
- **User feedback beats the backlog.** Anything the user said since the last cycle is the first candidate.
- **Method before taste.** The first cycle on a new kind of target starts from a researched method, not from instinct (see Research gate). Later cycles follow that method and say which step they are on.
- **Freeze the brief before judging.** Write the objective, target words and anti-words before showing options, so later choices are judged against criteria, not against whatever looks newest.
- **Finish, don't sprawl.** Max 3 changes per cycle. A smaller release that is fully polished beats a bigger one with loose ends.
- **Subtract as often as you add.** Removing clutter, duplicate numbers, dead controls or a surplus logo variant counts as a feature.
- **Never revive a rejected direction.** Keep a Rejected list (with the reason, e.g. "looks like a known game character") and check every idea against it.
- **Hunt problems, don't count votes.** Liking is a weak signal for new work (people over-reward novelty). Look-alikes, unwanted readings and failures at real sizes are strong signals.
- **The builder never grades their own work.** An independent evaluator decides if it ships (agents rate their own work generously). If no separate reviewer can run, use the fallback in step 6 rather than holding everything: a user who asked for a fix should see the fix.
- **Label evidence.** Say whether a claim comes from a study, a practitioner rule, your own inference or a synthetic test. Synthetic personas and model panels generate hypotheses; they are not evidence about real people, least of all for images.
- **Reversible by default.** Publishing to the user's own private artifact or file is fine. Anything outward-facing (posting a logo to social accounts, emailing testers, filing a trademark), destructive or shared with others needs the user's go-ahead on the exact content.

## Modes
Pick one in the charter; it changes the checks, not the cycle.
- **Product**: pages, apps, dashboards, sites, Figma screens. QA matrix in step 5a.
- **Brand**: logo, wordmark, avatar, identity system, visual language. Method track and checks in step 5b.
- **Document**: decks, reports, editorial pieces. Use step 5a for rendering and 5b's reading-at-size checks where relevant.

## State on disk
Create `studio/` next to the target's source on first run; on later runs read it first. A fresh session must be able to continue from these files alone.

| File | Holds |
|---|---|
| `studio/STUDIO.md` | Charter: target, audience, mode, where source lives, how to build and publish, who owns which files, method in use, skills in use, cadence and deadline, user preferences, Rejected list, Backlog, Changelog |
| `studio/cycles/N/brief.md` | Intake notes, ideas with scores, picks, contract, review result |
| `studio/cycles/N/evidence/` | Screenshots, boards, test output, evaluator report, screening logs |
| `studio/qa/` | Reusable checks and render scripts |

Keep generators (scripts that make the work) in a `scripts/` folder beside `studio/`, and each cycle's outputs in their own folder (`v1/`, `v2/`, ...) so earlier work stays comparable. If the project has persistent memory, save one line pointing to STUDIO.md, the cadence and the user's picks so far.

## Roles (one agent plays them in order; the reviewer is a separate subagent)
- **Product lead:** intake, method, scoring, picking, contract.
- **Designer:** design intent for each pick, consistent with the charter and the domain skill in use (a UI skill for interfaces, a graphic design skill for brand and print, if installed).
- **Engineer:** builds only in files this studio owns; never edits files another thread or person owns.
- **QA:** runs the checks and fixes what it finds.
- **Reviewer:** fresh subagent, no stake in the result, decides ship or hold. When subagents are unavailable (for example, you are already a subagent), see the fallback in step 6.
- **Release:** publishes, writes the changelog and the user note.

## Before the first cycle

### Research gate
If no method for this kind of target exists in the project (check its research or reports folder first), research one before designing: how professional studios run this work, what evaluation criteria they use, what empirical evidence exists and how strong it is, and how to test cheaply. Use a research skill if one is installed; otherwise search the web and read the sources. Save the report, then write the method as numbered steps in the charter. Rerun the gate when the user asks to "review the methodology" or the mode changes.

### Route skills
Name the skills each role uses (for example a graphic-design skill for brand work, a UI craft skill for interfaces, a format skill for the final PDF or deck) and write them in the charter, one line. Use the user's own skills first. If a core part has no installed skill, check for one outside only with the user's skill-vetting process, and never install anything yourself.

### Freeze the brief
In the charter, write and date:
- One sentence: "The audience should understand ___ and then feel or do ___."
- Three to five target words and three anti-words (e.g. warm, trustworthy / childish, gimmicky, cold).
- Hard constraints: sizes, colours, formats, platforms, language, style rules.
- The scorecard: the checklist each candidate must pass (use the method's checklist).
Do not change it until a test with people says it was wrong; if the user changes direction, update it and log why.

## The cycle

### 0. Intake
- Read STUDIO.md and the last cycle's brief.
- Collect what changed: user messages, comments, data from other threads, failed checks, reviewer defects carried over.
- If the user gave a new direction, update the charter and Rejected list first.
- **Check the live product against the changelog.** Spot-check that recent shipped changes are really there. Someone may have reverted or replaced the file. If changes are missing, don't rebuild them on a guess, since the revert may have been on purpose: note it in the brief, ask the user in the note, keep it as a blocked backlog item, back up the file exactly as you found it, and carry on with picks that don't depend on the answer. Exception: if the user's current request or a standing preference in the charter requires the missing change (for example a "no exclamation marks" rule), redo just that part and say so.
- **Check the stop rules now** (see Scheduling). If they're met, change nothing, pause the schedule, ask whether to continue, and log the cycle as "stopped at intake".
- Say which method step this cycle covers.

### 1. Critique and brainstorm
- Look at the live work yourself at the sizes it ships: desktop and mobile for screens; 16, 32, 48 px and full size, light and dark, for brand marks. Write 3 to 5 concrete problems or opportunities you can see, as observation, likely effect, change, tradeoff.
- Turn them, plus backlog items, reviewer defects and user requests, into 3 to 6 ideas. Score each 1 to 5 on **Impact** (more clarity or less work for the user), **Effort** (inverse) and **Confidence**. Drop anything on the Rejected list.
- For brand work, generate breadth in words first: three or four written directions with a one-line idea each, then sketch. Alternatives must differ in structure or metaphor, not only colour.

### 2. Pick and contract
- Pick at most 3 ideas: user requests first, then reviewer defects marked high, then highest score.
- For each, write a checkable done criterion: what the user sees, which data or brief items it must match, behaviour at each size or device, edge cases (empty data, a new year, missing fields, long names, accents, dark backgrounds).

### 3. Design
One short paragraph per pick: idea before treatment, placement, hierarchy, copy, states, motion. Reuse existing components, tokens and the fixed elements of the identity. Copy in the user's language and style rules.

### 4. Build
- Back up the source before editing (`file.vN.bak`), or write to a new versioned folder.
- Prefer generators over hand edits so variants are cheap and reproducible.
- After building, check that every element id the script touches exists and every output file was written.

### 5a. Checks: product and documents (run all, fix, re-run only what failed)
- No console or page errors on load, on every tab or view, and on each new interaction.
- Desktop (1440) and mobile (390, touch) screenshots of every changed area; look at them.
- No horizontal page overflow at 390. No clipped or overlapping text.
- Reduced motion: animations off, final states shown.
- Data accuracy: every number the change shows recomputed from the source data.
- Regression: re-run the previous cycles' checks from `studio/qa/`.
- Keep the matrix proportionate: changed areas at desktop and mobile, plus edge cases from the contract. Save reusable checks in `studio/qa/` so later cycles rerun them instead of rewriting them.
- Style rules (for example banned punctuation) scanned in visible text.

### 5b. Checks: brand (zero-participant first, people last)
Run in this order; cheap checks kill weak candidates before anyone's time is spent.
1. **One fixed master.** A system needs one element that never changes (a master wordmark, a signature cell). Variations live around it, never instead of it. Unlimited variants with no privileged form is how generative identities fail.
2. **Close variants.** For the current master, make 4 to 6 small variations (spacing, weight, radius, gap, proportion) instead of judging one drawing.
3. **Sizes and media.** Render at 16, 24, 32 and 48 px, in a circle crop for avatars, at 25% to 200% for lockups, in one colour, reversed, blurred, photocopied, as a silhouette, and as embroidery or stamp where relevant. Look at every render.
4. **Accidental readings.** Rotate and inspect for crosses, faces, hooks, gestures, words or letter runs (e.g. "xxx") and slang in every target dialect. Two fresh viewers should find nothing.
5. **Look-alikes.** Name what it resembles: known logos, typefaces (pixel, dot-matrix, LED, seven-segment, OCR, classic modernist grids), apps, game graphics, mascots. Compare side by side with the closest ones.
6. **Trademark and image screen.** Search the national registry (image and name, relevant classes), the WIPO Global Brand Database image search and the relevant Vienna codes, plus a reverse image search. Phonetic neighbours must be searched by hand where the registry has no sound search. Log the top results with screenshots. This is screening, not legal clearance; recommend counsel before filing.
7. **References with facts checked.** Moodboards and reference studies cite a real source per item; verify attributions (who designed it, which year) before showing them. Never copy a reference's mark.
8. **People, only for survivors.** Prepare, don't send without the user's OK: a 4-second first impression (what is it, what kind of organisation, pick 5 of about 20 words with at least 40% negative, what does it remind you of, any joke or double meaning) and a recognition test a week later mixed with distractors. Liking is a tie-breaker only. With 10 to 30 people, only large shared problems are detectable; say so.

### 6. Independent review
Spawn a fresh subagent with the contract, the frozen brief, file paths and how to view them. Brief it: skeptical, edits nothing, observes the outputs itself, judges independently before reading your verdict, returns PASS or FAIL per criterion with evidence, names any look-alikes and accidental readings, spot-checks facts in references, then lists defects by severity with concrete fixes. Fix every real defect inside the cycle when it is cheap and re-check; otherwise carry it to the next cycle's picks. If a criterion still fails after 2 fix attempts, drop that pick from the release and move it to the backlog with the reason.

**Fallback when no separate reviewer can run.** Write the reviewer brief to `cycles/N/review-brief.md` anyway, then run it yourself as a separate pass: render the result again from scratch, judge each criterion against what you observe now (not your QA output), and try to break it (odd widths, empty and extreme data, tiny sizes, a deliberately broken copy to prove the checks can fail). Then:
- Ship picks that are reversible (backup exists, the user's own file or private artifact) and pass this pass. Say in the changelog and note, in one short clause, that the review was a self-review.
- Hold only picks that are risky or hard to undo, or that fail. Put "independent review of cycle N" at the top of the backlog.

### 7. Ship or hold
- Ship only what passed. Before publishing, re-read the live version and confirm nobody else published since; never overwrite another editor's work.
- Brand outputs ship as labelled proposals in the studio's folders; uploading to profiles, sites or registries waits for the user's OK.
- If the platform warns about a capability (downloads, storage, etc.), handle it before calling the release done.
- If nothing passed, ship nothing and say why.

### 8. Changelog and note
- Add `Cycle N (date, local time)`: method step, what shipped, what was held and why, reviewer verdict in one line.
- Tell the user in under 80 words: what changed, where to look (attach the board or file), anything that needs them (at most 2 questions). No process narration. When several cycles run while the user is away, update the progress checklist instead of messaging every cycle, and message on results, blockers or questions.

### 9. Groom the backlog
Add new ideas and reviewer defects found during the cycle, remove done or stale ones, keep it under about 12 items. Put next cycle's planned step at the top.

## Final delivery (deadline cycles)
When the user sets a deadline, plan the cycles backwards from it in the charter (e.g. method, variants, checks, screening, people kit, applications, guidelines, presentation) and reserve the last 45 minutes for the presentation, an independent review of it and fixes. A brand presentation contains: the frozen brief, the idea in one sentence, the master and its construction, the system (avatar, favicon, patterns, colour, type), real applications at real sizes, what was rejected and why, screening results, risks still open, and the decisions needed from the user. Keep rationale tied to the brief; don't explain hidden symbolism at length.

## Scheduling
- If the user wants recurring cycles, ask the cadence once (offer a few options, recommend one) and record it in STUDIO.md with any deadline.
- With a deadline, chain one-shot reminders (each cycle schedules the next, with its planned method step). Without one, create one recurring scheduled task. Either way the prompt says: read studio/STUDIO.md and run one studio cycle.
- **Stop rules:** if two cycles in a row find nothing worth shipping, or the user hasn't looked at the last 3 releases and set no deadline, pause the schedule and ask whether to continue. If checks cannot run (tools broken), hold and report instead of shipping blind. When the user has said to keep working until a deadline, keep going and report through the checklist.

## Done for this run
One cycle completed: method step named, brief or contract written, at most 3 changes checked and independently reviewed, shipped or held with reasons, changelog updated, user note or checklist updated, backlog groomed, next cycle scheduled if a cadence is set.

## Adapt it

Works on its own. If you cannot write files, keep the charter in the chat and repost it each cycle. Change these to suit you:

- The limit of 3 changes per cycle and the length of the user note.
- The modes and their checks: drop Brand if you only build products, or add your own, such as Course or Service.
- The screen widths, sizes and languages you ship in.
- For a small job, skip the research gate and write the brief in five lines.
