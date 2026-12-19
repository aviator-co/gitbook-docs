---
description: Set up Aviator Review in Cursor, and add the optional Aviator plugin.
---

# Cursor

## Set up the hooks

Install the Aviator CLI, then run `aviator init`:

```bash
brew trust aviator-co/tap
brew install aviator-co/tap/aviator
aviator init --scope self --agents=cursor
```

Without Homebrew, install it as in [Without Homebrew](../setting-up-your-machine.md#without-homebrew), then run just the `aviator init` line.

`--scope self` covers you in every repo on this machine, in `~/.cursor/hooks.json`. Cursor has no per-user file inside a repo, so `--scope local` skips it. If your team has already committed `.cursor/hooks.json`, skip `init` and run `aviator login`. See [Who the setup covers](../reference/agent-hooks.md#who-the-setup-covers).

Start a new chat so it picks up the hooks.

The three hooks run on Cursor's `sessionStart`, `preToolUse` and `postToolUse` events, and watch Cursor's shell tool and the GitHub MCP server's `create_pull_request`. Cursor also runs Claude Code's hooks. Where Cursor's own Aviator hooks are installed, the Claude Code ones stay quiet inside Cursor, so each reminder arrives once.

Tested on Cursor 3.32 on macOS. Cursor versions without the generic `preToolUse` and `postToolUse` hook events only get the session-start instruction. Cursor on Windows runs hooks through PowerShell, which can't run them yet, so it gets no reminders.

## Add the Aviator plugin (optional)

You don't need the plugin. Without it, the hooks have Cursor run `aviator skill verify-submit` and follow the skill it prints, and Cursor may suggest installing the plugin at the start of a chat. On Windows, where the hooks can't run, install the plugin.

The plugin adds slash commands: `/verify-submit`, `/verify-review`, `/decisions`, `/specbits` and `/verify-evidence`.

To install it, open **Customize**, go to **Plugins**, click **Add**, choose **From GitHub Repository** and enter `https://github.com/aviator-co/agent-plugins`. Then install **aviator**.

If you use Claude Code with the Aviator plugin installed, Cursor already picks up its skills.

## See also

* [Agent hooks](../reference/agent-hooks.md)
* [Setting up your machine](../setting-up-your-machine.md)
