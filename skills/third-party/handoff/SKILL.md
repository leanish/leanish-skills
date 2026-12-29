---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarizing the current conversation so a fresh agent can continue the work. Save it in the current working directory as `.session-handoff-<timestamp>.md`, where `<timestamp>` comes from `date +%Y%m%d-%H%M%S` — a fresh file each time. Make the first line an HTML comment `<!-- session: ... -->` containing the env var value from `$CLAUDE_CODE_SESSION_ID`, so the doc traces back to this session's transcript. Report the path you saved it to.

Immediately after the session comment, record when the handoff was written, including the time zone. Tell the next session to verify any branch, working tree, PR, issue, or check status it relies on against the current source before acting.

Before saving, review the entire handoff, including excerpts, commands and URLs. Redact secrets and personal information, including API keys, passwords and tokens. Use placeholders where the next session needs to know what kind of value is required. Keep the session comment for local transcript lookup.

Suggest the skills to be used, if any, by the next session.

Do not duplicate content already captured in other artifacts (PRDs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
