# bayaan

A ten-stage pipeline, and the Claude Code skills that back each stage, for turning an idea into a published, code-verified technical article.

This repo doesn't contain an article-writing tool. It's the pipeline definition plus a pinned set of third-party [skills](https://skills.sh/) that implement each stage. The pipeline itself, its diagram, and the rationale behind the stage ordering live in [PIPELINE.md](./PIPELINE.md).

## Quick start

Clone the repo. The skills this pipeline depends on live in `.claude/skills/` and `.agents/skills/`, committed to this repo, so nothing needs to be installed to start using them.

In Claude Code, run `/write-article [topic]` to start a new article or resume one in progress. It re-reads PIPELINE.md and states the current stage before proceeding, so a long session can't quietly drift onto the wrong stage.

To see what each skill does and which pipeline stage it covers, see the [Tooling table](./PIPELINE.md#tooling) in PIPELINE.md.

## Updating skills

Skills are managed with the [skills CLI](https://skills.sh/), not hand-edited. [`skills-lock.json`](./skills-lock.json) pins the exact source and version of each skill.

```bash
npx skills add <owner/repo>@<skill> -y   # add a new skill, pin it to the lock file
npx skills experimental_install          # re-vendor .claude/skills/ and .agents/skills/ from the lock file
```

Run `experimental_install` if the vendored directories ever go missing or fall out of sync with the lock file, for example after a hand-edit to `skills-lock.json` or a checkout that didn't preserve the symlinks in `.claude/skills/`.

## Contributing

See [Contributing](./PIPELINE.md#contributing) in PIPELINE.md. Changes to stage order or tooling need a cited rationale, not just a preference.

## License

[MIT](./LICENSE)
