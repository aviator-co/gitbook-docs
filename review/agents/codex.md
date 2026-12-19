---
description: Set up Aviator Review in Codex, trust its hooks, and add the optional Aviator plugin.
---

# Codex

## Set up the hooks

Install the Aviator CLI, then run `aviator init`:

```bash
brew trust aviator-co/tap
brew install aviator-co/tap/aviator
aviator init --scope self --agents=codex
```

Without Homebrew, install it as in [Without Homebrew](../setting-up-your-machine.md#without-homebrew), then run just the `aviator init` line.

`--scope self` covers you in every repo on this machine, in `~/.codex/hooks.json`. Codex has no per-user file inside a repo, so `--scope local` skips it. If your team has already committed `.codex/hooks.json`, skip `init` and run `aviator login`. See [Who the setup covers](../reference/agent-hooks.md#who-the-setup-covers).

## Trust the hooks

Codex won't fire a hook it hasn't been told to trust. Run `/hooks` in Codex and trust the Aviator hooks. Until you do, the configuration is in place but nothing fires.

<figure><img src="../../.gitbook/assets/verify-codex-hooks-trust.png" alt="The Codex hooks screen warning that 3 hooks need review before they can run, listing PreToolUse, PostToolUse and SessionStart with counts, and offering to press t to trust all"><figcaption><p>Codex lists the three Aviator hooks as needing review until you trust them</p></figcaption></figure>

Then start a new session so it picks up the hooks.

## Add the Aviator plugin (optional)

You don't need the plugin. Without it, the hooks have Codex run `aviator skill verify-submit` and follow the skill it prints, and Codex may suggest installing the plugin at the start of a session. Codex may ask you to allow network access for that command, as it does for other `aviator` commands.

The plugin adds the Aviator skills to Codex, so they load when you ask for them, and Codex keeps them up to date.

```bash
codex plugin marketplace add aviator-co/agent-plugins
codex plugin add aviator@aviator-plugins
```

## See also

* [Agent hooks](../reference/agent-hooks.md)
* [Setting up your machine](../setting-up-your-machine.md)
