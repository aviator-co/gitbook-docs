---
description: Set up Aviator Review in Claude Code, and add the optional Aviator plugin.
---

# Claude Code

## Set up the hooks

Install the Aviator CLI, then run `aviator init` in your repository:

```bash
brew trust aviator-co/tap
brew install aviator-co/tap/aviator
aviator init --scope local --agents=claude
```

Without Homebrew, install it as in [Without Homebrew](../setting-up-your-machine.md#without-homebrew), then run just the `aviator init` line.

`--scope local` covers you in this repo only, in `.claude/settings.local.json`, which you don't commit. `--scope self` covers you in every repo on this machine. If your team has already committed the hooks, skip `init` and run `aviator login`. See [Who the setup covers](../reference/agent-hooks.md#who-the-setup-covers).

Start a new session, or bring one back with `claude --continue`, so it picks up the hooks.

## Add the Aviator plugin (optional)

You don't need the plugin. Without it, the hooks have Claude run `aviator skill verify-submit` and follow the skill it prints, and Claude may suggest installing the plugin at the start of a session.

The plugin adds:

* Slash commands: `/verify-submit`, `/aviator:verify-review`, `/aviator:decisions`, `/aviator:specbits` and `/aviator:verify-evidence`.
* Skills that load when you ask in plain words, such as "record the decisions on this PR".
* Updates through Claude Code's plugin manager.

In Claude Code:

```
/plugin marketplace add aviator-co/agent-plugins
/plugin install aviator@aviator-plugins
```

Or from your terminal:

```bash
claude plugin marketplace add aviator-co/agent-plugins
claude plugin install aviator@aviator-plugins
```

## See also

* [Agent hooks](../reference/agent-hooks.md)
* [Setting up your machine](../setting-up-your-machine.md)
