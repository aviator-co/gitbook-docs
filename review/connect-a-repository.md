---
description: Connect a GitHub repository to Aviator and pick its settings.
---

# Connect a repository

This page covers connecting a GitHub repository to Aviator, so reviews can be opened on it and its pull requests link back to them. If you went through onboarding, your first repository is already connected.

### Who does what

| Step | Who |
| --- | --- |
| Install the GitHub App | A GitHub org owner. Anyone else can request it, and the owner approves it on GitHub. |
| Configure the repository | An Aviator admin or maintainer. |
| Set up the coding agents | Anyone who can merge to the repository. |

### 1. Install the GitHub App

A GitHub org owner installs the app. If you aren't one, GitHub sends your request to an owner, and onboarding waits until they approve it.

Onboarding asks you to **Connect to GitHub**, which installs the Aviator GitHub App. To do it later, open [app.aviator.co/github/connect](https://app.aviator.co/github/connect). To change which repositories the app can reach after it's installed, use GitHub: your organization's **Settings → GitHub Apps → Aviator → Configure**.

Pick which repositories the app can access:

* **All repositories:** Aviator can access any repo in your org.
* **Only select repositories:** pick specific repos.

If you can't install the app on your organization, onboarding also takes a fine-grained personal access token with `checks:write` and `contents:read` on the repos you want.

### 2. Configure the repository

An Aviator admin or maintainer opens **Settings → Verify** ([app.aviator.co/verify/settings/verify](https://app.aviator.co/verify/settings/verify)), the page headed **Verification**, and picks the repository. If the repository hasn't been through onboarding yet, start it there first: Aviator scans the repository and suggests starter [invariants](../verify/concepts/invariants.md). The settings below appear once it's done.

| Setting | What it does | Default |
| --- | --- | --- |
| **Auto-create review on PR open** | Opening a PR in this repository creates a review for it. See [How a PR gets its review](reference/github-integration.md#how-a-pr-gets-its-review). Narrow which PRs it applies to with [filters](../verify/reference/configuration-reference.md#per-repo-filters). | Off |
| **Generate invariants from PR comments** | Aviator reads merged PRs' review comments each week and proposes new [invariants](../verify/concepts/invariants.md). | On after onboarding |
| **Config** | The repository's `verify.yaml`, including [preview environments](../verify/concepts/previews.md). | Empty |

#### When verification runs

At the top of the same page, **When verification runs** applies to every repository in the workspace. Only admins can change it.

| Mode | What happens |
| --- | --- |
| **Automatic** | Each pull request is verified when it's ready for review. The default. |
| **Manual only** | Runs only when someone starts one on a review. |
| **Off** | Nothing is verified. Reviews, comments, decisions and approvals keep working. |

A review that wasn't verified says why on the page, and its `aviator/verify` check reads **Review ready, not verified**. See [When no run starts](reference/github-integration.md#when-no-run-starts).

You don't need a preview to get started. See [Configuration reference](../verify/reference/configuration-reference.md) for every setting.

### 3. Set up the repository's coding agents

Connecting the repository is half the setup. The other half is the coding agents that write each review. Someone who can merge to the repository runs this once from a clone of it:

```bash
aviator init --scope team
```

Pick the agents your team uses. It writes the hook configuration into the repository: `.claude/settings.json` for Claude Code, `.codex/hooks.json` for Codex, `.cursor/hooks.json` for Cursor. Commit those files and the setup travels with the repo. See [Setting up your team](setting-up-your-team.md).

### 4. Check that it works

1. Make a small change in this repo with your coding agent.
2. Let it open a pull request. The hooks should prompt it to submit the branch for review first. If they don't, ask it to.
3. Open the review link the CLI prints. You should land on the review for this repo.
4. Check that the pull request's description links to the review.

If the hook never fires, start a fresh agent session. The standing instruction is delivered at session start, so a session already running when you ran `init` won't have it. If the pull request doesn't link to its review, see [How a PR gets its review](reference/github-integration.md#how-a-pr-gets-its-review).

### Adding more repositories

Give the GitHub App access to the repository on GitHub (your organization's **Settings → GitHub Apps → Aviator → Configure**), then repeat steps 2 and 3. Step 3 is per repository, since the hook configuration is committed to each one.

### See also

* [Agent hooks](reference/agent-hooks.md)
* [GitHub integration](reference/github-integration.md)
* [Configuring branch protection](../verify/how-to-guides/configuring-branch-protection.md)
