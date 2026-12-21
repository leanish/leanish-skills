# leanish-skills

Personal agent skills, installable into your coding agents (Claude Code, Codex, …) with the
[`skills`](https://github.com/vercel-labs/skills) CLI.

## Install

Run from the project where you want the skills (add `-g` to install them for your user instead):

```sh
npx skills@latest add leanish/leanish-skills
```

Pick the skills and target agents when prompted. Some skills target a single agent (see below); to
install one skill for one agent:

```sh
npx skills@latest add leanish/leanish-skills --skill four-eyes -a claude-code
npx skills@latest add leanish/leanish-skills --skill frugality -a codex
```

`four-eyes` and `release-flow` use `scrutinize`'s roles, so install it along with either. They also point to each
other: `release-flow` can call Codex through `four-eyes`' wrapper, and `four-eyes` follows `release-flow` for releases
when it's installed. In Claude Code, a `scrutinize` review by Sol goes through the `four-eyes` wrapper.

Each skill is then invoked using your agent's own convention — e.g. `/four-eyes` in Claude
Code, `$frugality` in Codex.

## Layout

Skills live under `skills/<category>/<name>/SKILL.md`. Two categories:

### `wip/` — leanish's own, work-in-progress

Our first-party skills, still being shaped. New leanish skills land here too. They're licensed under
Apache-2.0 ([LICENSE](./LICENSE)); that file is at the repository root, outside each skill's directory.

- [four-eyes](./skills/wip/four-eyes/SKILL.md) — more certainty that the work is right from an
  external agent: Codex ("Chatz", on Sol, Astra or Luna) reviews the plan, the implementation and the final
  state, debating each point until both agents settle, after cheap Haiku sub-agents look first. The user
  can swap who implements and who reviews.
  Claude Code only: it calls Codex through its wrapper, so it needs Node.js and a working Codex CLI.
- [release-flow](./skills/wip/release-flow/SKILL.md) — validate release candidates, finish release
  PRs, publish and repin adopters. Works in both Claude Code and Codex.
- [scrutinize](./skills/wip/scrutinize/SKILL.md) — review a proposal or change against the problem
  it's meant to solve: scope and simplicity, claims, docs and publication, and correctness. Returns
  findings and a verdict; four-eyes and release-flow use its roles and keep their own stages and
  corrections. When changing its prompts, packet, findings rules or assigned models, rerun the
  affected cases in [evals/scrutinize.md](./evals/scrutinize.md).
- [harden-workflows](./skills/wip/harden-workflows/SKILL.md) — audit and harden GitHub Actions
  workflows to reduce what a dependency, plugin or action running in CI can do with the job's
  credentials: permissions per job, persisted checkout credentials, SHA pins, secrets, and publishing
  split from building. Works in both Claude Code and Codex; its scripts need Node.js, `gh`, and the `yaml`
  package for the audit.
- [frugality](./skills/wip/frugality/SKILL.md) — keep execution cost low: batch work, delegate to
  Luna only when that is cheaper overall, and verify with the smallest sufficient checks. Codex
  only: it delegates to Codex sub-agents running Luna.
- [pr-description](./skills/wip/pr-description/SKILL.md) — the layout of a pull request's description (In short,
  Background, Problem, Solution, Tests, Notes for reviewers, Review history), which sections are always needed and
  which only when they help. Works in any agent that supports `SKILL.md` skills.

### `third-party/` — vendored / external (not leanish-authored)

- [grill-me](./skills/third-party/grill-me/SKILL.md) — one-question-at-a-time grilling of a plan.
- [grill-with-docs](./skills/third-party/grill-with-docs/SKILL.md) — grill a plan against repo
  language; capture terminology / ADRs.
- [improve-codebase-architecture](./skills/third-party/improve-codebase-architecture/SKILL.md) —
  find architectural "deepening" opportunities.
- [karpathy-guidelines](./skills/third-party/karpathy-guidelines/SKILL.md) — LLM coding guardrails,
  derived from Andrej Karpathy's observations (MIT).

These are vendored from external repos ([mattpocock/skills](https://github.com/mattpocock/skills) and
[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)), both MIT.
Full attribution, copyright notices, and license text are in
[skills/third-party/NOTICES.md](./skills/third-party/NOTICES.md); see also
[skills/third-party/README.md](./skills/third-party/README.md). Each skill directory is standalone
(its own `SKILL.md`) and can also be installed individually.

## Supply-chain coverage

The gate inventories GitHub Actions referenced by this repository's workflows and the root npm lockfile, which holds
only the scripts' test dependency (`yaml`). There are no Gradle builds, and the gate does not inventory Python
dependencies or packages referenced inside skill content.

## Development

The skills' scripts are tested with `npm ci --ignore-scripts && npm test` (the `test` workflow runs the same on every PR
and push to `main`). `npm test` fails if `yaml` isn't installed instead of skipping the audit's parser tests. The root
`package.json` is for these tests only; installed skills don't use it.
