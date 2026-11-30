# Fork notes

This is Yarden's fork of `mattpocock/skills`. Upstream files are never edited here, so merging
upstream never conflicts. Everything below is owned by the fork.

| Path | Why |
|---|---|
| `FORK-NOTES.md` | This list. |
| `factory/.claude-plugin/plugin.json` | A second plugin, `factory`, holding the wrappers. Upstream's `plugin.json` lists its skills explicitly, so wrappers anywhere under `skills/` would only load by editing that upstream file. |
| `factory/skills/f-implement/SKILL.md` | Factory build stage: one ticket, headless, through upstream `implement` and `tdd`. |
| `factory/skills/f-review/SKILL.md` | Factory review stage: read-only, headless, through upstream `code-review`. |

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

`git fetch upstream`, read the diff, `git merge upstream/main`, run the factory evals, tag
`factory-YYYY-MM-DD`, and bump `skills_tag` in the home repo's `factory/versions.json`.
