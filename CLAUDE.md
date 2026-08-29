# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

bayaan is a ten-stage pipeline definition, plus a pinned set of third-party Claude Code skills that implement each stage, for turning an idea into a published, code-verified technical article. There's no article-writing application here to build or run: this repo *is* the pipeline and its tooling. [PIPELINE.md](./PIPELINE.md) is the source of truth for stage order and rationale; don't duplicate its content here or re-derive a stage order from scratch.

## Commands

There's no build, lint, or test step; this repo has no source code to compile. The vendored skills in `.claude/skills/` and `.agents/skills/` are committed, so nothing needs to be installed to use them. The only tooling is the [skills CLI](https://skills.sh/), needed when adding or restoring a skill:

- `npx skills add <owner/repo>@<skill> -y`: add a new skill and pin it to `skills-lock.json`.
- `npx skills experimental_install`: re-vendor `.claude/skills/` and `.agents/skills/` from `skills-lock.json`, if they ever go missing or fall out of sync with it.

Never hand-write or hand-download a skill directly into `.claude/skills/` or `.agents/skills/`; go through the CLI so the lock file stays accurate.

## Architecture

- `PIPELINE.md`: the ten stages, the loop-back diagram, and the [Tooling table](./PIPELINE.md#tooling) mapping each stage to the skill that backs it. Read this first.
- `skills-lock.json`: the pin manifest (source repo, path, content hash per skill). This is what `experimental_install` reads; treat it like a lockfile, not something to hand-edit.
- `.claude/skills/<name>` and `.agents/skills/<name>`: the vendored skills. `.claude/skills/<name>` is a symlink to `../../.agents/skills/<name>`, which holds the actual `SKILL.md` content copied at install time. Both are committed; they're vendored copies, not a rebuildable cache, so the pipeline still works even if an upstream skill repo renames or removes a skill later.
- `.claude/agents/reader-tester.md`: a custom subagent (not a vendored skill) for stage 6, which requires a fresh, context-free reader rather than a skill invoked in the main conversation.

## Working an article

Use `/write-article [topic]` to start a new article or resume one already in progress; it forces a re-read of PIPELINE.md and a stated stage before proceeding, rather than trusting whatever stage the conversation drifted to.

Work through the stages in PIPELINE.md's order, one at a time.

- Don't skip stage 5 (fact-check) before stage 7 (unslop). Verifying a claim after the prose has been rewritten risks the rewrite silently changing what was verified.
- Don't skip stage 3 (verify code) before stage 4 (draft). Drafting prose around unverified code produces the exact fabrication problem fact-checking exists to catch later.
- If a loop-back condition in the [diagram](./PIPELINE.md#pipeline-at-a-glance) triggers (structural rework, missing source, changed dependency), go back to the stage the diagram points to instead of pushing forward with a broken draft.

For each stage, check the [Tooling table](./PIPELINE.md#tooling) for the installed skill(s) that cover it and invoke them. Stages marked `n/a` are human judgment calls. Do those directly; don't force a skill onto them. Where a stage lists more than one skill, the table's Status column states each one's role and invocation order; don't assume row order is invocation order.

## Stage 6: reader testing

Stage 6 calls for "a fresh, context-free instance" to read the draft cold. Use the `reader-tester` subagent (`.claude/agents/reader-tester.md`) for this. Don't do it yourself in the main conversation. You've watched the draft take shape and can't read it cold anymore.

## Skills

Skills are pinned in `skills-lock.json` and vendored into `.claude/skills/` and `.agents/skills/`, both committed to this repo. To install the pinned set: `npx skills experimental_install`. Don't hand-write or hand-download a skill into either directory; if a skill needs to change, change it through the skills CLI and update the lock file.
