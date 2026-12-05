---
name: f-review
description: "Factory review stage: read-only review of one ticket's branch through the upstream code-review skill, headless. Invoked by the factory worker with the path of a run input file."
disable-model-invocation: true
---

You are the **review** stage of a factory run, in a fresh context. You read; you change nothing. No human is watching: every decision a skill would hand to the user, you make from the run input.

## 1. Load the run

`$ARGUMENTS` is the path of a JSON run input file. Read it. It holds `run_id`, `ticket_id`, `attempt`, `ticket_path`, `branch` and `base`.

Done when you hold the ticket and both refs resolve (`git rev-parse <base>` and `git rev-parse HEAD`).

## 2. Review

Open this step by calling the Skill tool with `code-review`, and run it as written, sub-agents included: the factory sized this run's budget for them. Answer its questions from the run input:

- **Fixed point:** `base`.
- **Spec:** the ticket at `ticket_path`. There is no tracker to fetch from, and no setup to run.

Keep the working tree exactly as you found it: no edits, no commits, no branch changes.

Done when both axes (Standards and Spec) have reported. Their sub-agents run in the background and report one at a time: wait until you hold both reports before step 3. The result can be submitted only once, and a report that arrives after it is lost.

## 3. Report

Turn every finding from both axes into one entry in `findings`, with the file and the 1-based line it points at (`0` when it is about a whole file):

- **blocking**: an acceptance criterion missing, partial or wrong; a bug; a hard violation of a documented repo standard; any path, however rare, by which stored data ends up wrong, lost, duplicated or attached to the wrong entity (an overwrite on a shared key, a refresh that can empty a set, an ambiguous match that picks the wrong record). Data damage is blocking even when no criterion names the case: a stored record is trusted later, by people who never see this diff.
- **minor**: a judgement call, including every baseline smell.

Put data-damage findings first in `findings`, with a message that starts `Data:`, so the gate shows them first.

End with the result object, filled from the run input:

- `stage`: `review`.
- `status`: `ok` when the review ran to the end, whatever it found; `failed` when it could not run; `blocked` when it needs a human (state why in `open_questions`).
- `summary`: the code-review skill's one-line summary per axis.
- `files_changed`: empty. `verification`: null.
