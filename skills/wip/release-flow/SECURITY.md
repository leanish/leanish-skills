# Limits someone could exploit

This applies when a problem in a public repo lets someone do more than their access
allows. Other limits are documented publicly. "What blocks" in [SKILL.md](SKILL.md)
decides as usual whether it blocks; old problems follow these steps too.

- **Keep it out of all public text until adopters can install the fix:** commits, PRs,
  review comments, issues, records, the CHANGELOG, release notes and reports. Don't claim
  there are no limits either. If it's already public, add no detail and do the rest.
- **Tell the user privately,** keep the reviewers' replies in the session, and put the
  details in a draft GitHub security advisory. If you can't create it, the user does.
- **Fix it before the rest of the next release.** Public PRs, tags, prereleases and CI
  would reveal the fix, and the advisory's private fork runs no CI. Before starting, agree
  with the user where the commit and candidate live, how each reviewer sees all of it,
  which checks run instead or wait, and when it goes public. Never skip a check silently.
- **Publish the advisory** once the fixed release is available.

Public repos with releases keep private vulnerability reporting on. A private repo uses
`docs/coverage-gaps.md` as usual; before making it public, check its history and logs for
unfixed problems and settle them with the user.
