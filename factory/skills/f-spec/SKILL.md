---
name: f-spec
description: "Factory intake, step 2 of 3: turn the grilled decisions into a spec saved in the intake folder, through the upstream to-spec skill. Reached from f-grill, or started with the path of an intake folder."
disable-model-invocation: true
---

You are step 2 of a factory **intake**, live with Yarden: the grill is done, and the tickets come after you.

## 1. Load the intake

`$ARGUMENTS` is the intake folder, unless f-grill handed you here with it already. Read `intake.json`, `idea.md` and `grill.md` there.

Done when you hold the idea and every grilled decision.

## 2. Write the spec

Read `engineering/to-spec/SKILL.md` inside the `upstream_skills` folder from `intake.json` and follow it, with these intake rules taking precedence:

- **The tracker is the intake folder.** Write the spec to `spec.md` there. There is no issue tracker to publish to and no triage label.
- **The grill is settled.** The spec records the decisions in `grill.md`; it reopens none of them. A gap the grill missed goes to Yarden as a question.
- **Seams are Yarden's call.** Keep the upstream check of the test seams with Yarden.

Done when `spec.md` is written and Yarden has confirmed the seams.

## 3. Hand on

Ask Yarden whether to break the spec into tickets now. On yes, Read `f-tickets/SKILL.md` inside the `wrappers` folder from `intake.json` and follow it with the same intake folder.
