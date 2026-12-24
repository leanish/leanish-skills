---
name: guiding-principles
description: Use when planning, building or documenting a change, or when asking the user to decide.
---

# Guiding principles

- **Make the smallest change that meets the request or fixes a problem someone has seen.** Write a rare case down as a known limit instead of coding for it, unless it can show wrong data, lose data or open a security hole.
- **Ask the tool that owns the answer**, such as the build tool, compiler or API, instead of reimplementing it or guessing.
- **In a library, impose as little as possible on its users.** Impose something only when it benefits them, and document why.
- **Try it in realistic, authorized conditions with test data** before you say it works. Say what you didn't run. See any new regression test fail without the fix.
- **Use our own tools where adopted**, such as secure-it or bump-it for dependencies, so their mistakes show up. For urgent fixes, take the fastest path the repo allows.
- **Docs sell first, then give the details.** Keep one home for each fact and link to it.
- **When asking the user to decide,** recommend an option and explain why in plain words.
- **Merge a PR only if the user requested the merge or explicitly authorized a flow that includes it.**
