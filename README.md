# herdr-claude-bg

A [herdr](https://herdr.dev) plugin that shows a Claude Code pane as **working**, not idle,
while it still holds background work: shells, monitors or background agents.

## The problem

herdr marks a Claude pane idle as soon as its turn ends. If Claude started a background
shell or a Monitor, it will wake up and carry on when that finishes. The pane isn't really
idle, but herdr shows it as idle anyway. You switch to it expecting it to be free, and it
isn't.

herdr's detection rules already cover background agents ("Waiting for N background agents
to finish") and MCP tasks. They have no rule for shells or monitors. Related upstream
issues: [#5004](https://github.com/herdrdev/herdr/issues/5004),
[#5007](https://github.com/herdrdev/herdr/issues/5007).

## How it works

While Claude holds background work, it adds a segment like this to its footer:

```
⏵⏵ auto mode on · 2 shells · ↓ to manage
⏵⏵ auto mode on · 1 monitor · 1 shell · ↓ to manage
```

The plugin adds one detection rule that reads that segment as `working`. It sits at priority 965,
above the idle prompt box (950) and below permission dialogs (980), so dialogs still show as
blocked.

herdr has no way to add a single rule. A local override at
`~/.config/herdr/agent-detection/claude.toml` replaces the upstream Claude manifest entirely.
Reporting the state through `pane.report_agent` is ignored for Claude panes (#5007). So the
plugin generates that override instead: herdr's cached upstream manifest
(`~/.local/state/herdr/agent-detection/remote/claude.toml`) plus the extra rule.

- **When it runs:** herdr runs the plugin's build step on install, and it syncs right away. At
  every herdr server startup, `sync.py --watch` syncs again. It then leaves a detached watcher
  that re-syncs through the plugin's `sync` action whenever the upstream manifest changes, so
  upstream rule fixes keep arriving. Going through the action means the watcher always runs the
  installed version, even after a plugin update. The watcher exits when the herdr server stops.
- **What it won't touch:** the generated file starts with a marker line. The plugin never
  overwrites or deletes a `claude.toml` it didn't write.
- **Safety checks:** the merged manifest must parse as TOML before it is written. If upstream
  ever ships a rule with the same id, the plugin passes upstream through unchanged.

## Install

```sh
herdr plugin install trozen/herdr-claude-bg
```

The install's build step turns the rule on straight away, with no herdr restart needed.

If you already have a hand-written `~/.config/herdr/agent-detection/claude.toml`, move it
away first. The plugin won't overwrite a file it didn't generate.

Check it on a pane that is holding background work:

```sh
herdr agent explain <pane>   # rule: background_work_footer_working
```

### From a local checkout

To work on the plugin, link a clone instead. The GitHub install and the linked checkout both
use the plugin id `claude-bg`, so remove one before adding the other.

```sh
git clone https://github.com/trozen/herdr-claude-bg ~/dev/herdr-claude-bg
herdr plugin link ~/dev/herdr-claude-bg
herdr plugin action invoke sync --plugin claude-bg
```

## Update

```sh
herdr plugin update claude-bg
```

The update should rerun the build step and apply a changed rule. If `herdr agent explain`
still shows the old rule, run the sync yourself:

```sh
herdr plugin action invoke sync --plugin claude-bg
```

For a linked checkout, `git pull` and then run the sync.

## Uninstall

```sh
herdr plugin action invoke remove --plugin claude-bg
herdr plugin uninstall claude-bg                     # or: herdr plugin unlink claude-bg
```

## Files

- `herdr-plugin.toml`: the plugin manifest. It defines the startup hook and two actions,
  "sync now" and "remove override".
- `sync.py`: generates the override and runs the watcher. It needs Python 3.11+ for `tomllib`.
- The watcher's log is `claude-bg-watch.log` in the plugin config dir
  (`herdr plugin config-dir claude-bg`).

## Limitations

- The rule depends on Claude's footer text. If a Claude Code release rewords it, the rule
  stops matching and panes go back to herdr's default behaviour. Nothing breaks.
- Only background shells have been checked against live panes. Monitor-only and
  background-agent-only footers are expected to match but haven't been seen yet.
- While the override exists, `herdr server agent-manifests` reports the local file as active.
  That's expected.
