---
description: Connect a GitHub repository to Aviator, pick its settings and enable the agent hooks.
---

# Connect a repository

This page covers connecting a GitHub repository to Aviator and turning on the agent hooks, so reviews can be opened on it and its pull requests link back to them. If you went through onboarding, your first repository is already connected. Skip to step 3 to turn the hooks on for your team.

### Who does what

| Step | Who |
| --- | --- |
| Install the GitHub App | A GitHub org owner. Anyone else can request it, and the owner approves it on GitHub. |
| Configure the repository | An Aviator admin or maintainer. |
| Set up the coding agents | Anyone who can merge to the repository. |

### 1. Install the GitHub App

A GitHub org owner installs the app. Anyone else can request it, and the owner approves it on GitHub.

If you didn't install the Aviator GitHub App during onboarding, you can do it at [app.aviator.co/github/connect](https://app.aviator.co/github/connect). You can also change which repositories the app can reach after it's installed. On GitHub go to your organization's **Settings → GitHub Apps → Aviator → Configure**.

Pick which repositories the app can access:

* **All repositories:** Aviator can access any repo in your org.
* **Only select repositories:** pick specific repos.

If you can't install the app on your organization, onboarding also takes a fine-grained personal access token with `checks:write` and `contents:read` on the repos you want.

### 2. Configure the repository

Admins and maintainers can configure the Verification settings at [**Settings → Verify**](https://app.aviator.co/verify/settings/verify). If the repository hasn't been through onboarding yet, start it there first to generate starter [invariants](../verify/concepts/invariants.md). The settings below appear once it's done.

| Setting | What it does | Default |
| --- | --- | --- |
| **Auto-create review on PR open** | Opening a PR in this repository creates a review for it. See [How a PR gets its review](reference/github-integration.md#how-a-pr-gets-its-review). Narrow which PRs it applies to with [filters](../verify/reference/configuration-reference.md#per-repo-filters). | Off |
| **Generate invariants from PR comments** | Aviator reads merged PRs' review comments each week and proposes new [invariants](../verify/concepts/invariants.md). | On after onboarding |
| **Config** | The repository's `verify.yaml`, including [preview environments](../verify/concepts/previews.md). | Empty |

#### When verification runs

At the top of the same page, **When verification runs** applies to every repository in the workspace. Only admins can configure this.

| Mode | What happens |
| --- | --- |
| **Automatic** | Each pull request is verified when it's ready for review. |
| **Manual only** | Only runs when someone starts one on a review. |
| **Off** | Nothing is verified. Reviews, comments, decisions and approvals keep working. |

A review that wasn't verified says why on the page, and its `aviator/verify` check reads **Review ready, not verified**. See [When no run starts](reference/github-integration.md#when-no-run-starts).

See [Configuration reference](../verify/reference/configuration-reference.md) for more settings.

### 3. Set up the repository's coding agents

Set up Aviator's hooks in the repo to instruct your agent to use Aviator. The Aviator CLI adds the hooks to each agent's configuration and prints instructions to merge the changes in the repo.

#### Install the CLI

```bash
brew trust aviator-co/tap
brew install aviator-co/tap/aviator
```

`brew trust` is needed on Homebrew 6 and later, which only loads third-party taps you've trusted. Without Homebrew, on Linux or Windows for example, see [Without Homebrew](setting-up-your-machine.md#without-homebrew).

#### Run `aviator init`

`cd` to the repository you're setting up, then:

```bash
aviator init
```

If you aren't signed in yet, it offers to sign you in first, which opens your browser and stores the session in your OS keychain.

<figure><img src="../.gitbook/assets/verify-init-sign-in.png" alt="aviator init in a terminal, explaining that it sets up coding agents to capture intent, and prompting Sign in to Aviator? with Yes selected"><figcaption><p><code>init</code> offers a sign-in when it can't find credentials</p></figcaption></figure>

Then it asks which agents to set up. Select every agent used by your team in this repository, not just the one you use. The configuration is committed, so it applies for everyone.

<figure><img src="../.gitbook/assets/verify-init-agents.png" alt="Terminal output confirming the sign-in and that the session is stored in the system keychain, followed by a Set up which agents? prompt with Claude Code and Codex both checked"><figcaption><p>Select every agent used in the repository</p></figcaption></figure>

#### Commit the hooks

`init` writes `.claude/settings.json` for Claude Code, `.codex/hooks.json` for Codex and `.cursor/hooks.json` for Cursor, then prints the git commands to put them on a branch. Run those and open the PR. Merging it turns the hooks on for everyone.

Support for other agents is coming. If your team uses a different one, email [howto@aviator.co](mailto:howto@aviator.co) and we'll send you the manual setup steps.

The hooks remind every agent to capture intent and acceptance criteria for new reviews. A teammate without an Aviator account or the CLI installed is reminded to complete their setup, but not blocked. Everyone can still create PRs as normal with or without Aviator commands. See [Agent hooks](reference/agent-hooks.md) for the detail.

### 4. Check that it works

1. Make a small change in this repo with your coding agent.
2. Let it open a pull request. The hooks should prompt it to submit the branch for review first. If they don't, ask it to.
3. Open the review link from your agent.
4. Check that the pull request's description links to the review.

If the hook never fires, start a fresh agent session. The instructions are loaded at session start, so an existing session won't know about Aviator. If the pull request doesn't link to its review, see [How a PR gets its review](reference/github-integration.md#how-a-pr-gets-its-review).

### 5. Send your team the setup steps

Everyone working in the repository needs an invite to your company's Aviator workspace, from a workspace admin. Then each engineer connects their GitHub account and sets up the CLI on their machine: [Setting up your machine](setting-up-your-machine.md).

### Add team guidance (optional)

To have agents follow your team's own instructions when they capture intent and acceptance criteria, commit them to `.aviator/verify/verify-submit-guidance.md`. The agent reads this file every time it runs `/verify-submit`. For example:

```markdown
- If the branch name has a Linear issue ID, read the issue and any Slack threads linked from it before writing the intent.
- Show the author where the change departs from the issue and ask whether each difference was intended, since plans often shift in discussion.
- Make sure the acceptance criteria cover every requirement from the issue that still applies.
- Describe user-facing behavior with the names from our product UI, not internal service names.
```

Guidance adds to `/verify-submit` rather than replacing any of it.

### Adding more repositories

Give the GitHub App access to the repository on GitHub (your organization's **Settings → GitHub Apps → Aviator → Configure**), then repeat steps 2 and 3. Step 3 is per repository, since the hook configuration is committed to each one.

### See also

* [Setting up your machine](setting-up-your-machine.md), the setup each engineer does
* [Agent hooks](reference/agent-hooks.md), what each hook does and how to remove them
* [Aviator CLI](reference/cli.md), the full command surface
* [GitHub integration](reference/github-integration.md)
* [Configuring branch protection](../verify/how-to-guides/configuring-branch-protection.md)
* [Setting up org invariants](../verify/setting-up-org-invariants.md), the rules that apply to every change automatically
