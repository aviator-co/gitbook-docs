---
description: Sign up, connect GitHub, set up your coding agent and share your first review. Free.
---

# Your first review

This page walks you from sign-up to a review your teammate can read. It takes about 10 minutes, and you need a repository on GitHub and one of Claude Code, Codex or Cursor.

{% hint style="info" %}
Start on the web. `aviator init` signs you in to an existing Aviator account, so it doesn't work until you've signed up at [app.aviator.co](https://app.aviator.co).
{% endhint %}

## 1. Sign up

Sign up at [app.aviator.co](https://app.aviator.co). Onboarding opens on **How review works**, a short tour you can click through or **Skip**. It ends on **Connect**, the step where you connect your GitHub.

## 2. Connect GitHub

On **Connect your GitHub**, click **Connect to GitHub** and install the Aviator GitHub App on the repositories you want reviews for. A GitHub org owner installs it. If you can't install the app on your organization, use a fine-grained personal access token instead. Onboarding lists the permissions it needs.

<figure><img src="../.gitbook/assets/review-onboarding-connect.png" alt="The Connect your GitHub page, with an Install the GitHub App card marked Recommended and a Connect to GitHub button, and below it a collapsed Use a personal access token option" width="400"><figcaption><p>Install the GitHub App, or use a personal access token if you can't</p></figcaption></figure>

If you aren't an owner, GitHub sends your request to one, and onboarding waits until they approve it.

Then pick a repository. Aviator starts scanning it for team rules ([invariants](../verify/concepts/invariants.md)) while you carry on.

<figure><img src="../.gitbook/assets/review-onboarding-pick-repo.png" alt="The Pick a repository to scan page, with a search box and the repositories the GitHub App can access" width="390"><figcaption><p>Pick the repository Aviator scans for invariants</p></figcaption></figure>

## 3. Set up your agent

On **Set up your agent**, pick Claude Code, Codex or Cursor and copy the command onboarding shows. Run it in your repository. It installs the Aviator CLI with Homebrew, runs `aviator init` to sign you in and install the agent hooks, and for Claude Code installs the Aviator plugin too.

For Claude Code the command looks like this:

```bash
brew trust aviator-co/tap && \
  brew install aviator-co/tap/aviator && \
  aviator init --scope local --agents=claude && \
  claude plugin marketplace add aviator-co/agent-plugins && \
  claude plugin install aviator@aviator-plugins
```

<figure><img src="../.gitbook/assets/review-onboarding-agent.png" alt="The Set up your agent page: step 1, Link your GitHub account, with a Link GitHub account button; step 2, Set up your agent, with Claude Code selected and its install command above a Copy command button" width="440"><figcaption><p>Link your GitHub account, then copy the command for your agent</p></figcaption></figure>

Codex and Cursor need one more step each, which onboarding lists:

* **Codex:** add the `verify-submit` skill from [aviator-co/agent-plugins](https://github.com/aviator-co/agent-plugins), then run `/hooks` in Codex and trust the Aviator hook.
* **Cursor:** add the `aviator` plugin from the [aviator-co/agent-plugins](https://github.com/aviator-co/agent-plugins) marketplace in Cursor's plugin settings.

If your GitHub account isn't linked to Aviator yet, onboarding asks you to **Link GitHub account** first. Without it, the pull requests you open don't connect to their review, and you can't approve from a review.

Not on Homebrew, or something didn't work? See [Setting up your machine](setting-up-your-machine.md) and [Troubleshooting](troubleshooting.md).

## 4. Open your first review

Go to a branch with work in progress or an open pull request. Restart your agent so it loads the skill. In Claude Code, `claude --continue` or `claude --from-pr <number>` brings back the session. Then paste the prompt onboarding gives you:

```
Use the verify-submit skill to submit this branch for review. Show me the intent and acceptance criteria before you submit.
```

Your agent writes the [intent](concepts/intent.md), the [acceptance criteria](../verify/how-to-guides/writing-effective-acceptance-criteria.md) and the [decisions](decisions/README.md) behind the change, and shows them to you. Fix anything that's off, then let it submit. It prints a link like `https://app.aviator.co/r/218`, and onboarding shows **Your agent has sent a review.** with a link to it.

<figure><img src="../.gitbook/assets/review-onboarding-review-sent.png" alt="The Set up your agent step with Claude Code selected, followed by a check mark and the line Your agent has sent a review. Open r/1" width="440"><figcaption><p>Onboarding links to the review once your agent sends it</p></figcaption></figure>

For new work you don't need the prompt. The hooks remind your agent, and it asks you before it opens the pull request.

## 5. Share it with your reviewer

Open the review. Under **Participants** in the side panel, click **Manage** and add the people who review your pull requests. Or send them the link: the side panel's **Who reviews your PRs?** prompt has **Copy link**, and the review's URL works too. They need to be in your Aviator workspace to open it, and only a workspace admin can invite them. See [Sharing a review](reviewing/sharing-a-review.md).

<figure><img src="../.gitbook/assets/review-onboarding-share.png" alt="The review page's side panel: Participants with a Manage button, no reviewers yet, and a Who reviews your PRs? prompt with Invite a teammate and Copy link buttons" width="380"><figcaption><p>Add reviewers with <strong>Manage</strong>, or copy the review's link</p></figcaption></figure>

Your reviewer reads the intent and decisions, comments on anything they want to ask about, and approves on GitHub from the review page. See [Reading a review](reviewing/reading-a-review.md).

## Next steps

* [Setting up your team](setting-up-your-team.md): turn the hooks on for everyone in the repository.
* [Verify](../verify/README.md): check the running change against its acceptance criteria.
* [Decisions](decisions/README.md): what gets recorded and how your reviewer answers it.
