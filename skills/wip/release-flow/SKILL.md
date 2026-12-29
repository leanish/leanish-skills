---
name: release-flow
description: >-
  Default rules for releasing a project: cutting and validating release
  candidates (rc tags, real runs, reviews), what blocks a release, the release
  PR, tagging and publishing, starting the next development version, and
  repinning adopters. Use when the user asks to prepare, cut, tag, publish or
  validate a release or an rc, open or merge a release PR, or repin consumers
  after one.
---

# Release Flow

Follow repo-specific release docs (for example, `docs/releasing.md`) for that
repo's specifics. Use these defaults otherwise. This flow works in both agents. Its
reviews use the [scrutinize](../scrutinize/SKILL.md) skill's roles, so install that
one too. The four-eyes skill, when it's installed, adds the wrapper that calls Codex
and the sub-agent setup; links to it point to more detail.

[guiding-principles](../guiding-principles/SKILL.md) always applies, at every step:
to what gets fixed and how, what becomes a written limit instead, the records, and
what you ask the user. Install it too, and load it unless the session already has it,
from a startup hook for example. Put the text in every planning and implementation
brief and in scrutinize's packet as review guidance. When reviewing a change to
`guiding-principles` itself, apply and pass along the base revision's text if it
exists. Treat the proposed text as part of the change under review. Only the
checklist reviewer and the gap-hunter keep their exact input: apply the principles
yourself when you judge their findings. They never skip a review or a check that this
flow requires, and "What blocks" decides what can become a written limit instead of a
fix.

Reviewers named below: **Sol** is Codex's everyday model and **Astra** its
strongest; the cheap reviewers are the cheapest model of the agent running the flow.
With four-eyes' wrapper a new label uses Sol, and Astra needs `--model astra` on the
call. Without the wrapper, name the model yourself and check which one answered.

## Release candidates

- Tag the latest reviewed commit on main with a lightweight `v<version>-rc.<n>` tag.
  Candidate and release tags never move. Fixes get new candidates.
- Run the thing for real from a checkout of the candidate. Use real CLIs or
  services with synthetic or test data, never private data. Run on the adopters
  where the release's changes apply. Unit tests with fakes are not enough.
  Verify effects yourself (files, PRs, CI); don't trust a model's report.
- Before tagging the first candidate, compare the docs with what changed since the
  previous release, and fix what no longer matches. Repeat it for what a later
  candidate changes.

Review each candidate in order. Start each step only if the previous step found
no blocker. Every review, in every step, is one exhaustive pass: it goes through
every changed area and reports every finding, of any severity, in one reply,
never stopping at the first blocker. Make all the fixes a candidate gets together
on main through their own PR, then tag a new candidate and start again at step 1.

1. **Cheap reviewers.** Run three read-only reviewers in parallel on
   `git diff v<deployed> v<rc>`. Use `git show v<deployed>:<file>` for comparison.
   They are [scrutinize](../scrutinize/SKILL.md)'s claims reviewer, checklist
   reviewer and gap-hunter, each with only the input scrutinize names. The claims
   reviewer's packet takes the candidate's issues or milestone, quoted, as its
   problem. In Claude Code they are Haiku sub-agents; in Codex, the cheapest model as
   three sub-agents, or three passes of your own in fresh contexts.
2. **Unprimed review.** Whoever didn't implement the last iteration reviews the
   whole state, in a fresh context (a new thread, label or sub-agent) that keeps
   it independent. An iteration is one round of implementation: what went into
   this candidate since the previous one or, on a first candidate, the last round
   of work before it. The reviewer is picked per iteration, not per PR or release:
   if Claude implemented it, Sol reviews (through four-eyes' wrapper, or Codex run
   directly); if Codex did, Claude reviews; if both did, both review the whole
   state. Give scrutinize's packet and correctness brief and only what to
   review, not where to look or what step 1 found.
3. **Last review, by Astra.** Required, unless the whole release is small fixes and
   none of them adds a feature or changes a contract, a security boundary or what a
   gate or check accepts. When in doubt, it's required. Only the user can waive a
   required one, for its cost for example: never suggest it to save time. If it's
   required and Astra isn't available, this review stays open, and a weaker model takes its place only
   with the user's OK. When it's skipped, `docs/validation.md` says so and why. It
   costs much more than Sol, so it runs
   only once every check on the candidate passed (real runs, CI, steps 1 and 2 found
   no blocker). It reads step 2's reviews, challenges those findings, looks for what
   was missed, and checks each finding against the deployed release. Continuing
   Sol's thread from step 2 (`--model astra`) saves cost when Sol reviewed, but isn't
   required; on a new label, the message carries the candidate and deployed tags, the
   packet, the scope and the access limits. Either way, give it any step 2 review its thread
   hasn't seen.

Before opening the release PR, creating the release tag, publishing the release, or
repinning adopters, verify that the final candidate passed its required real runs and
CI checks, that steps 1 and 2 are complete, and that no blocker remains. If step 3 is
required, verify that it was completed on that same candidate or explicitly waived by
the user. Skipping Astra leaves all other release checks in force.

On a project's first release there is no `v<deployed>`: wherever these steps compare
with it, review the whole tree at the candidate instead (`git ls-tree -r --name-only
v<rc>` to list it, `git show v<rc>:<file>` to read a file), and treat every finding
as new for "What blocks". The cheap reviewers take that tree in place of the diff:
the checklist reviewer marks each case as handled or not, and the gap-hunter's
question is "What is broken here, or lets through something it shouldn't?" A later
release's first candidate still compares with that release's predecessor.

## What blocks

- Block only on findings new or worse than the deployed release: weakened
  verification or gates, wrong data, aborted runs, a new security exposure (an
  actor can do something they aren't meant to be able to do), or a published
  statement that is materially false (docs, CHANGELOG or help that would lead
  someone to a wrong action or a false sense of safety). The implementer judges
  each finding against this rule; don't treat every finding as required work. An
  exploitable finding blocks like any other; "Exploitable limitations" below only
  says where it's written.
- Minor findings don't block: a nit, or a small inaccuracy in docs or text that
  leads no one to a wrong action and weakens nothing. When a new candidate is cut
  for another reason, fix all of them in it; otherwise they go to the next patch.
- A finding whose only effect is that a tool doesn't update something
  automatically (it skips it with a visible note, or the attempt fails visibly)
  doesn't block: document it as a known limitation and fix it later.
- Document pre-existing problems as known limitations in `docs/coverage-gaps.md`
  and fix them in the next release. Holding every release for old problems keeps
  the deployed release, which has them all, running longer.

## Release records

Every repo with releases keeps these two files. Create a missing one with the
repo's next release and real content, never empty; an existing one keeps its
history and uses this format for new releases. They land through their own PRs,
never in the release PR. Anyone may read them: no credentials or private data.

- `docs/validation.md`: one short section per release, with its candidates, what
  each reviewer added per candidate (a finding others missed, one rightly
  overturned, or only time and tokens spent), the rough cost per model, and the
  evidence of the real runs.
- `docs/coverage-gaps.md`: the known limitations. When a release found none, say
  what was reviewed to reach that, never a bare "none".

After the release, report what each model contributed and its rough cost.

## Exploitable limitations

While a repo is public, a limitation someone could use against an adopter before
it's fixed stays out of all public text: records, commits, PRs, review comments,
issues, the CHANGELOG, release notes and the model report. Public records leave it
out without claiming there is none. Staying private doesn't change whether it blocks.

It counts only when it lets someone do more than their access already allows;
other limits are documented publicly. If one that counts is already public, add
no detail and follow the steps below.

- Keep reviewers' replies in the session and tell the user privately. Put the
  details in a draft GitHub security advisory; if the agent can't create one, the
  user does.
- Fix it ahead of the rest of the next release. The usual flow would expose the fix
  early through public PRs, tags, prereleases and CI, including a repo's own public
  steps, and the advisory's private fork runs no CI. So before starting, agree with
  the user where the candidate lives, how every review step it needs sees it whole, which
  checks run instead and which wait, and when the patch goes public. Never waive a
  check silently.
- Publish the advisory once the fixed release is available to adopters.
- Public repos with releases keep private vulnerability reporting on.
- A private repo records it in `docs/coverage-gaps.md` as usual. Before making the
  repo public, check what its history and logs say about any unfixed one, and
  settle that with the user.

## Release PR

- Open `release/<version>` from the reviewed candidate's commit.
- Keep the release PR to release metadata: the version change (drop `-SNAPSHOT`,
  or set the released version in `package.json` and its matching
  `package-lock.json` fields; the repo's release doc says which ones), the
  CHANGELOG's "Unreleased" heading turned into the version and release date,
  and the version in the docs. Docs name the latest published version, and only where
  a reader copies it or needs it. It stays there while candidates are tested, and the
  release PR moves it, together with the CHANGELOG, to the version about to be
  published. Feature PRs document the upcoming version
  under "Unreleased"; they never change the version itself.
- Right before merging, verify main is still at the candidate's commit. On the
  release PR branch, verify `git diff v<rc> HEAD` shows only release metadata.
  Anything else needs a new candidate and the full review sequence.
- Run the project's full check (`npm run check`, `./gradlew check`), and require
  green CI, and CodeQL when configured, on the release PR's head. Report integration
  tests that skipped: a skip isn't passing evidence.
- Watch CI yourself in the background and continue on green; don't wait for the
  user or rely on auto-fix bots. Diagnose failures first: rerun failed jobs for
  environment failures or flakes; fix real bugs through the normal loop and make a
  new candidate.
- Update PR branches by merging main, not rebasing. Never force-push without the
  user's explicit ask. Merge only when the user asked for it or explicitly
  authorized the current flow.

## Tag and publish

- Squash-merge, then put a lightweight `v<version>` tag at the exact merge commit,
  using the full merge SHA, not a branch tip. Create the GitHub release with the
  fixes and a link to the CHANGELOG. If a publish workflow runs from that release and
  requires the merge commit's checks, wait until they are green first. Publish
  packages to external registries only with the user's explicit OK; when creating
  the release starts that publish, get the OK before creating the release.
- Right after publishing, open a PR that only starts the next development
  version (for example, `X.Y.(Z+1)-SNAPSHOT`) and adds a new "Unreleased" heading to
  the CHANGELOG. The docs keep naming the published version. Keep main carrying the next development version;
  no other PR changes it.

## Adopters and deployment

- Pin consumers by full commit SHA with the version as a comment:
  `uses: owner/repo/.github/workflows/x.yml@<full-sha> # v<version>`.
  Require green checks on the repin PRs. A repository rename's redirect does not
  cover reusable-workflow `uses:`; repin with the new name. Later development
  never moves an adopter's pin.
- Install released tools from the release commit in a stable checkout outside
  temp directories. Keep the user's configs and secret services. Never put
  credentials in Git, release notes, scheduling files or agent input.
- Delete worktrees and branches only once verifiably merged.

## Tool hints

- **CLI:** watch CI with `gh pr checks <n> --watch --interval 60` as a background
  task. With `gh release create`, pass the full merge SHA as `--target`.
- **Claude Code:** use Bash `run_in_background` for long calls and CI watchers.
- **Codex:** use an attached background task that reports completion to the
  session. Keep the task visible to the user.
