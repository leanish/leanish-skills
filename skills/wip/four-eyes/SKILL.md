---
name: four-eyes
description: >-
  Gain more certainty that what Claude does is right by having an external
  agent, Codex (the OpenAI CLI, also called Chatz), review the plan, the
  implementation and the final state, settling each point in one persistent
  Codex thread. Sol, Astra and Luna name Codex models; Haiku, Claude's
  cheapest. Trigger when the user wants Codex involved ("have Codex review
  this", "ask Chatz", "check this with Codex", "have Sol/Astra/Luna review
  it", "let Codex implement", /four-eyes).
---

# Four Eyes

Have Codex, an agent outside Claude, check the work, to be more certain that it's right.

**Sol**, **Astra** and **Luna** are Codex (OpenAI) model families. **Chatz** is Codex working as the second agent. **Haiku** is Claude's cheapest model, run as Claude Code sub-agents, so it isn't external. Always use the newest version of each.

[guiding-principles](../guiding-principles/SKILL.md) always applies, whoever plans, implements or reviews. Install it too, and load it unless the session already has it, from a startup hook for example. Put the text in every planning and implementation brief and in scrutinize's packet as review guidance. When reviewing a change to `guiding-principles` itself, apply and pass along the base revision's text if it exists. Treat the proposed text as part of the change under review. Only the checklist reviewer and the gap-hunter keep their exact input: apply the principles yourself when you judge their findings. They never skip a review that this flow requires.

## The loop

1. **Plan.** The planner writes numbered items: claim, reason, worth doing (yes/no). The other side does its own pass, agrees or disagrees with reasons, and adds what's missing. In the same call, it does the scope role of [scrutinize](../scrutinize/SKILL.md), with its packet. Every design or logic change gets this step unless it is an exact fix agreed with the Codex reviewer.
2. **Implement** the agreed items.
3. **Review.** The Haiku reviewers (below) run first. Then whoever didn't implement reviews the diff with scrutinize's packet and correctness brief, or before/after evidence for changes outside Git, and only then, in the same review, settles the Haiku findings. If the diff adds a mechanism, area or requirement the plan didn't have, it repeats the scope role.
4. **Final check.** Before saying it's done, whoever didn't implement checks the end state against the original request: everything asked is done, the relevant checks ran, docs match, open points are listed. It can share a call with step 3 when both look at the same state. Later edits reopen the final check unless Claude verifies that every change since the reviewed state qualifies for an exception under "What skips the review", the relevant checks pass and the final conclusions still hold. Before merging, make sure all non-exempt changes on the current head have a valid review and all blockers are resolved.

**A review or a question with no change** is step 1 alone: both look independently, settle, and tell the user where you agree and where you don't.

Settle each step before the next. Corrections and follow-ups, including later requests from the user, go through the same loop, except those under "What skips the review"; an agreed, concrete correction is its own plan. If you changed something before Codex saw the plan, tell the user.

At the end, tell the user:

- what was done, what was skipped and why, and what is unresolved;
- pre-existing problems a review found outside the change: propose an issue per cause, with its evidence, unless one is already open, and let the user decide whether to open it. Anything exploitable stays out of public issues (see [release-flow's SECURITY.md](../release-flow/SECURITY.md)).

Releases follow [release-flow](../release-flow/SKILL.md) when it's installed (`npx skills@latest add leanish/leanish-skills --skill release-flow -a <agent>`); without it, the repo's own release docs.

## What skips the review

- **Trivial requests** (a quick question, a typo): Claude handles them directly.
- **Mechanical edits that Claude judges free of problems**, after checking the whole diff: they change no behavior or contract (renaming a local variable, for example). They skip Codex and the Haiku reviewers, but not the relevant checks. When in doubt, it isn't mechanical.
- **An exact fix agreed with the Codex reviewer** doesn't need another Codex review. Claude compares the whole diff with what was agreed and runs the relevant checks. Anything the agreement left open, or that the edit adds, goes through the loop. A Haiku reviewer runs again only if the fix reaches something its review didn't cover.

The claims reviewer still follows the rules below for skipped edits. If the user asks Codex to answer a question or review an edit or result, do it. Releases, and any review required separately, keep their own rules.

## Roles

By default the current Claude model plans and implements, and Sol reviews. The user can swap either step: Sol plans, implements (`--write`) or both, and whoever didn't do a step reviews it. Before Sol implements, read [what its brief needs](REFERENCE.md#when-sol-implements). Both implementing, then Claude combining the two, is only on request (see [EXAMPLES.md](EXAMPLES.md)).

These reviewers replace scrutinize's defaults: the three Haiku reviewers, whoever didn't write the plan for scope, and whoever didn't implement for correctness, with no routine Astra pass. Sol reviews in the task's own thread, and Claude with the context it has; the report says the review had that context. This flow's steps and Settling decide corrections and further passes.

## Haiku reviewers

Three read-only Haiku sub-agents review each change that needs review, in parallel, before it's published (for a PR, before opening it): scrutinize's claims reviewer, checklist reviewer and gap-hunter, each with only the input scrutinize names.

- The claims reviewer checks the drafted PR text against the local check output. It runs again when either, or the code behind a claim, changes, or CI disagrees.
- Whoever reviews correctness gets their findings only after writing its own, and confirms, rebuts or re-rates each with evidence. Claude resolves the dismissals that change the verdict and anything material still open, reading the code only where a finding needs it.
- Start each one fresh, never as a fork, so it doesn't see this conversation. Define them with `model: haiku`, `effort: high` and `autoCompactWindow: 100000` in the sub-agent's frontmatter, and keep their reads narrow: above about 100K tokens a prompt costs several times more.
- A Haiku sub-agent may also write mechanical, low-risk edits (docs, comments, a reviewed patch) with tight self-checks; Claude reviews its whole diff as its own.

## Calling Chatz

    SCRIPT="<absolute path to this skill>/scripts/four-eyes.mjs"
    node "$SCRIPT" <label> --prompt-file "<scratch>/msg.md"      # or --message "..."

`<absolute path to this skill>` is the "Base directory for this skill:" shown when it's invoked. `<scratch>` is a directory only this session uses: its scratchpad, or one made once with `mktemp -d`. Write its absolute path out everywhere, inside prompt files too: nothing expands it there.

- **One label per task, reused**: it holds Codex's thread, so send only what's new. Open a second label only for separate work running in parallel, or for a review that must start fresh.
- **A review that must start fresh** (unprimed or independent) needs a label no earlier call used. Before and after its first call, do [these checks](REFERENCE.md#a-review-that-must-start-fresh).
- **Sol** at medium, the default, for everything. **Astra** to break a tie (see Settling), and **Astra** or **Luna** when the user or a skill asks for them: `--model astra|luna` (plus `--effort` if needed) on the same label, for one call. The user can override any model or effort.
- **Every call is read-only unless it passes `--write`**: for implementing, or for builds and tests that write (then tell Codex to change nothing beyond build output). Repeat a call blocked by the sandbox with it.
- **Codex works in the directory you call from.**
- **Run calls as background tasks** of the session (Bash `run_in_background`), not detached with `nohup`. Detach only around a restart, with a watcher. A task belongs to the session that started it; a forked session never stops its parent's tasks.
- When picking pending work back up, check Codex's usage with `--budget` (no model call). `--help` has the other options.

## Independent, private and cheap

- Put the problem, the diff and the criteria in the message, and your own position in a separate file. Ask Codex to write its findings before opening that file.
- What you report (tests pass, a file says X) is a claim; Codex checks the important ones itself.
- **Don't give Codex private data unless the user authorizes it.** Write the limits as an allowlist of paths it may read, and ask it to pass them to any sub-agent. Never name private folders, even to forbid them: that leaks them. Use public sources or clearly labeled synthetic examples, and run sanitized reviews outside private project directories.
- The wrapper doesn't enforce that allowlist. When reads must be confined, make the call where only what Codex may read is reachable.
- Batch findings; no rounds just to say "ok". A narrow, unlikely edge case is fixed only if cheap; otherwise note it and move on. Wrong data shown to users always counts.

## Settling

For each open point, concede or rebut with a reason; reopen a settled point only if something material changes. Applying an exact fix agreed with the Codex reviewer doesn't need another round. Stop when nothing is open or the arguments repeat: up to 5 rounds per debate (10 if still converging). If you don't settle, bring in Astra on the same label (`--model astra`); if that doesn't settle it either, report both positions to the user. Never claim an agreement you didn't reach.

## If a call fails

1. Check the log, if the error names one (`[trace: …]`), and what Codex already changed, so a retry doesn't redo it.
2. Retry once. For a usage limit, a spend cap or missing credits, retry with `--wait` in the background: it retries once Codex is available, resuming the thread if one exists.
3. If it still fails, stop and tell the user the exact error; don't carry on alone.
