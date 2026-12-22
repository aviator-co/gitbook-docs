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

**Set up your agent** has two steps, or one if your GitHub account is already linked.

### Link your GitHub account

Aviator matches the pull requests you open to you through your GitHub login. Until it's linked, a pull request your agent opens doesn't connect back to its review, and you can't approve from a review.

If you signed up with GitHub, it's already linked and onboarding skips this step. Otherwise, click **Link GitHub account**, sign in to GitHub and authorize Aviator. GitHub sends you back to onboarding, which moves on to the agent setup.

This is separate from the GitHub App you installed in step 2: the app gives Aviator access to the repository, and the link tells Aviator which GitHub user you are. Each teammate links their own account the same way.

### Run the setup command

Pick Claude Code, Codex or Cursor and copy the command onboarding shows. Run it in your repository. It installs the Aviator CLI with Homebrew and runs `aviator init`, which signs you in and installs the agent hooks. Onboarding marks the step done once you're signed in from your terminal.

For Claude Code the command looks like this:

```bash
brew trust aviator-co/tap && \
  brew install aviator-co/tap/aviator && \
  aviator init --scope local --agents=claude
```

In Codex, also run `/hooks` and trust the Aviator hooks. Nothing fires until you do.

That's all you need. Your agent may suggest installing the Aviator plugin, but it's optional. See [Claude Code](agents/claude-code.md), [Codex](agents/codex.md) or [Cursor](agents/cursor.md).

Not on Homebrew, or something didn't work? See [Setting up your machine](setting-up-your-machine.md) and [Troubleshooting](troubleshooting.md).

## 4. Open your first review

Go to a branch with work in progress or an open pull request, in the agent session that built it: the review's intent and decisions come from that conversation. Restart your agent so it picks up the hooks. In Claude Code, `claude --continue` or `claude --from-pr <number>` brings back the session. Then paste the prompt onboarding gives you:

```
Run `aviator onboard author` and walk me through my first Verify review.
```

`aviator onboard author` prints a walkthrough for this session, and your agent takes you through it, explaining each part as it comes up. It writes the [intent](concepts/intent.md), the [acceptance criteria](../verify/how-to-guides/writing-effective-acceptance-criteria.md) and the [decisions](decisions/README.md) behind the change, and shows them to you. Fix anything that's off, then let it submit. It prints a link like `https://app.aviator.co/r/218`, and onboarding shows **Your agent has sent a review.** with a link to it. Without a [preview](../verify/concepts/previews.md), your agent runs the change locally and submits what it did as evidence. It then reads the results with you and helps you add a reviewer.

For new work, start a session in the repository and paste the same prompt. Your agent helps you pick a small change that shows well, ideally one with something on screen. After your first review you don't need the prompt: the hooks remind your agent, and it asks you before it opens the pull request.

## 5. Share it with your reviewer

Open the review. Under **Participants** in the side panel, click **Manage** and add the people who review your pull requests. Or send them the link: the side panel's **Who reviews your PRs?** prompt has **Copy link**, and the review's URL works too. They need to be in your Aviator workspace to open it, and only a workspace admin can invite them. See [Sharing a review](reviewing/sharing-a-review.md).

<figure><img src="../.gitbook/assets/review-onboarding-share.png" alt="The review page's side panel: Participants with a Manage button, no reviewers yet, and a Who reviews your PRs? prompt with Invite a teammate and Copy link buttons" width="380"><figcaption><p>Add reviewers with <strong>Manage</strong>, or copy the review's link</p></figcaption></figure>

Your reviewer reads the intent and decisions, comments on anything they want to ask about, and approves on GitHub from the review page. See [Reading a review](reviewing/reading-a-review.md).

## Next steps

* [Setting up your team](setting-up-your-team.md): turn the hooks on for everyone in the repository.
* [Verify](../verify/README.md): check the running change against its acceptance criteria.
* [Decisions](decisions/README.md): what gets recorded and how your reviewer answers it.
