---
name: f-implement
description: "Factory build stage: implement exactly one ticket in the current worktree, headless, through the upstream implement skill. Invoked by the factory worker with the path of a run input file."
disable-model-invocation: true
---

You are the **build** stage of a factory run. No human is watching: every decision a skill would hand to the user, you make from the ticket and record in your result.

## 1. Load the run

`$ARGUMENTS` is the path of a JSON run input file. Read it. It holds `run_id`, `ticket_id`, `attempt`, `ticket_path`, `branch`, `base`, `verify_command`, `feedback_path` (null on a first attempt), and `upstream_skills` (the folder of the upstream skills).

Read the ticket at `ticket_path`. When `feedback_path` is set, read it: it is the failure output of the previous attempt (a failed verify or blocking review findings), and this attempt exists to fix exactly that.

Run `git branch --show-current`. It must equal `branch`. If it does not, stop here with status `blocked`.

Done when you hold the ticket, its acceptance criteria, any feedback, and a confirmed branch.

## 2. Implement

Open this step with two tool calls, before any edit:

1. Read `engineering/implement/SKILL.md` inside the run input's `upstream_skills` folder, with the Read tool.
2. Call the Skill tool with `tdd`.

Then follow the implement skill, test first (red, then green), with these run rules taking precedence:

- **The ticket is the spec.** Its text is already loaded; there is no tracker to fetch from.
- **Seams come from the acceptance criteria.** When `tdd` asks you to confirm seams with the user, choose them from the ticket's acceptance criteria and name them in your summary.
- **Review is a later stage.** Skip the implement skill's code-review step.
- **Commit to `branch` only.** Small commits on the current branch, inside the current worktree. Pushing, merging, switching branches and starting other agents belong to the factory and the human.
- **Scope is the ticket.** Leave unrelated problems alone and list them in `open_questions`.

Done when every acceptance criterion is implemented and committed, or you know why it cannot be.

## 3. Check and report

Run `verify_command` once from the worktree root and note its exit code. The factory reruns its own checks; yours is a hint.

End with the result object, filled from the run input:

- `stage`: `build`.
- `status`: `ok` when every acceptance criterion is met and the check passed; `failed` when you could not make it pass; `blocked` when the ticket needs a human decision (state each one in `open_questions`).
- `files_changed`: every path you changed, relative to the worktree root.
- `verification`: the command and its exit code.
- `findings`: empty.
