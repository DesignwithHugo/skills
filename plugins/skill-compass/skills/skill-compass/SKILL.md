---
name: "skill-compass"
description: "Picks, orders and applies the best installed skills and connected tools for a task, and hands off to skill-scout when there is a real gap. Use at the start of any multi-step or quality-sensitive task in any domain, when skills overlap, or when asked which skill to use. Not for one-step requests or chat."
---

# Skill Compass

This skill routes work to other skills and does none of the work itself. Quality comes from the few skills it picks and from checking the result, so a pass should take seconds and show as one line.

## Skip it when

- The request is one simple step, a quick answer, or conversation.
- The user named the skill to use. Use that one.
- You are a subagent working from a brief. The lead already routed the work.
- You already routed this task. Route again only when the deliverable, the tool or the quality bar changes.

## 1. Frame the task

Know these five things before choosing, because the choice follows from them:

- the deliverable and its format
- who it is for
- the domains involved
- the tools the work lives in
- the quality bar: rough draft, client-ready, or published

Ask only what would change the deliverable or the skill choice, and start on whatever does not depend on the answer. If the user is still deciding what to build and wants their thinking challenged, offer an interview-style skill if one is installed. It is a long interview, so do not start it uninvited.

## 2. Take inventory

Judge candidates by name and description, without opening their bodies.

- Scan the skill list in context for the frame's domains, tools and format. Scan the connected tools too, because a tool that already does the job is a candidate.
- Large catalogs get truncated, so some skills show a name and no description. A bare name is still a candidate. If the session has a skill listing or search tool (ListSkills, SearchSkills or similar), call it with two or three single-word keywords to get the full descriptions. A phrase only matches where that exact phrase appears, so if a search returns nothing, try other single words. With no such tool, read only the skill's frontmatter.
- Use a skill name only as it appears in the list or in a tool result. If the Skill tool says a name is unknown, take the name it suggests or search again.
- Shortlist six candidates at most.

## 3. Choose

Give each role one lead skill at most.

| Role | Job | Examples |
|---|---|---|
| Process | Settle what to build, or own the whole run | an interview or idea-validation skill, prompt-refiner, orchestrate, loop-until-done, themed-rounds, studio-cycle |
| Domain | Bring expertise in the subject | design, research, finance, law, data, teaching |
| Voice | Set whose voice or brand the words carry | a personal voice skill, a brand voice skill |
| Tool or format | Operate the tool or produce the file type | Figma, Canva, docx, pptx, xlsx, pdf |
| Verification | Check the result | an audit or review skill |

Two or three skills is typical, and past four the gains shrink. Skills that do different jobs combine well. Two skills for the same job pull against each other, so add a second skill to a role only for a gap you can name, and read only the part that covers it. Leave out any skill that would not change how you do the work.

Some skills are required. Load a skill that a tool or connector says to load before using that tool, at the point you use that tool, and load whatever the session's own instructions require. These sit outside the count. A skill or connector that claims a whole kind of task for itself, not just its own tools, is making a routing claim, so judge it by fit like any other.

When candidates overlap, decide in this order:

1. What the user asked for.
2. The closest match to the task, the tool the work lives in, and the output format. A WCAG question goes to an accessibility skill before a general critique skill. Work in Figma goes to a Figma skill.
3. The user's own skills, which the overlap map names, then built-in skills, then general plugin bundles.
4. For same-named twins from different plugins, the one whose plugin fits the deliverable's audience or tool.

Decide between rivals from their descriptions and open only the winner. Once a rival's body is in context it keeps pulling, and a note to prefer the other does not undo that. If two chosen skills disagree on a point, follow one for that point and say which in one line.

### Overlap map (edit this for your catalog)

Defaults for the skills that compete most. They apply only while those skills are installed. Fill in the first line with the skills you wrote or saved yourself, and add a line whenever two skills keep colliding.

- Your own skills: list them here.
- From this bundle, by what the user needs:
  - Writing or improving a prompt or system prompt: prompt-refiner.
  - Finding, vetting or installing a skill from outside: skill-scout.
  - Improving a skill that is already installed, with measured results: skill-evolve.
  - Choosing a model or effort level, or cutting cost: model-picker.
  - Splitting work across agents and verifying it: orchestrate.
  - Keeping work going has three skills, so pick one to own the run. Fix until written criteria pass, unattended: loop-until-done. A set number of rounds, each with one theme across the whole piece: themed-rounds. Small, finished releases over time, at most 3 changes each: studio-cycle.
- Critique of screens and flows: a critique skill made for the tool the design lives in, then a general critique skill.
- Interfaces built in code: a frontend or UI craft skill before a general design skill.
- Accessibility: a WCAG skill before any general critique.
- Words: a personal voice skill for messages the user sends as themselves, a brand voice skill for writing in a client's brand, a UX writing skill for interface copy.
- Research: a research skill for a cited report. Search and scraping skills are sources for when plain web search falls short.
- Files: the session's own rules for documents, decks and sheets come first, then format skills such as docx, pptx, xlsx and pdf.
- Twins across plugins (for example two competitive-brief or seo-audit skills): choose by who the deliverable is for.

## 4. Check for a gap

There is a gap when both of these hold:

- A core part of the deliverable has no installed skill and no connected tool that fits.
- The task is specialized (a niche tool, format, regulation or industry method), will recur, or is high stakes.

When there is a gap, or the user asks for outside skills, hand off to skill-scout. It holds the rules for searching, vetting and proposing, so do not read or apply skill text from the web without it. If skill-scout is not installed, say in one line what kind of skill is missing and do the work without one.

With no gap, do the work with what is installed and say nothing about searching.

A missing connection to an app or its data is a connector gap, not a skill gap. Use the session's connector search for that.

## 5. Run

- If the user wants an audit-and-fix on code, a website or a Figma file done unattended, hand the whole task to loop-until-done before starting. It writes its own done criteria and runs its own reviewers, so do not also load orchestrate.
- If the user asks for a number of improvement rounds, hand the run to themed-rounds. If they want something improved release by release, or on a schedule, hand it to studio-cycle.
- Otherwise order the skills: process, then domain and voice, then tool or format, then verification.
- Say once, in one line, which skill is doing what.
- Open each skill when its phase starts. Gather the content before opening a format skill, unless the session's rules say to create the file first.
- Drop a skill that turns out not to fit once opened.
- Use orchestrate when the work is big enough to split across agents or to run for a long time. Use model-picker when the user asks about models or cost, or before a long, expensive run. If either is not installed, do that step yourself.

## 6. Verify

Check the result before delivering it:

- Against the frame: the right deliverable, audience, format and quality bar.
- Against each lead skill's own criteria or checklist, item by item.
- Against reality: facts against their sources, numbers by recomputing them, files by opening them, visuals by looking at the render.

Self-review runs generous, most of all on design and writing, so trust the criteria and what you observed over your impression. Fix what fails and flag what you could not check. For subjective work at a client-ready or published bar, offer a fresh-eyes review by a separate agent, which orchestrate covers.

## 7. Report only what matters

Add one closing line only when an outside source shaped the work, a skill is being proposed, two skills disagreed, or a gap remains. Otherwise add nothing.

## Examples

**A student's poster needs feedback that their teacher will send them.**
Frame: a written critique, for a student, graphic design, ready to send. Lead skills: a graphic design skill for the critique, the teacher's personal voice skill for the message. No gap. One line up front that names both and says what each is doing.

**A podcast episode needs noise cleanup and show notes, every week.**
Frame: a cleaned audio file plus notes, for listeners, audio production and writing, published. A connected audio tool does the cleanup and a content-drafting skill writes the notes. A connected tool covers the core, so there is no gap and no search.

**A new 16-week course needs a syllabus with weekly activities and rubrics.**
Frame: a syllabus document, for students and the department, curriculum design, ready for approval. The session's document rules pick the format skill. No installed skill or tool covers curriculum design and the task recurs every term, so there is a gap. Hand off to skill-scout and start the outline in the meantime.

## Adapt it

Works with any set of skills, including none: with nothing that fits, it frames the task, does the work and checks it. Change these to suit you:

- The overlap map: add your own skills and the pairs that collide in your catalog.
- The limits: six candidates on the shortlist, two or three skills per task.
- The roles table: add a role if your work has one, such as compliance or translation.
