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

Also call the Skill tool with `domain-modeling`, and hold the idea against the target's `GLOSSARY.md` (or the glossaries a `GLOSSARY-MAP.md` names) and its ADRs in `docs/adr/`. Every clash is a question in the round it belongs to, with your recommended resolution:

- a term the glossary lists under _Avoid_;
- a glossary term the idea uses with another meaning, or two meanings for one word;
- a rule, number or formula that differs from an accepted ADR, which means amending or superseding that ADR;
- a new concept the glossary lacks a term for.

The intake writes nothing to the repo: where `domain-modeling` says to edit `GLOSSARY.md` or write an ADR, collect the change for `grill.md` instead.

Done when the frontier is empty and Yarden confirms you share an understanding.

## 3. Save and hand on

Write `grill.md` in the intake folder: every settled decision on its own line, grouped by branch of the design tree, each with its answer and who settled it (Yarden, or your recommendation accepted). Then a `Glossary and ADR changes` section: each change on its own line, naming the file (`GLOSSARY.md`, or the ADR by number and title, new ones numbered after the highest in `docs/adr/`), what changes in it, and for a replaced ADR its new status line (`Status: superseded by ADR NNNN`); or "none" when the target has no glossary or ADRs, or nothing clashed. End with a `Parked` section listing each question deliberately left open, or "none".

Ask Yarden whether to write the spec now. On yes, Read `f-spec/SKILL.md` inside the `wrappers` folder from `intake.json` and follow it with the same intake folder.
