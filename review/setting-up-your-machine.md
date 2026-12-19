---
description: Install the CLI and set up your agent on your machine, and fix an agent that doesn't open reviews.
---

# Setting up your machine

Use this page when your team already uses Aviator and you're setting up your own machine, when you can't use Homebrew, or when your agent doesn't open reviews. If you're new to Aviator, start with [Your first review](your-first-review.md).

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

`brew trust` is needed on Homebrew 6 and later. `aviator login` opens your browser and stores the session in your OS keychain. To use an API token instead, see [Authentication](reference/cli.md#authentication).

### Without Homebrew

On macOS or Linux:

```bash
curl -fsSL https://github.com/aviator-co/aviator-cli/releases/latest/download/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://github.com/aviator-co/aviator-cli/releases/latest/download/install.ps1 | iex
```

Both install the latest release into `.local/bin` in your home folder, add that folder to your `PATH`, and check that new terminals, including the ones your agent starts, run it. Restart any running agent sessions afterwards so they pick up the new `PATH`. Run `aviator login` once it's installed.

You can also install it with a package manager:

* **winget:** `winget install --id Aviator.AviatorCLI`
* **apt (Debian, Ubuntu):**

  ```bash
  echo "deb [trusted=yes] https://apt.fury.io/aviator/ /" | sudo tee /etc/apt/sources.list.d/fury.list
  sudo apt update && sudo apt install aviator-cli
  ```
* **yum or dnf (Fedora, RHEL):**

  ```bash
  printf '[fury]\nname=Aviator\nbaseurl=https://yum.fury.io/aviator/\nenabled=1\ngpgcheck=0\n' | sudo tee /etc/yum.repos.d/fury.repo
  sudo yum install aviator-cli
  ```
* **Go:** `go install github.com/aviator-co/aviator-cli/cmd/aviator@latest`

### Keeping it up to date

When a new release is out, `aviator` says so after a command and names the command that upgrades it the way you installed it, such as `aviator upgrade` for the install scripts or `brew upgrade aviator-co/tap/aviator` for Homebrew. The hooks also tell your agent at the start of a session, so it can let you know. Set `AVIATOR_NO_UPDATE_NOTIFIER=1` to turn the notice off.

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

## When something doesn't fire

| Symptom | Cause |
| --- | --- |
| `aviator init` can't sign you in | You haven't signed up yet. Sign up at [app.aviator.co](https://app.aviator.co) first. |
| The agent never mentions Aviator | The session predates the hooks, so start a new one. Or the repo has no hooks yet, so set them up for yourself as above. |
| Nothing fires in Codex | The hook isn't trusted yet. Run `/hooks` in Codex. |
| `/verify-submit` isn't a command | The Aviator plugin isn't installed. Ask your agent to submit the branch for review instead, or install the plugin for [Claude Code](agents/claude-code.md), [Codex](agents/codex.md) or [Cursor](agents/cursor.md). |
| The agent says the CLI isn't installed | It isn't on `PATH` here. Install it, step 2 above. If you just installed it, restart the agent session. |
| The agent says no credentials were found | Run `aviator login`. |
| Submitting fails with "Repository not found." | The GitHub App or token can't reach the repository, or you're signed in to the wrong workspace. See [Troubleshooting](troubleshooting.md#repository-not-found). |
| The review exists but the pull request never links to it | Your GitHub account isn't linked. Check Settings → Personal → Integrations. |
| The pull request has no Verify check | The PR body has no link to the review, or the repo isn't connected. See [How a PR gets its review](reference/github-integration.md#how-a-pr-gets-its-review). |

## See also

* [Agent hooks](reference/agent-hooks.md)
* [Aviator CLI](reference/cli.md)
* [Setting up your team](setting-up-your-team.md)
