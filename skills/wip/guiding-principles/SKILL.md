---
name: guiding-principles
description: Use when planning, building, reviewing or documenting a change, or when asking the user to decide.
---

# Guiding principles

- **Choose the simplest complete solution** to the request or a problem someone has seen. Find everything it must reach first, fix bugs at their cause.
- **Write rare cases down as known limits** instead of coding for them, unless the consequences are too big to ignore, such as wrong data, lost data or a security hole.
- **Reuse before writing:** the codebase, the platform, installed dependencies. No new dependency to save a few lines. Use our own tools where adopted (e.g. secure-it, bump-it), so their mistakes show up.
- **Ask the tool that owns the answer** (build tool, compiler, API). Reimplement its logic only for a compelling reason.
- **Give library users good defaults they can override,** unless that would make the library unsafe or disproportionately complex.
- **Act on a review finding only with a concrete, plausible case** of the harm or cost.
- **Try it in realistic, authorized conditions with test data** before you say it works. Show what you ran and its result, and say what you didn't run.
- **READMEs sell first, then give the details.** Keep each fact in one place and link to it.
- **When asking the user to decide,** recommend an option and say why, as simply as possible, without assuming they know the context.
- **Merge a PR only if the user asked for it** or explicitly authorized a flow that includes it.
