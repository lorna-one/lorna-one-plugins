# CLAUDE.md: Lorna plugins

Claude Code plugins for Lorna (<https://lorna.one>). The source is `plugins/` in
`lorna-one/lorna-one`. The public repo `lorna-one/lorna-one-plugins` is a copy, rebuilt
by `scripts/export-plugins.sh` on every merge to main, so a change made only there is
lost. Edit the source.

## Rules

- Lorna advocates. She never predicts outcomes, never acts for the user, and never
  invents law or deadlines. Each plugin's `references/guardrails.md` changes only together
  with `docs/guardrails.md` and `packages/core/src/guardrails.ts`, and with an eval.
- A legal or process fact carries `(verify)` until it is checked against the primary
  source, with that source and the date checked.
- No real case details, quoted scraped posts or secrets in skills, references, examples
  or evals. Nothing from `archive/`.
- Skill text with YAML frontmatter is not run through Biome; it breaks the frontmatter.

## Skills

- `skill-creator` when writing or restructuring a `SKILL.md` or its description.
- `humanizer` on anything a user reads (replies the skill shapes, READMEs);
  `copy-edit` for the README pitch; `copy-proof-check` before a README claim ships.
- `design-system-rat` for plugin icons.
- `code-review` before a PR is marked ready.

Skills not installed in the session are skipped with a one-line note.

## Tests

- `claude plugin validate plugins/<name>` after every edit to a skill or `plugin.json`.
- `claude plugin eval plugins/<name>` for behaviour. Cases live in
  `plugins/<name>/evals/<case>/` (`prompt.md` and `graders/`).
- Evals follow `docs/methods.md`: the pass mark is written down and committed before
  the run; new cases are written blind and held out from any tuning they judge; every
  run is reported, failures included; a moved pass mark is recorded as moved.
- A behaviour change brings a new or changed eval in the same PR, and the PR says what
  it was tested with.
