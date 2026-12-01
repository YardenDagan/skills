# Fork notes

This is Yarden's fork of `mattpocock/skills`. Upstream files are never edited here, so merging
upstream never conflicts. Everything below is owned by the fork.

| Path | Why |
|---|---|
| `FORK-NOTES.md` | This list. |
| `factory/.claude-plugin/plugin.json` | A second plugin, `factory`, holding the wrappers. Upstream's `plugin.json` lists its skills explicitly, so wrappers anywhere under `skills/` would only load by editing that upstream file. |
| `factory/skills/f-implement/SKILL.md` | Factory build stage: one ticket, headless, through upstream `implement` and `tdd`. |
| `factory/skills/f-review/SKILL.md` | Factory review stage: read-only, headless, through upstream `code-review`. |
| `factory/skills/f-grill/SKILL.md` | Factory intake, step 1: interactive, through upstream `grilling`; saves the decisions. |
| `factory/skills/f-spec/SKILL.md` | Factory intake, step 2: through upstream `to-spec`; the spec goes to the intake folder. |
| `factory/skills/f-tickets/SKILL.md` | Factory intake, step 3: through upstream `to-tickets`; writes `tickets.json` and submits it to the factory. |
| `factory/skills/f-retro/SKILL.md` | Factory retrospective: headless, through upstream `retro`; writes candidates, applies none. |

## Loading

A factory run loads both plugins and turns off the globally installed copies:

```sh
claude -p "/factory:f-implement <run-input.json>" \
  --plugin-dir ~/git/skills --plugin-dir ~/git/skills/factory \
  --settings '{"enabledPlugins":{"mattpocock-skills@claude-plugins-official":false, ...}}' \
  --allowedTools "Read(~/git/skills/**)" ...
```

The wrappers read upstream skill files through `${CLAUDE_PLUGIN_ROOT}/../skills/...`, so the run needs
read access to this repo.

## Upstream updates

Fetch, read the diff, merge, run the factory evals, tag `factory-YYYY-MM-DD` (`.2` for a second tag that
day), push, and bump `skills_tag` in the home repo's `factory/versions.json`. The full routine, with the eval
comparison that decides keep or revert: `docs/factory/upstream-updates.md` in the home repo.
