# Four Eyes — reference

Details for two cases. `$SCRIPT` is as in [SKILL.md](SKILL.md)'s "Calling Chatz".

## When Sol implements

Give it a self-contained brief:

- verified facts, apart from hypotheses;
- the exact paths it may read and write;
- whether it may use the network;
- no commit or push;
- which checks to run;
- a report of what it changed and tested.

[EXAMPLES.md](EXAMPLES.md) has a full brief, in case B.

## A review that must start fresh

An existing label resumes its thread, so the review needs a new one.

1. Name the label after the task. The check in step 2 doesn't reserve it.
2. Before the first call, `node "$SCRIPT" --show <label>` must answer `no thread for label` (exit 1). Any other answer or error doesn't show that the label is free: pick another name, or `--reset` it if its old thread can go.
3. After the first call, its status line must say `action=start`. If it says `resume`, the review isn't fresh: redo it on a new label.

One exception: a retry after a usage limit also says `resume`, whoever started the thread. That review is fresh only if `createdAt` in `--show <label>` is the time in the name of that call's own first log (`~/.claude/four-eyes/logs/<label>-…`).
