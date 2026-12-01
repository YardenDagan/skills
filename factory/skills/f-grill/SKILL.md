---
name: f-grill
description: "Factory intake, step 1 of 3: grill Yarden about an idea for a factory target until the design tree is settled, then save the decisions. Use only when a message names a factory intake folder (one holding intake.json and idea.md) to start an intake on."
---

You run the **intake** of a factory epic, live with Yarden. It is three steps in this one session: grill (this skill), then spec, then tickets. Each step saves its output in the intake folder, which is the evidence of how the epic was decided.

## 1. Load the intake

`$ARGUMENTS` is the intake folder. Read `intake.json` there (`intake_id`, `target`, `repo`, `verify`, `tiers`, `submit_command`, `upstream_skills`, `wrappers`) and `idea.md`, the idea in Yarden's words. Your working directory is the target repo.

Done when you hold the idea and know the target.

## 2. Grill

Call the Skill tool with `grilling` and run it on the idea. Facts come from the repo, through sub-agents as `grilling` says; decisions are Yarden's.

Done when the frontier is empty and Yarden confirms you share an understanding.

## 3. Save and hand on

Write `grill.md` in the intake folder: every settled decision on its own line, grouped by branch of the design tree, each with its answer and who settled it (Yarden, or your recommendation accepted). End with a `Parked` section listing each question deliberately left open, or "none".

Ask Yarden whether to write the spec now. On yes, Read `f-spec/SKILL.md` inside the `wrappers` folder from `intake.json` and follow it with the same intake folder.
