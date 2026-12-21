---
description: Sign up, connect GitHub, set up your coding agent and share your first review. Free.
---

# Your first review

This page walks you from sign-up to a finished review. It takes about 10 minutes. You'll need a repository on GitHub and Claude Code, Codex or Cursor.

{% hint style="info" %}
Start on the web. `aviator init` signs you in to an existing Aviator account, so it doesn't work until you've signed up at [app.aviator.co](https://app.aviator.co).
{% endhint %}

## 1. Sign up

Sign up at [app.aviator.co](https://app.aviator.co). Complete the onboarding steps there or follow the instructions here.

## 2. Connect GitHub

Click **Connect to GitHub** and install the Aviator GitHub App on the repositories you want reviews for. Only a GitHub org owner can install it. If you can't install the app on your organization, use a fine-grained personal access token instead.

<figure><img src="../.gitbook/assets/review-onboarding-connect.png" alt="The Connect your GitHub page, with an Install the GitHub App card marked Recommended and a Connect to GitHub button, and below it a collapsed Use a personal access token option" width="400"><figcaption><p>Install the GitHub App, or use a personal access token.</p></figcaption></figure>

If you aren't an owner, GitHub sends your request to one for approval.

Then pick a repository. Aviator starts scanning it for team rules ([invariants](../verify/concepts/invariants.md)) while you carry on.

<figure><img src="../.gitbook/assets/review-onboarding-pick-repo.png" alt="The Pick a repository to scan page, with a search box and the repositories the GitHub App can access" width="390"><figcaption><p>Pick the repository Aviator scans for invariants</p></figcaption></figure>

## 3. Set up your local tools


### Link your GitHub account

This is separate from the GitHub App you installed in step 2: the app gives Aviator access to the repository, and the link tells Aviator which GitHub user you are. Aviator matches your pull requests based on your GitHub login. Until it's linked, a pull request your agent opens doesn't connect to a review.

If you signed up with GitHub, it's already linked. Otherwise, click **Link GitHub account**, sign in to GitHub and authorize Aviator.


### Run the setup command

Pick Claude Code, Codex or Cursor and copy the command onboarding shows. Run it in your repository. It installs the Aviator CLI with Homebrew and runs `aviator init`, which signs you in and installs the agent hooks. Onboarding marks the step done once you're signed in from your terminal.

For Claude Code the command looks like this:

```bash
brew trust aviator-co/tap && \
  brew install aviator-co/tap/aviator && \
  aviator init --scope local --agents=claude
```

In Codex, also run `/hooks` and trust the Aviator hooks. Codex will not run untrusted hooks and Aviator may not run consistently.

That's all you need. Your agent may suggest installing the Aviator plugin, but it's optional. See [Claude Code](agents/claude-code.md), [Codex](agents/codex.md) or [Cursor](agents/cursor.md) for specific instructions.

Not on Homebrew, or something didn't work? See [Setting up your machine](setting-up-your-machine.md) and [Troubleshooting](troubleshooting.md).

## 4. Open your first review

Go to a branch with work in progress or an open pull request. Restart your agent so it picks up the hooks. Aviator's plugins work better with context, so resume an existing session or start a new change from scratch for the best results. When you're ready to submit a review, just tell your agent to start one:

```
Use the verify-submit skill to submit this branch for review. Show me the intent and acceptance criteria before you submit.
```

Your agent writes the [intent](concepts/intent.md), [acceptance criteria](../verify/how-to-guides/writing-effective-acceptance-criteria.md) and [decisions](decisions/README.md) based on your session history. Fix anything that's off, then tell it to submit. It prints a link like `https://app.aviator.co/r/218`.

For new work you don't need the prompt. The hooks automatically remind your agent. It shows you the intent and criteria before submitting.

## 5. Share it with your reviewer

Open the review. Under **Participants** in the side panel, click **Manage** and add the people who review your pull requests. Or send them the link. The  **Who reviews your PRs?** panel has a button to copy the link. The review's URL works too. 

See [Sharing a review](reviewing/sharing-a-review.md) if they're having trouble reaching the page.

<figure><img src="../.gitbook/assets/review-onboarding-share.png" alt="The review page's side panel: Participants with a Manage button, no reviewers yet, and a Who reviews your PRs? prompt with Invite a teammate and Copy link buttons" width="380"><figcaption><p>Add reviewers with <strong>Manage</strong>, or copy the review's link</p></figcaption></figure>

Your reviewer reads the intent and decisions, comments on anything they want to ask about, and approves from the review page. See [Reading a review](reviewing/reading-a-review.md).

## Next steps

* [Connect a repository](connect-a-repository.md): turn the hooks on for everyone in the repository.
* [Verify](../verify/README.md): check the running change against its acceptance criteria.
* [Decisions](decisions/README.md): what gets recorded and how your reviewer answers it.
