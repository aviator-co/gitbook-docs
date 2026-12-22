---
description: Have your coding agent read a review with you, check it against the code, and draft your feedback.
---

# Reviewing with your agent

Your coding agent can read a review the way you do: the intent, criteria, decisions, results, evidence and comments. The `verify-review` skill has it check them against the code and draft feedback for you. It works alongside any code review skill you already use.

### Before you start

* Install the [Aviator CLI](../reference/cli.md) and sign in with `aviator login`.
* Connect your GitHub account in Aviator under **Settings → Personal → Integrations**. Comments on code post to the pull request as you.

### Ask for a review

Ask in plain words, such as "review #123" or "what does Verify say about this PR?". In Claude Code you can also run:

```
/aviator:verify-review
```

Without the Aviator plugin, ask your agent to run `aviator skill verify-review` and follow it. To add the plugin, see [Claude Code](../agents/claude-code.md), [Codex](../agents/codex.md) or [Cursor](../agents/cursor.md).

If the pull request has no review, your agent says so and reviews the code without one.

### Your first review as a reviewer

To have your agent walk you through a review and explain each part as you go, ask it to run:

```
aviator onboard reviewer
```

It picks a pull request waiting on your review, or takes one you name, and reads the review with you: what each part is, how much to trust it, and where your feedback goes. A review you're a reviewer on shows the same command in its side panel until you dismiss it.

### What your agent checks

* **Intent and criteria.** Whether this is the right change, and whether meeting every criterion would achieve the intent.
* **Results.** What each pass rests on. One that cites no evidence was judged from the code alone.
* **Decisions.** Whether settled ones still hold against the code, and which open ones need an answer.
* **Comments.** What's already been raised, so it doesn't repeat a point.

### Where your feedback goes

Your agent shows you every draft and where it will go, and posts only what you approve.

| Feedback on | Where it goes |
| --- | --- |
| The code | A comment on the line, in Aviator and on the GitHub pull request |
| The intent, a criterion, a scenario or a piece of evidence | A thread on that part of the review, in Aviator only |
| A decision | A comment on it, or a reopen if the code contradicts it |
| Something the author needs to settle | A new open decision |

Comments your agent drafts are credited to it in Aviator. On GitHub they appear under your account.

Your agent approves the pull request on GitHub only when you tell it to. It leaves editing criteria, waiving results and starting runs to the author.

{% hint style="info" %}
Comments on the review page don't notify the author. If you aren't approving, use **Finish review**, then **Pass to author**.
{% endhint %}

### Review again

When the author has answered, ask your agent to look again. It reads the new commits and replies, checks each fix in the code, and shows you which threads it would resolve, reply to or reopen.

### See also

* [Reading a review](reading-a-review.md)
* [Commenting, approving and merging](commenting-approving-and-merging.md)
* [Work with decisions](../decisions/working-with-decisions.md)
