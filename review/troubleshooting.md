---
description: The messages you might see when opening, reviewing or approving a review, and what to do about each.
---

# Troubleshooting

Find the message you're seeing below. Each one is the exact text Aviator shows, followed by the fix. If your agent doesn't open reviews at all, see [When something doesn't fire](setting-up-your-machine.md#when-something-doesnt-fire).

## Opening a review

### Repository not found

You're signed in to a personal Aviator account, not your company's workspace. Ask an admin to invite you to the workspace, then run `aviator login` again.

## Approving

### Reconnect your GitHub account to approve pull requests.

Aviator approves on GitHub as you, and it can't reach GitHub with your account. Open [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations) and click **Connect with GitHub**.

### There are no pull requests here for you to approve.

You've already approved every pull request in the review, or the ones left are yours, merged or closed.

### #123 is your own pull request.

GitHub doesn't let you approve your own pull request. Add a reviewer instead. See [Sharing a review](reviewing/sharing-a-review.md).

### GitHub didn't approve every pull request

Some approvals went through and some didn't. The message lists each pull request GitHub refused, with GitHub's reason. Fix what it says, then use **Finish review** again. Only the ones left get approved.

### GitHub didn't respond in time. Check the pull request before trying again.

The approval may have gone through. Check the pull request on GitHub before you approve again.

## Commenting on GitHub from Aviator

These come from [comments that sync with GitHub](reviewing/comments-sync-with-github.md).

### Connect your GitHub account to review from Aviator.

Aviator posts comments as you, so it needs your GitHub account. Open [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations) and click **Connect with GitHub**.

### GitHub did not confirm your sign-in. Try again, or reconnect your GitHub account.

Try again. If it keeps happening, reconnect GitHub in [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations).

### You have a pending review on GitHub for this pull request. Submit or discard it there, then comment again.

You started a review on GitHub and haven't submitted it, so GitHub would hold your comment as a draft. Submit or discard that review on the pull request, then comment again in Aviator.

### The pull request has changed since this diff, so the comment could land on the wrong line. Check the line in the updated diff and comment again, or comment on GitHub.

The pull request's base changed while you had the diff open. Reload, find the line in the new diff and comment there.

### GitHub did not confirm this, so it may have gone through. Check the pull request before trying again.

Look at the pull request on GitHub. If your comment is there, it shows up in Aviator after the next sync. If it isn't, post it again.

### This is on GitHub, but Aviator could not save it yet. It appears here after the next sync.

Nothing to do. Your comment is on GitHub and shows up in Aviator shortly.

### GitHub could not be reached. Try again.

Nothing was posted. Try again.

### Syncing reviews and comments is taking longer than usual.

The first copy of the pull request's comments from GitHub is still on its way, often because GitHub is rate-limiting. Wait a few minutes and reload.

## Merging

### Draft pull requests can't be merged. Mark it ready for review on GitHub.

Mark the pull request ready for review on GitHub, then use the merge button on the review again.

## See also

* [Setting up your machine](setting-up-your-machine.md), for the CLI and agent setup
* [Understanding verification results](../verify/how-to-guides/understanding-verification-results.md), for failed Verify results
