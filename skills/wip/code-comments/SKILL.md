---
name: code-comments
description: Use when cleaning up a repository's code comments, or when unsure whether a comment should stay, be shorter, or become a test or a name.
---

# Code comments

**A comment explains why, never what. If it can be tested, it's a test.**

This is about ordinary comments (`//`, `/* */`, `#`). Doc comments (Javadoc, KDoc, JSDoc, docstrings) are out of scope, on private code too: don't delete, shorten or reword them. Update one only when the behavior it describes changes, which a clean-up never does.

A comment can go stale without anyone noticing. A test fails.

Do only what was asked: a question about one comment gets an answer, not a clean-up.

## Decide, in this order

For each comment, split it into claims and stop at the first line that fits each one:

| The claim | What to do |
| --- | --- |
| Is read by a tool, or is a license notice | Leave it |
| Warns whoever edits or calls this code: a lock order, a precondition, a compatibility limit | Keep it here, even if a test checks it |
| Repeats what the code or a name says | Delete it |
| Explains a value or a block that could have a better name | Rename, then delete it. Skip renames that would change a public API or a doc comment |
| Says how the code behaves, and a test already checks that | Delete it. Rename the test if its name doesn't say so |
| Says how the code behaves, and no test checks it | If the task allows a test and the behavior is worth protecting, write the test, then delete the comment. Otherwise, keep the comment |
| Gives a reason the code can't show | Keep it, as short as it can be |

Reasons worth keeping:

- A bug or a limit in something outside the repository, with a link.
- Code that looks wrong, or useless, on purpose.
- Why the obvious alternative wasn't used, or when this code can be removed.

One long comment often mixes several rows: test the behavior, and keep one line of reason. When in doubt, keep the comment.

## Clean up a repository

1. Look at open PRs first, and stay away from the files they change.
2. List the ordinary comments in the requested scope, in code, tests and build files. Skip generated and vendored code.
3. Decide with the table. Before you delete a comment because "a test covers it", read what that test sets up and asserts: its name isn't proof.
4. Write the tests the table asks for. For each, break the code on purpose in a throwaway copy and see that test fail. If it still passes, it proves nothing: fix the test.
5. Change no behavior. If a test shows that the code doesn't do what its comment said, leave both as they are, report it, and go on with the rest: it's a bug, or the comment was wrong.
6. Check that every doc comment is the same as before, then run the repository's full checks.
7. If a PR was asked for, open one per repository. In its description, say what made each deleted comment redundant (a test, a name or the code itself), and list separately the new tests, the renames and what stays.

## When you write new code

Before you write a comment about behavior, see if a test can say it. If you still want the comment, it should start with the reason.

## Don't

- Don't turn a reason into a test just to delete it. A test shows that a limit is 64 bytes under the maximum, not that HotSpot is why.
- Don't test private details that no caller can notice.
- Don't write in a comment who asked for the change, or its history: that's for the commit. Keep past behavior only when it explains a current constraint, or when the code can be removed.
