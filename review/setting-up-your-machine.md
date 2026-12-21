---
description: Install the CLI and set up your agent on your machine.
---

# Setting up your machine

Use this page when your team already uses Aviator and you're setting up your own machine, or when you can't use Homebrew. If you're new to Aviator, start with [Your first review](your-first-review.md).

If something isn't working, see [When something doesn't fire](troubleshooting.md#when-something-doesnt-fire) in Troubleshooting.

## 1. Sign in and link GitHub

Sign in at [app.aviator.co](https://app.aviator.co). You need an invite to your company's workspace, so ask whoever set up Aviator if you don't have one.

Then open [Settings → Personal → Integrations](https://app.aviator.co/settings/personal/integrations). The GitHub card should read **Connected**. If it reads **Not connected**, click **Connect with GitHub**. Without this, the pull requests you open never link back to their review, and you can't approve from a review.

<figure><img src="../.gitbook/assets/verify-github-integration.png" alt="The GitHub Integration card in Aviator settings, badged Not connected, with a Connect with GitHub button on the right"><figcaption><p>Click <strong>Connect with GitHub</strong> when the card reads <strong>Not connected</strong></p></figcaption></figure>

## 2. Install the Aviator CLI

```bash
brew trust aviator-co/tap
brew install aviator-co/tap/aviator
aviator login
```

`brew trust` is needed on Homebrew 6 and later. On Linux, install the `.deb` or `.rpm` from the [releases page](https://github.com/aviator-co/aviator-cli/releases). `aviator login` opens your browser and stores the session in your OS keychain. To use an API token instead, see [Authentication](reference/cli.md#authentication).

## 3. Set up your agent

If your team hasn't committed the hooks to the repo yet, set them up for yourself:

* **Claude Code:** `aviator init --scope local` covers just this repo and adds nothing you'd commit. `aviator init --scope self` covers every repo on this machine.
* **Codex and Cursor:** use `aviator init --scope self`. They have no per-user file in the repo, so `--scope local` skips them.

In Codex, also run `/hooks` and trust the Aviator hooks. Nothing fires until you do.

<figure><img src="../.gitbook/assets/verify-codex-hooks-trust.png" alt="The Codex hooks screen warning that 3 hooks need review before they can run, listing PreToolUse, PostToolUse and SessionStart with counts, and offering to press t to trust all"><figcaption><p>Codex lists the three Aviator hooks as needing review until you trust them</p></figcaption></figure>

[Claude Code](agents/claude-code.md), [Codex](agents/codex.md) and [Cursor](agents/cursor.md) each have a page with what's different in that agent. Your agent may also suggest installing the Aviator plugin, which is optional.

## Check that it works

Start a **fresh** agent session in the repo, make a small change, and let it open a pull request. The agent should write the intent and acceptance criteria, print a review link, and put that link at the top of the PR body. If your team uses [Verify](../verify/README.md), the `aviator/verify` check then appears on the pull request.

<figure><img src="../.gitbook/assets/verify-check-on-pull-request.png" alt="The aviator/verify check on a pull request, reading Successful in 2m, Verification passed"><figcaption><p>The <code>aviator/verify</code> check on the pull request</p></figcaption></figure>

If the agent doesn't do this, see [When something doesn't fire](troubleshooting.md#when-something-doesnt-fire).

## See also

* [Agent hooks](reference/agent-hooks.md)
* [Aviator CLI](reference/cli.md)
* [Connect a repository](connect-a-repository.md)
* [Troubleshooting](troubleshooting.md)
