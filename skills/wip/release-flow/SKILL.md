---
name: release-flow
description: >-
  Default rules for releasing a project: reviews, release candidates, what blocks a
  release, the release PR, publishing and repinning adopters. Use when the user asks
  to prepare, review, cut, tag, publish or validate a release or an rc, open or merge
  a release PR, or repin consumers after one.
---

# Release Flow

**Review → release candidate → release PR → publish → adopters.**

The repo's own release docs win over these defaults.

Follow [guiding-principles](../guiding-principles/SKILL.md), and give its text to whoever
plans, implements or reviews, so it guides them too. The exceptions are the checklist
reviewer and the gap-hunter: they look for problems unfiltered, and you judge what they
find. It never removes a review or check required here.

Reviewer roles and their inputs come from [scrutinize](../scrutinize/SKILL.md). Call Codex
as [four-eyes](../four-eyes/SKILL.md) says, if installed. **Sol** is Codex's everyday
model and **Astra** its strongest: check which one answered.

## 1. Review

Make the docs match what changed since the last release. Then review a fixed commit of
main, by full SHA:

1. **Haiku reviews:** scrutinize's claims reviewer, checklist reviewer and gap-hunter, in
   parallel. The claims reviewer also gets the release's issues. If they find a blocker
   under "What blocks", don't go on to step 2: fix it as in step 3, with a Sol thread
   opened for that fix.
2. **A new Sol reviews everything,** in a new thread every time, with scrutinize's packet
   and correctness brief, without being told where to look or what was found before. Once
   it has written its own findings, it settles the Haiku ones.
3. **If it finds blockers, fix them and review the fixes with the same Sol:**
   - Check each one against "What blocks" first: it may be minor.
   - Fix the rest in one PR. Whoever implemented the release fixes them; Sol only reviews.
   - Iterate in the same thread until you both agree.
   - Merge, and **go back to step 1** on the new commit.
4. **With the earlier reviews complete and no blockers left, Astra reviews in that same
   Sol thread,** once CI is green. It challenges Sol's findings and looks for what was
   missed. If Astra or pre-tag CI finds a blocker, go to step 3 in the same Sol thread.
5. **Cut the release candidate after CI passes and all required reviews are complete with
   no blockers left.**

- **Everything** means all changes since the deployed release (`git diff v<deployed>
  <sha>`), or the whole tree on a first release. Each reviewer reports all it finds in one
  pass. On a first release, the checklist marks each case handled or unhandled, and the
  gap-hunter asks "What is broken here, or lets through something it shouldn't?"
- **If Codex wrote the changes,** use Claude in place of Sol throughout this loop, with a
  fresh context for each step 2 pass. Astra starts its own thread with Claude's findings.
  Review Astra's fixes in the Claude thread used for step 2.
- **At the second blocker in the same feature,** don't just fix it again: agree with Sol
  whether to simplify or remove the feature. Ask the user before removing one.
- **Skip Astra only** when the release is all small fixes and changes no feature,
  contract, security boundary or what a check accepts. When in doubt, it's required, and
  it stays open if Astra isn't available. Only the user can waive it or accept another
  model: don't suggest it to save time.

## 2. Release candidate

A candidate already passed its reviews and only has to prove itself in real use.

- Tag the reviewed commit `v<version>-rc.<n>` (lightweight). Tags never move.
- Run it for real, from that tag, on the adopters its changes affect: real tools and
  services, test data, never private data. Check the effects yourself instead of trusting
  a model's report.
- If a real run or CI finds a blocker, go to review step 3, in the thread that step 2 used
  for this commit. The new commit gets a new candidate.

Open the release PR only when the required reviews, the real runs and CI all passed on
that same commit.

## What blocks

A finding blocks only if it's a problem the deployed release doesn't have, or has in a
milder form, and it causes one of these:

- weaker checks, wrong data or aborted runs;
- someone able to do what they shouldn't;
- published text that would lead to a wrong action or a false sense of safety.

On a first release, every problem counts as new.

The implementer judges each finding against this list. The rest doesn't block:

- **Minor findings** go in with the next fixes if there are any, or in the next patch.
- **A missed automatic update** that the tool reports, with no other effect, is a known
  limit.
- **Old problems** are known limits, to fix in the next release.

**If someone could exploit it,** read [SECURITY.md](SECURITY.md) before writing it
anywhere public.

## 3. Release PR

- Open `release/<version>` from the candidate's commit, with only the version (the
  lockfile's too), the CHANGELOG's version and date, and the version in the docs. Until
  then the docs name the latest published version. Feature PRs write under "Unreleased"
  and never change the version.
- Run the full check. CI, and CodeQL if configured, must be green on the PR's last commit.
  Report skipped tests: they prove nothing.
- If CI fails, find out why. Rerun it only for a flake or an environment failure. Fix a
  mistake in the metadata in this PR; anything else is a blocker and goes back to Review.
- Update the branch by merging main; never force-push unless the user asks.
- Right before merging, main must still be at the candidate's commit, and `git diff v<rc>
  HEAD` must show only the above. Anything else goes back to Review.
- Merge only if the user asked for it or authorized this flow.

## 4. Publish

- Squash-merge and verify that the merge commit's tree matches the checked release PR
  head. If it matches, tag the exact merge commit `v<version>` (lightweight, by full SHA).
  Otherwise stop and tell the user.
- Publishing to a registry needs the user's explicit OK, **before** creating the GitHub
  release if that starts it. Wait for the merge commit's checks if the publish needs them.
- Create the GitHub release with the fixes and a link to the CHANGELOG.
- Open a PR that only starts the next development version and a new "Unreleased".

## 5. Adopters

- Pin by full commit SHA, with the version as a comment, and require green checks. A pin
  moves only to a release. After a repository rename, repin reusable workflows with the
  new name.
- Install released tools from the release commit, outside temp directories. Keep the
  user's configs and secrets, and never write credentials anywhere.
- Delete worktrees and branches only once they're verifiably merged.

## Records

Every repo with releases has these two files. Add to them, and create a missing one with
real content, never empty. They're public, without private data, and go in their own PR,
never the release PR:

- **`docs/validation.md`:** per release, its reviews and candidates, what each reviewer
  contributed, rough cost per model, evidence from real runs, and any skipped review with
  its reason.
- **`docs/coverage-gaps.md`:** known limits or, if there are none, what was reviewed.

At the end, tell the user what each model contributed and its rough cost. Run long calls
and CI watchers in the background, and continue when they finish.
