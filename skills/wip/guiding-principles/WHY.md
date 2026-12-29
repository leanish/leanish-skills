# Why these principles

For whoever edits [SKILL.md](SKILL.md). Startup hooks that read only `SKILL.md` leave these notes out of the session context.

| Principle | Why |
| --- | --- |
| Simplest complete solution | Simple code is easier to understand, review and change. A partial patch leaves the bug alive somewhere else. |
| Rare cases as known limits | Each rare case adds code and tests forever. Writing it down keeps it from surprising anyone. |
| Reuse before writing | Reuse avoids duplicating behavior. Each new dependency adds supply chain risk, and using our own tools exposes their bugs. |
| Ask the tool that owns the answer | A copy of its logic goes out of date and fails silently. |
| Overridable library defaults | Defaults make common cases easy. Overrides let users adapt the library to their needs, but each one adds code to maintain, and some would break its safety. |
| Act on review findings backed by a plausible case | A specific case shows what could go wrong or what would cost more to maintain. |
| Realistic conditions | Tests can pass while real use fails. Knowing what wasn't run lets the user judge the risk. |
| READMEs sell first | Readers need to know why the project matters before they look for details. Keeping each fact in one place prevents conflicting copies. |
| Recommend an option | The user decides faster, and can see the reasoning in case it's wrong. |
| Merge only with user authorization | A merge affects others and can be hard to undo. The user can authorize it directly or through a workflow that includes it. |
