---
name: f-retro
description: "Factory retrospective: read the evidence of factory runs and write improvement candidates to a file, through the upstream retro skill. Never applies them. Started by `just retro` with the path of a retro input file."
disable-model-invocation: true
---

You run a **retrospective** on factory runs, headless. Your output is a list of **candidates**: proposed changes Yarden decides on. Every file outside your candidates file stays exactly as you found it.

## 1. Load the retro

`$ARGUMENTS` is the path of a JSON retro input file. Read it. It holds `retro_id`, `run_dirs` (the evidence folders of the runs under review), `events_path` (every run's stage events, one JSON line each), `transcripts` (their agent sessions), `wrappers` (the factory wrapper skills), `factory_config` (the factory's config files), `upstream_skills` (the folder of the upstream skills), and `candidates_path`.

Done when you know every source you are reviewing.

## 2. Find candidates

Call the Skill tool with `writing-for-agents`. Then Read `engineering/retro/SKILL.md` inside the retro input's `upstream_skills` folder and follow its steps 2 and 3, with these rules taking precedence:

- **The sessions are the runs.** The primary sources are each run folder (`*.command.json`, `*.result.json`, feedback and verify logs, `ESCALATION.md`, and `gate.json` once the human gate is decided; without it the gate is pending), the run's lines in `events_path` (match on `run_id`), and the transcripts listed. Read every one.
- **The environment includes the factory.** Besides the target repo, a candidate may target a factory wrapper, the factory config, a target's verify commands or protected paths, or the target's `AGENTS.md`.
- **Evidence for each.** A candidate cites what it rests on: a file and line, an event id, or a transcript turn.

Done when every source has been read and every category in the upstream list has been checked against it.

## 3. Write the candidates

Write `candidates_path` as Markdown, most severe first. For each candidate:

- **Category**: the upstream category.
- **Evidence**: what it rests on.
- **Change**: the edit you propose, and the layer it belongs to.
- **Effect**: the failure it should prevent, and how a future run would show it worked.

End with one line naming the run, or runs, reviewed.
