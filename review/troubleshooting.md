---
description: What to do when your agent doesn't open reviews, and the messages you might see when opening, reviewing or approving a review.
---

# Troubleshooting

If your agent doesn't open reviews at all, [start here](#when-something-doesnt-fire), which lists symptoms instead of messages. If you are getting error messages from Aviator, search them in the tables below. Common error messages are listed with exact text.

## When something doesn't fire

| Symptom | Cause and fix |
| --- | --- |
| `aviator init` can't sign you in | You haven't signed up yet. Sign up at [app.aviator.co](https://app.aviator.co) first. |
| The agent never mentions Aviator | The session predates the hooks, so start a new one. Or the repo has no hooks yet, so set them up for yourself: step 3 of [Setting up your machine](setting-up-your-machine.md). |
| Nothing fires in Codex | The hook isn't trusted yet. Run `/hooks` in Codex. |
| `/verify-submit` isn't a command | The Aviator plugin isn't installed. Ask your agent to submit the branch for review instead, or install the plugin for [Claude Code](agents/claude-code.md), [Codex](agents/codex.md) or [Cursor](agents/cursor.md). |
| The agent says the CLI isn't installed | It isn't on `PATH` here. Install it: step 2 of [Setting up your machine](setting-up-your-machine.md). If you just installed it, restart the agent session. |
| The agent says no credentials were found | Run `aviator login`. |
| Submitting fails with "Repository not found." | The GitHub App or token can't reach the repository, or you're signed in to the wrong workspace. See "Repository not found." under [Opening a review](#opening-a-review). |
| The review exists but the pull request never links to it | Your GitHub account isn't linked. Check Settings → Personal → Integrations. |
| The pull request has no Verify check | The PR body has no link to the review, or the repo isn't connected. See [How a PR gets its review](reference/github-integration.md#how-a-pr-gets-its-review). |

## Opening a review

| Message | Cause and fix |
| --- | --- |
| Repository not found. | Your Aviator workspace can't see the repository, for one of two reasons. **The GitHub App or token can't reach it.** A GitHub org owner gives the Aviator app access to the repository under the organization's **Settings → GitHub Apps → Aviator → Configure**. If you connected with a personal access token, add the repository to the token. See [Connect a repository](connect-a-repository.md). **You're signed in to the wrong workspace,** such as a personal account instead of your company's. Ask an admin to invite you to the company workspace, then run `aviator login` again. |
| Verification is off for this workspace, so nothing here was verified. | The review works as usual, but no run checks it. An admin picks Automatic or Manual only under [When verification runs](connect-a-repository.md#when-verification-runs), or follows **Turn it on in settings** on the review. |

## Approving

| Message | Cause and fix |
| --- | --- |
| Connect your GitHub account to approve pull requests. | Aviator approves on GitHub as you, and your Aviator user has no GitHub account linked. Open [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations) and click **Connect with GitHub**. |
| Connect your GitHub account to pass the review to the author. | The same fix, for **Pass to author**: link your GitHub account in [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations). |
| Reconnect your GitHub account to approve pull requests. | Your GitHub account is linked, but Aviator can't act on GitHub with it anymore, for example because the authorization expired or was revoked. Open [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations) and click **Connect with GitHub**. |
| There are no pull requests here for you to approve. | You've already approved every pull request in the review, or the ones left are yours, merged or closed. |
| #123 is already merged or closed. | There's nothing left to approve on that pull request. The others in the review can still be approved. |
| #123 is your own pull request. | GitHub doesn't let you approve your own pull request. Add a reviewer instead. See [Sharing a review](reviewing/sharing-a-review.md). |
| GitHub didn't approve every pull request | Some approvals went through and some didn't. The message lists each pull request GitHub refused, with GitHub's reason. Fix what it says, then use **Finish review** again. Only the ones left get approved. |
| GitHub didn't respond in time. Check the pull request before trying again. | The approval may have gone through. Check the pull request on GitHub before you approve again. |

## Commenting on GitHub from Aviator

These come from [comments that sync with GitHub](reviewing/comments-sync-with-github.md).

| Message | Cause and fix |
| --- | --- |
| Connect your GitHub account to review from Aviator. | Aviator posts comments as you, so it needs your GitHub account. Open [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations) and click **Connect with GitHub**. |
| GitHub did not confirm your sign-in. Try again, or reconnect your GitHub account. | Try again. If it keeps happening, reconnect GitHub in [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations). |
| You have a pending review on GitHub for this pull request. Submit or discard it there, then comment again. | You started a review on GitHub and haven't submitted it, so GitHub would hold your comment as a draft. Submit or discard that review on the pull request, then comment again in Aviator. |
| The pull request has changed since this diff, so the comment could land on the wrong line. Check the line in the updated diff and comment again, or comment on GitHub. | The pull request's base changed while you had the diff open. Reload, find the line in the new diff and comment there. |
| GitHub did not confirm this, so it may have gone through. Check the pull request before trying again. | Look at the pull request on GitHub. If your comment is there, it shows up in Aviator after the next sync. If it isn't, post it again. |
| This is on GitHub, but Aviator could not save it yet. It appears here after the next sync. | Nothing to do. Your comment is on GitHub and shows up in Aviator shortly. |
| GitHub could not be reached. Try again. | Nothing was posted. Try again. |
| Syncing reviews and comments is taking longer than usual. | The first copy of the pull request's comments from GitHub is still on its way, often because GitHub is rate-limiting. Wait a few minutes and click **Check again**. |

## Verification

| Message | Cause and fix |
| --- | --- |
| Review ready, not verified | The `aviator/verify` check finished as neutral because no run started on the commit: verification is off or manual for your workspace, or it's out of runs. The review works as usual, and the check doesn't block merging. See [Verification settings](../verify/verification-settings.md). |
| You've used 100% of the included verification runs, so this isn't verified. The review itself works as usual | The workspace has used its verification runs. The rest of the message says how to get more. See [Pricing and limits](../verify/pricing-and-limits.md#getting-more-runs). |
| Verification is turned off for this workspace. The review still works, and an admin can turn verification back on in Verification settings. | An admin set verification to **Off**. Ask one to pick **Automatic** or **Manual only** in [Verification settings](../verify/verification-settings.md). |

## Merging

| Message | Cause and fix |
| --- | --- |
| Draft pull requests can't be merged. Mark it ready for review on GitHub. | Mark the pull request ready for review on GitHub, then use the merge button on the review again. |

## See also

* [Setting up your machine](setting-up-your-machine.md), for the CLI and agent setup
* [Understanding verification results](../verify/how-to-guides/understanding-verification-results.md), for failed Verify results
