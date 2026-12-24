# How I work with LLM agents

This repo collects the files that shape how I work with Claude Code. It
is a snapshot for the team, taken 2026-08-26. The live copies stay in my
home directory and in each product repo. Read this file first. It
explains the system. The other directories hold the source files.

## The idea in one paragraph

The agent is a coordinator, not a typist. It writes a spec with me, sends
investigation and code work to worker agents, and runs an impartial review
loop. Each author finishes with an `unslop` pass on their text. Every rule the
agent must follow lives in a file that the agent reads. A rule that is
not in a file does not exist for the agent.

## The layers

Instructions load from the outside in. Each layer adds rules for a
smaller scope.

| Layer | File | What it holds |
| --- | --- | --- |
| Global | `~/.claude/CLAUDE.md`, `~/AGENTS.md` | Rules for every project. Model policy, PR comment ban, writing rules. |
| Workspace | `~/Developer/carboncloud/CLAUDE.md` and `AGENTS.md` | Points the agent at each repo's own guide and at the spec repo. |
| Repo | `<repo>/AGENTS.md`, `STYLEGUIDE.md` | Commands, architecture, review rules. `CLAUDE.md` in each repo is one line, `@AGENTS.md`. Not copied here, read them in each repo. |
| Skills | `~/.agents/skills/<name>/SKILL.md` | Reusable procedures the agent runs on a trigger phrase. |
| Agents | `~/.agents/agents/<name>.agent.md` | Personas for a subagent. |

Copies of the global and workspace layers live under `instructions/`. The repo layer stays in each repo. Skills and agents live under `skills/` and `agents/`.

Two conventions make the layers hold together:

- `CLAUDE.md` files only contain `@AGENTS.md`. The rules live in
  `AGENTS.md`, so other tools read the same file.
- `~/.claude/skills` is a symlink to `~/.agents/skills`, and each entry
  there is a symlink into `skills/` in this repo. One checkout serves
  every tool, and an edit in either place is the same edit.
- `~/.config/agents/models.env` is a symlink to `config/models.env` in
  this repo. It maps the fast, mid, and deep model tiers to Claude Code
  models. A skill, brief, or job names a tier and reads this file for the
  model. Create the link once:

  ```sh
  mkdir -p ~/.config/agents
  ln -s "$PWD/config/models.env" ~/.config/agents/models.env
  ```

## The workflow

The `way-of-working` skill is the spine. For a task that changes code:

1. **Spec together.** Grill the open decisions in numbered rounds, draft
   product behaviour for the spec repo, spawn investigation agents while
   the spec forms.
2. **Sketch the code shape.** List the functions, their packages, and
   the tests before any code. Functions come first, then a search for
   code to reuse, then packages. The size of the change sets the effort.
3. **Implement in worktrees.** Worker agents write the code in their own
   git worktrees off `origin/main`. Each brief carries the repo's
   `AGENTS.md`, the style guide, the glossary terms, and the test rules.
   Workers may not edit the spec. Tests come from the spec, before the
   code.
4. **Review loop.** A fresh review agent judges the change, and whether
   less code and fewer exported names could reach the goal. A fix agent
   fixes. Each later round checks only the fixes, both for defects and for
   size, at most three rounds in all. No push between rounds. Fixes land as fixup commits.
5. **Author's final unslop pass.** Once the author considers the work
   finished, point them to `unslop` for a pass on all text they wrote or
   changed. The author edits directly, with no findings or verdict.
6. **Open the PR.** Draft PR, short description, why before what.
7. **Review feedback.** Fixup commits while the review runs. Rebase and
   autosquash when the review is green.

Skills that carry each step: `way-of-working`, `grilling`,
`review-code`, `review-loop`, `technical-writing`, `unslop`,
`code-shape`, `decision-log`, `commit-message`, `pr-description`, `git-rebase`. To write or improve a skill, use `writing-skills`. See `skills/README.md` for the full list.

## The rules that matter most

Each rule links to the file that states it.

- **The main loop coordinates. Workers produce.** The agent never writes
  code in the main conversation. It investigates, designs, and briefs a
  worker. See `skills/way-of-working/SKILL.md`, step 4.
- **Briefs carry the repo guidance.** A subagent starts with an empty
  context. The harness loads no `AGENTS.md` for it. Every brief pastes
  the relevant rules. Same step.
- **Pin the model on every subagent.** Subagents inherit the session
  model. A large fan-out on the top model burns the usage limit. See
  `instructions/global/CLAUDE.md`.
- **Lasting text follows the `technical-writing` skill.** Active voice,
  at most 25 words per sentence, one word for one meaning, no em-dashes,
  no semicolons. This covers comments, commits, PR text, and specs. The
  `unslop` skill covers chat too.
- **One full review, then fix checks.** The first reviewer gets the
  change and the task, and nothing else. Each later reviewer gets the
  findings and the fix diff, and judges only the fix. A full review every
  round finds something new each time, and the loop never settles.
- **Every review judges size as well as correctness.** It lists every
  exported name, package, flag, and option that the code under review adds,
  counts the callers of each, and cuts the ones nobody needs. The first
  review judges the whole change. A fix check judges only the fix diff. See
  `skills/review-code/SKILL.md`.
- **The spec is the reference.** Workers cannot amend the document they
  are judged against. A needed spec change goes up to me.

## The spec repo

One repo in the workspace holds what the product should do and the words
we use for it. The workspace `AGENTS.md` names it. It is written for
agents and for the team. Before an agent writes lasting text, it reads
`GLOSSARY.md`. When review feedback settles a term, the term goes into the
glossary in the same session. Other repos never mention the spec repo. A
PR states the reason for a behaviour in its own text. The repo's own
`AGENTS.md` sets the structure and the language rules.

## Where a correction goes

A correction from the user or a reviewer becomes a rule in the skill that
governs that step, so every future brief carries it. A rule that is
specific to one repo goes in that repo's `AGENTS.md` or style guide. The
agent's session memory is a holding place for task state, not a home for
rules.

## Tools and plugins

- Skills installed from elsewhere: `impeccable` (pbakaus/impeccable) for
  frontend design work, `find-skills` (vercel-labs/skills) to discover
  more skills.
- Plugins: `gopls-lsp`, `typescript-lsp`, `figma`, `understand-anything`.
- `git-why`: prints the commit messages behind a line range instead of a
  blame table. The `why` skill bundles it. https://github.com/JacobJNilsson/git-why

## Scripts in skills, and the evals that prove them

An agent does some steps by hand each time, such as counting words, checking a commit subject, or building a review payload. Each such step belongs in a tested script inside the skill folder. `SKILL.md` then says "run the script". `docs/skill-scripts-audit.md` ranks the candidates for every skill. The idea comes from Kent C. Dodds' talk "What I Changed to Beat a Million-Install AI Skill".

A script must earn its place. `evals/` runs the same cases with the old and the new skill, grades the output with scripts, and reports a pass rate for each. Keep a script only if the pass rate rises or stays equal and `SKILL.md` gets shorter. Current results are in `evals/results/`.

### Add a script to a skill

1. Pick a step from `docs/skill-scripts-audit.md`. Prefer a step that a regular expression, a counter, or an exit code can decide.
2. Put the script in `skills/<skill>/scripts/`. Use the Python 3.12 standard library or POSIX sh. Install nothing, and keep it working on Linux and on macOS.
3. Print one finding per line with a location. Exit with 0 when clean, 1 on a finding, and 2 on a usage error. Say in the docstring what the script cannot judge.
4. Put the tests next to it, as `test_<script>.py`, and run them with `python3 -m unittest discover -s skills/<skill>/scripts`.
5. Edit `SKILL.md` to call it as `scripts/<name> <args>` from the skill folder, the way `decision-log` calls `scripts/log.sh`. Move the rules that the script now checks out of the prose, and mark them "(script)".
6. Write 5 to 10 cases in `evals/cases/<skill>.json`, run `python3 evals/run.py run <skill>`, and put the numbers in `evals/results/<skill>.md`. If the pass rate falls, say so and keep the old skill.

### Run the eval

```sh
python3 evals/run.py run unslop             # old (main) against new (working tree), 3 runs per case
python3 evals/run.py report unslop          # the table from the saved runs
python3 -m unittest discover -s evals       # tests for the harness
```

It calls `claude -p` with the fast model from `config/models.env`. The repo's limit is 200 calls in total, and `evals/results/ledger.tsv` counts them. `evals/README.md` explains the case format and why the repo has its own harness.

## Adopt it

1. Copy `instructions/global/AGENTS.md` to `~/AGENTS.md` and
   `instructions/global/CLAUDE.md` to `~/.claude/CLAUDE.md`. Edit the
   model policy to match your plan.
2. Copy `instructions/workspace/AGENTS.md` to `<workspace>/AGENTS.md` and
   `instructions/workspace/CLAUDE.md` to `<workspace>.claude/CLAUDE.md`
3. Symlink the skills you want from `skills/` into `~/.agents/skills/`,
   and symlink `~/.claude/skills` to that directory.
4. Copy `agents/` into `~/.agents/agents/`.
5. Check out your spec repo next to the product repos and name it in
   the workspace `AGENTS.md`.
6. Start a session in the workspace root and run `/way-of-working` on the
   next task.

## License

MIT. See LICENSE. Some skills adapt work by others, listed in THIRD-PARTY-NOTICES.md.
