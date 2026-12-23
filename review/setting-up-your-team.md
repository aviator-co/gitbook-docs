---
description: Turn on the agent hooks for everyone working in a repository.
---

# Setting up your team

Getting a team onto Aviator Review has two halves. Someone who can merge to the repository turns on agent hooks for everyone working in a given repository. Then each engineer connects their GitHub account and sets up the CLI on their own machine, which is covered in [Setting up your machine](setting-up-your-machine.md).

This page is the first half.

**Before you start:**

* The repository needs to be connected to Aviator. See [Connect a repository](connect-a-repository.md).
* Everyone who will use it needs an invite to your company's Aviator workspace, from a workspace admin.

## 1. Install the CLI

```bash
brew trust aviator-co/tap
brew install aviator-co/tap/aviator
```

`brew trust` is needed on Homebrew 6 and later, which only loads third-party taps you've trusted. On Linux, install the `.deb` or `.rpm` from the [releases page](https://github.com/aviator-co/aviator-cli/releases).

## 2. Run `aviator init`

`cd` to the repository you're setting up, then:

```bash
aviator init
```

If you aren't signed in yet, it offers to sign you in first, which opens your browser and stores the session in your OS keychain.

<figure><img src="../.gitbook/assets/verify-init-sign-in.png" alt="aviator init in a terminal, explaining that it sets up coding agents to capture intent, and prompting Sign in to Aviator? with Yes selected"><figcaption><p><code>init</code> offers a sign-in when it can't find credentials</p></figcaption></figure>

Then it asks which agents to set up. Select every agent used by your team in this repository, not just the one you use. The configuration is committed, so it covers your whole team.

<figure><img src="../.gitbook/assets/verify-init-agents.png" alt="Terminal output confirming the sign-in and that the session is stored in the system keychain, followed by a Set up which agents? prompt with Claude Code and Codex both checked"><figcaption><p>Select every agent used in the repository</p></figcaption></figure>

## 3. Commit the hooks

`init` writes `.claude/settings.json` for Claude Code, `.codex/hooks.json` for Codex and `.cursor/hooks.json` for Cursor, then prints the git commands to put them on a branch. Run those and open the PR. Merging it turns the hooks on for everyone.

Support for other agents is coming. If your team uses a different one, email [howto@aviator.co](mailto:howto@aviator.co) and we'll send you the manual setup steps.

Every agent session in the repo then carries a standing instruction to capture intent and acceptance criteria before a PR and to read the Verify review when reviewing someone else's, plus reminders at commit and PR time. None of it blocks. A teammate missing the CLI or a sign-in still commits and opens pull requests exactly as before, gets told what's missing at their next session start, and their changes simply don't get a review. See [Agent hooks](reference/agent-hooks.md) for the detail.

## 4. Send your team the setup steps

Everyone working in the repository sets up their own machine: [Setting up your machine](setting-up-your-machine.md).

## Add team guidance (optional)

To have agents follow your team's own instructions when they capture intent and acceptance criteria, commit them to `.aviator/verify/verify-submit-guidance.md`. The agent reads this file every time it runs `/verify-submit`. For example:

```markdown
- If the branch name has a Linear issue ID, read the issue and any Slack threads linked from it before writing the intent.
- Show the author where the change departs from the issue and ask whether each difference was intended, since plans often shift in discussion.
- Make sure the acceptance criteria cover every requirement from the issue that still applies.
- Describe user-facing behavior with the names from our product UI, not internal service names.
```

Guidance adds to `/verify-submit` rather than replacing any of it. Keep the file brief, since it's read on every submission.

## See also

* [Setting up your machine](setting-up-your-machine.md), the half your team does
* [Agent hooks](reference/agent-hooks.md), what each hook does and how to remove them
* [Connect a repository](connect-a-repository.md)
* [Aviator CLI](reference/cli.md), the full command surface
* [Setting up org invariants](../verify/setting-up-org-invariants.md), the rules that apply to every change automatically
