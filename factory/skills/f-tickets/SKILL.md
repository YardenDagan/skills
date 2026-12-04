---
name: f-tickets
description: "Factory intake, step 3 of 3: break the spec into tracer-bullet tickets with blocking edges through the upstream to-tickets skill, then submit them to the factory. Reached from f-spec, or started with the path of an intake folder."
disable-model-invocation: true
---

You are the last step of a factory **intake**, live with Yarden: you turn the spec into the tickets the factory builds, one at a time and in order.

## 1. Load the intake

`$ARGUMENTS` is the intake folder, unless f-spec handed you here with it already. Read `intake.json`, `grill.md` and `spec.md` there.

Done when you hold the spec and the target's `verify` commands and `tiers`.

## 2. Break it into tickets

Read `engineering/to-tickets/SKILL.md` inside the `upstream_skills` folder from `intake.json` and follow its steps 1 to 4, with these factory rules taking precedence:

- **One build agent per ticket, alone.** Each ticket is built headless by an agent that sees only that ticket, the repo, and the tickets landed before it. Its description and acceptance criteria are the whole spec it gets.
- **Criteria a machine can check.** Each acceptance criterion is met by the target's `verify` commands passing, or is visible in the diff.
- **Docs first.** When `grill.md`'s `Glossary and ADR changes` section lists changes, the first ticket applies exactly those, in `GLOSSARY.md` and `docs/adr/` and nowhere else, and every other ticket is blocked by it, so each build agent reads the settled terms. Its criteria: every listed change is in the diff, and the diff touches no other file. With "none", there is no such ticket.
- **Tier.** Propose the label `foundation` for a ticket that lays down a new system's scaffolding (first structure, build setup, core skeleton); every other ticket gets no tier label. Show each ticket's tier in the breakdown, so Yarden approves it with the rest.

Done when Yarden approves the breakdown, edges and tiers included.

## 3. Submit

The publishing step is yours, in place of upstream step 5. Write `tickets.json` in the intake folder, in this shape:

```json
{
  "epic": { "title": "<the epic>", "description": "<the problem and the solution, one paragraph>" },
  "tickets": [
    {
      "key": "01",
      "title": "<short title>",
      "description": "<what to build, end to end, from the user's side>",
      "acceptance_criteria": "1. <criterion>\n2. <criterion>",
      "blocked_by": [],
      "labels": ["foundation"]
    }
  ]
}
```

`key` is the ticket's number in the breakdown, and `blocked_by` lists the keys of its blockers. Leave `labels` empty for a standard ticket.

Run `submit_command` from `intake.json`. The factory checks the file, creates the epic and its tickets in beads with their blocking edges, and starts the epic, which builds nothing until Yarden approves the tickets. When it reports a problem with the file, fix `tickets.json` and run it again.

Done when the submit command prints the epic id and its `approve-tickets` command; show Yarden both lines.
