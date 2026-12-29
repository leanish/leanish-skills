# Third-party notices

The skills in this directory are **vendored from external repositories** — not authored by the
leanish suite. Their original authors and licenses are retained here as the licenses require, and
**each skill directory carries its own `LICENSE`** so the notice travels with the skill when it is
installed individually (the installer copies only the skill directory, not this parent file). Each
skill is used as-is unless a local change is noted below.

## Attribution

| Skill | Source repository | License |
|---|---|---|
| `grill-me` | https://github.com/mattpocock/skills | MIT |
| `grill-with-docs` | https://github.com/mattpocock/skills | MIT |
| `handoff` | https://github.com/mattpocock/skills | MIT |
| `improve-codebase-architecture` | https://github.com/mattpocock/skills | MIT |
| `karpathy-guidelines` | https://github.com/multica-ai/andrej-karpathy-skills | MIT |
| `ponytail`, `ponytail-audit`, `ponytail-debt`, `ponytail-help`, `ponytail-review` | https://github.com/DietrichGebert/ponytail | MIT |
| `thermo-nuclear-code-quality-review` | https://github.com/cursor/plugins (`cursor-team-kit`) | MIT |

`karpathy-guidelines` is itself **derived from Andrej Karpathy's public observations on LLM coding
pitfalls** (credited by the upstream repo); the skill's own `SKILL.md` declares `license: MIT`.

## Sync provenance

Synced from upstream on **2026-05-31 12:06:30 EEST (+0300)**:

- `mattpocock/skills` @ `e3b90b5` — `grill-me`, `grill-with-docs`
- `multica-ai/andrej-karpathy-skills` @ `2c60614` — `karpathy-guidelines`

Based on `mattpocock/skills` @ `f304057` (2026-05-12), with the local changes below:

- `handoff`, `improve-codebase-architecture`

The `agents/openai.yaml` adapter in each of these five skills is a local install artifact, not upstream content.

Synced from upstream on **2026-12-29**:

- `DietrichGebert/ponytail` @ `c018488` — the five `ponytail` skills
- `cursor/plugins` @ `af458a9` — `thermo-nuclear-code-quality-review`

## Local changes

`handoff`, compared with `f304057`:

- It saves the document as `.session-handoff-<timestamp>.md` in the working directory, not in a temporary file, with
  the session's ID in the first line, and reports its path. Git doesn't ignore that file by itself, so don't commit it.
- It records when it was written, and tells the next session to check any state it relies on.
- It tells the agent to redact secrets and personal information before saving.
- `disable-model-invocation: true` is added, so in Claude Code only the user can start it, and a scheduled task can't.

The ideas of dating the document, distrusting old state and redacting come from later upstream versions.

`improve-codebase-architecture`, compared with `f304057`:

- It starts with the area the user named, or with what Git history shows is changing most.
- It presents the candidates in a self-contained HTML report, with before and after diagrams and no external assets.
- It uses the project's own glossary and ADR formats, instead of linking to the ones in `grill-with-docs`.
- Its `description` has the same rule as the skills below: start it only when it's named.

Using Git history, the HTML report and its diagrams come from later upstream versions. We leave out their CDN assets and
template, opening the report automatically, the strength of each recommendation and the top recommendation.

In Codex, the adapters of both turn off implicit invocation.

The descriptions of the five `ponytail` skills and `thermo-nuclear-code-quality-review` instruct the agent to start
them only when the user or an instruction from the user explicitly names the skill, including in a scheduled task.
Compared with upstream:

- **`description`, in all six:** the triggers ("Use for…", "Use on any coding task…") are replaced with that rule.
- **`disable-model-invocation: true`, in `thermo-nuclear-code-quality-review`:** removed, because Claude Code then
  refuses to start the skill from a scheduled task, even one that names it. The rule in the description is an
  instruction, not a block.

Nothing else in those six differs from upstream. `ponytail-help` still describes the whole plugin, including `ponytail-gain`,
`ponytail-task-to-pr`, the band and the default mode, which aren't copied here.

## Copyright notices

All four upstreams are MIT-licensed. Their copyright notices, retained per the MIT terms:

- **Copyright (c) 2026 Matt Pocock** — https://github.com/mattpocock/skills
  (`grill-me`, `grill-with-docs`, `handoff`, `improve-codebase-architecture`)
- **Copyright (c) multica-ai** — https://github.com/multica-ai/andrej-karpathy-skills
  (`karpathy-guidelines`). The upstream repo declares MIT in its README and in the skill's `SKILL.md`
  frontmatter but **ships no standalone `LICENSE` file**, so there is no exact upstream copyright line
  to quote verbatim; "multica-ai" is the repository owner.
- **Copyright (c) 2026 DietrichGebert** — https://github.com/DietrichGebert/ponytail
  (the five `ponytail` skills)
- **Copyright (c) 2026 Cursor** — https://github.com/cursor/plugins
  (`thermo-nuclear-code-quality-review`)

## MIT License

The above copyright holders license their work under the MIT License. Its terms (identical for all):

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

For the authoritative text, see [mattpocock/skills `LICENSE`](https://github.com/mattpocock/skills/blob/main/LICENSE);
the andrej-karpathy-skills repo declares MIT in its README without a separate `LICENSE` file.
