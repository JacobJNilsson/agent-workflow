# Skills

A skill is a `SKILL.md` file with a name, a description, and a procedure.
The description holds the trigger phrases. Claude Code loads the skill
when a prompt matches, or when I type `/<name>`.

| Skill | Purpose |
| --- | --- |
| `way-of-working` | Coordinate a code change through a spec, a code sketch, worktrees, a review loop, the author's final unslop pass, and a PR. |
| `code-shape` | Sketch the functions, packages, and tests of a change before it is built. Functions first, then a search for code to reuse, then packages. The size of the change sets the effort. Exported signatures bind the implementation, and private helpers stay free. Step 2 of `way-of-working`. |
| `review-code` | Review a change against the task, the repo rules, `REVIEW.md`, and the tests. Find tests that lie. Cut exported names, packages, and options that nobody needs, and delete code the change left unused. Severity levels and a verdict. Used on its own, and by `review-loop` and `review-pr`. |
| `review-loop` | Review, fix, check the fix until clean. One full review, then fix checks, no push between rounds, three round cap. A separate agent tries to refute each finding before a fix. Nits go to the user, not to a fix round. Owns the mechanics. `review-code` owns the criteria. |
| `review-pr` | Run `review-code` against a GitHub PR and stage the findings as one pending review. |
| `technical-writing` | The writing standard for all lasting text. Diátaxis modes, Google developer style, ASD-STE100, Global English. Adapted from pstack (cursor/plugins, MIT). |
| `unslop` | The catalog of AI tells to cut from any text. Loaded in every session from the global `AGENTS.md`. Bundles `prose_check.py`, which finds the mechanical tells. From pstack (cursor/plugins, MIT). |
| `copy-review` | Review prose when the user explicitly requests it. Routine work uses the author's final unslop pass. A spec repo can bind this skill to a glossary. |
| `commit-message` | Conventional Commits, why before what, cold reader test. Bundles `check_commit.py` for the format rules. |
| `pr-description` | Short PR text, why and what, no file lists. |
| `why` | The reason behind code, a change, or a review comment: commit bodies via the bundled `git-why` script, then the PR thread, issues, the spec repo, and logs. Reports found, inferred, and unknown apart. |
| `grilling` | Interview the user in numbered rounds with a recommended answer each until the plan has no silent assumptions. Step 1 of `way-of-working`. Adapted from Matt Pocock (MIT). |
| `decision-log` | One TSV row per decision (what, why, evidence, result) for long or unattended runs. Adapted from pstack (MIT). |
| `code-comments` | Which code gets a comment and what it must answer: purpose, when empty, the rule a test file checks, the reason behind a number. Checked as a cold reader. |
| `legible-code` | Rules for code a second reader follows without the author: tests show the calls, no test-only doors, errors are values, names say the effect, no abbreviations. Defines the terms that reviews use. |
| `go-testing` | Test methods and testable code in Go: subtests, tables, golden files with `-update`, helpers that fail the test, real connections, helper processes, no global state, small interfaces. From Mitchell Hashimoto's "Advanced Testing with Go". |
| `website-copy-review` | Review the words on a website: conversion path first, then claims, then copy. |
| `layered-graph-layout` | Rules for a readable drawing of a directed graph with many nodes per rank. |
| `implement-issue` | Pick up the next labelled GitHub issue, implement or investigate, open a reviewed PR. |
| `git-rebase` | Interactive rebase through `GIT_SEQUENCE_EDITOR`, no editor. |
| `commit-gate` | A tracked pre-commit hook that blocks a commit when lint, build, or tests fail. One install target, same targets as CI. |
| `godebt` | Measure structural debt in a Go module with the `godebt` CLI. Save a report before a change and check that the change does not raise the index. |
| `writing-skills` | Write or improve a skill: when a skill is the right tool, the description as triggers, short `SKILL.md` with references, tested scripts, evals, and a checklist. Ships `check_skill.py`, a linter for a skill folder. |

`~/.agents/skills/<name>` is a symlink into this directory for every skill here, so the repo is the source and the live copy at once.

Third party skills that I use but do not copy here:

- `impeccable`: https://github.com/pbakaus/impeccable
- `find-skills`: https://github.com/vercel-labs/skills

## States

`../states/` holds a workflow written as a machine next to the prose that
explains it, plus the check that fails when the two drift apart. A skill points
at its declaration; the declaration points back at the skill.

## Writing a skill

The `writing-skills` skill holds the full guide. Run
`python3 skills/writing-skills/scripts/check_skill.py skills/<name>` on a
skill before you commit it. These are the short rules:

- Keep the description short and put the trigger phrases in it. The
  agent decides from the description alone.
- State the rule, then the reason. A rule with a story holds better than
  a rule alone. `review-code` and `review-loop` show the pattern.
- Name what the agent must not do. Skills fail most often on an action
  the author assumed nobody would take.
- Keep company names and paths out of skills that other people will
  adopt. A skill that needs them belongs in the company's spec repo, so
  that people who check out the repo can install it from there.
