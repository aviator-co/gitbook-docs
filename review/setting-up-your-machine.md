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

`brew trust` is needed on Homebrew 6 and later. `aviator login` opens your browser and stores the session in your OS keychain. To use an API token instead, see [Authentication](reference/cli.md#authentication).

### Without Homebrew

On macOS or Linux:

```bash
curl -fsSL https://github.com/aviator-co/aviator-cli/releases/latest/download/install.sh | sh
```

On Windows, from any terminal:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/aviator-co/aviator-cli/releases/latest/download/install.ps1 | iex"
```

Both install the latest release into `.local/bin` in your home folder, add that folder to your `PATH`, and check that new terminals, including the ones your agent starts, run it. Then run `aviator login` in a new terminal, since the one you installed from doesn't have the new `PATH` yet. Restart any running agent sessions too, so they pick up the new `PATH`.

You can also install it with a package manager:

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

Or download an archive from the [releases page](https://github.com/aviator-co/aviator-cli/releases/latest) and put `aviator` somewhere on your `PATH`.

### Keeping it up to date

When a new release is out, `aviator` says so after a command and names the command that upgrades it the way you installed it, such as `aviator upgrade` for the install scripts or `brew update && brew upgrade aviator-co/tap/aviator` for Homebrew. The hooks also tell your agent at the start of a session, so it can let you know. Set `AVIATOR_NO_UPDATE_NOTIFIER=1` to turn the notice off.

## 3. Set up your agent

If your team hasn't committed the hooks to the repo yet, set them up for yourself:

* **Claude Code:** `aviator init --scope local` covers just this repo and adds nothing you'd commit. `aviator init --scope self` covers every repo on this machine.
* **Codex and Cursor:** use `aviator init --scope self`. They have no per-user file in the repo, so `--scope local` skips them.

In Codex, also run `/hooks` and trust the Aviator hooks. Nothing fires until you do.

<figure><img src="../.gitbook/assets/verify-codex-hooks-trust.png" alt="The Codex hooks screen warning that 3 hooks need review before they can run, listing PreToolUse, PostToolUse and SessionStart with counts, and offering to press t to trust all"><figcaption><p>Codex lists the three Aviator hooks as needing review until you trust them</p></figcaption></figure>

On Windows, Cursor runs hooks through PowerShell, which the hooks committed to a repo don't support, so Cursor users there need `aviator init --scope self` even when the team has committed them.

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
