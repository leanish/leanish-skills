# leanish-skills

**Teach your coding agent to doubt, review and release like a careful engineer.**

**Why it exists:** to make recurring tasks consistent, without having to instruct your AI agents on the same process twice.

Skills for Claude Code, Codex and other agents. Install them from your project:

```sh
npx skills@latest add leanish/leanish-skills
```

Pick the skills and agents when asked. Add `-g` to install them for your user.

## Which one do you need?

| Your problem | Skill | Works in |
| --- | --- | --- |
| "Is this really right?" A second model reviews the plan, the code and the result | [four-eyes](skills/wip/four-eyes/SKILL.md) | Claude Code, with Node.js and the Codex CLI |
| "Does this solve the problem, or just grow?" | [scrutinize](skills/wip/scrutinize/SKILL.md) | Claude Code, Codex |
| "Can we ship it?" Release candidates, publishing and adopters | [release-flow](skills/wip/release-flow/SKILL.md) | Claude Code, or Codex with Claude Code for the Haiku reviews |
| "What could a bad dependency do in our CI?" | [harden-workflows](skills/wip/harden-workflows/SKILL.md) | Claude Code, Codex |
| "Will reviewers understand this PR?" | [pr-description](skills/wip/pr-description/SKILL.md) | Any agent with `SKILL.md` support |
| "Is this comment worth keeping, or is it a test?" | [code-comments](skills/wip/code-comments/SKILL.md) | Any agent with `SKILL.md` support |
| "What should every session keep in mind?" | [guiding-principles](skills/wip/guiding-principles/SKILL.md) | Any agent with `SKILL.md` support. Automatic loading needs a configured startup hook. |
| "Why is this costing so much?" | [frugality](skills/wip/frugality/SKILL.md) | Codex |

Install `scrutinize` and `guiding-principles` along with `four-eyes` or `release-flow`: both use them. In Claude Code,
`scrutinize` reviews call Codex with `four-eyes`, so install that one too. `harden-workflows` needs Node.js and `gh`, and its
audit needs the `yaml` package.

Then call a skill by name: `/four-eyes` in Claude Code, `$frugality` in Codex. To install only `four-eyes` and the skills it uses:

```sh
npx skills@latest add leanish/leanish-skills --skill four-eyes --skill scrutinize --skill guiding-principles -a claude-code
```

`four-eyes` and `code-comments` also come with a one-paragraph rule for every session
([four-eyes](skills/wip/four-eyes/rule.md), [code-comments](skills/wip/code-comments/rule.md)). Nothing loads it by
itself: use your agent's startup hook.

These eight are ours and still changing, which is why they live in `wip/`.

## Good skills by others

We keep copies of eleven MIT-licensed skills, with [credits, licenses and our changes](skills/third-party/NOTICES.md):

- [grill-me](skills/third-party/grill-me/SKILL.md): questions your plan, one question at a time.
- [grill-with-docs](skills/third-party/grill-with-docs/SKILL.md): does it in your repository's own vocabulary.
- [handoff](skills/third-party/handoff/SKILL.md): summarizes a session so another one can continue it.
- [improve-codebase-architecture](skills/third-party/improve-codebase-architecture/SKILL.md): finds where the design could be
  deeper.
- [karpathy-guidelines](skills/third-party/karpathy-guidelines/SKILL.md): guardrails for code written by an LLM.
- [ponytail](skills/third-party/ponytail/SKILL.md): the smallest change that fully solves the task. With it come
  [ponytail-review](skills/third-party/ponytail-review/SKILL.md) for a change,
  [ponytail-audit](skills/third-party/ponytail-audit/SKILL.md) for a whole repository,
  [ponytail-debt](skills/third-party/ponytail-debt/SKILL.md) for the shortcuts left behind, and
  [ponytail-help](skills/third-party/ponytail-help/SKILL.md).
- [thermo-nuclear-code-quality-review](skills/third-party/thermo-nuclear-code-quality-review/SKILL.md): a very strict
  maintainability review.

`handoff`, `improve-codebase-architecture`, `thermo-nuclear-code-quality-review` and the ponytail skills are meant to run only
when you name them.

## Contributing

Run `npm ci --ignore-scripts && npm test`. If you change `scrutinize`'s prompts, packet, findings rules or models, rerun the
affected cases in [its evals](evals/scrutinize.md).

The supply-chain gate covers this repository's GitHub Actions and npm lockfile. It doesn't cover Python dependencies or
packages mentioned inside skills.

Our skills are [Apache-2.0](LICENSE).
