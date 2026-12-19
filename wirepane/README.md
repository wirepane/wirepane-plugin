# Wirepane for Claude Code

Wirepane is an AI design canvas. This plugin connects Claude Code to the Wirepane desktop app, so Claude can design high-fidelity screens, landing pages, dashboards, click-through prototypes and diagrams on your canvas while you watch, then build them in your codebase.

## What you get

**The Wirepane MCP server.** Claude can read your canvas, create artboards, set themes and fonts, write and edit UI with real components, take screenshots and link screens into prototypes.

**Skills.** Run them as slash commands, or just ask: Claude picks the right one from what you say.

| Skill | Use it to |
|---|---|
| `/wirepane:design [brief]` | Design a new screen or set of screens. Inside a project it pulls your brand colors, fonts and real product data from the code first |
| `/wirepane:redesign [screen] [direction]` | Rebuild a screen that already exists in your code, then put redesign options next to it |
| `/wirepane:recreate [URL or image]` | Rebuild a website, screenshot or mockup closely, by measuring it instead of eyeballing it |
| `/wirepane:flow [flow]` | Build several screens and link them into a prototype you can click through in Play mode |
| `/wirepane:diagram [topic]` | Draw an architecture, data-flow or schema diagram of your codebase |
| `/wirepane:review [artboard] [fix]` | Get a design critique: hierarchy, spacing, contrast, copy, missing states. Add `fix` to apply it |
| `/wirepane:theme [target]` | Bring your codebase's design tokens onto the canvas, or a canvas theme into your code |
| `/wirepane:team [what]` | Split a big design across several agents that build in parallel on the same canvas |
| `/wirepane:implement [artboard]` | Build the selected design in your codebase with your own components and tokens |
| `/wirepane:setup` | Diagnose the connection to Wirepane and fix it |

Claude also loads `wirepane:best-practices` on its own whenever it works on the canvas: which component to use instead of a look-alike, how to keep sessions fast, how to check its work, and the canvas's known gaps.

**A designer subagent** (`wirepane:designer`). Canvas work in its own context, so screenshots and markup don't fill your coding conversation. `/wirepane:team` uses it to run several designers at once.

**A setup check.** When a session starts, the plugin checks that the Wirepane app is set up and tells Claude where to send you if it isn't. It adds nothing to the session when everything is fine.

## What it runs and sends

Everything the plugin does, so you know before you install it:

- **MCP server.** Claude Code runs `scripts/wirepane-mcp` (`wirepane-mcp.cmd` on Windows) from this plugin. It only starts the agent command the Wirepane app installed, `~/.wirepane/bin/wirepane mcp` (`%USERPROFILE%\.wirepane\bin\wirepane.cmd` on Windows, or under `WIREPANE_HOME` if you set it). The plugin ships no other code and downloads nothing.
- **Network.** That command talks only to the Wirepane app on your own computer, at `127.0.0.1:39473`. The plugin sends nothing to any other server.
- **Opening the app.** If Wirepane is closed, the first Wirepane tool call opens it. Starting a session or listing tools never does.
- **Setup check.** When a session starts, a hook checks whether that agent command file exists. It runs one POSIX shell script, `hooks/check-setup.sh` (through Git Bash on Windows). The check reads nothing else, writes nothing, and makes no network calls. It prints a short note for Claude only when the command is missing.
- **Skills.** While a Wirepane skill runs, it pre-approves Wirepane's own MCP tools so designing doesn't stop at a prompt for every call. Most skills also pre-approve Read, Glob and Grep to read your project's code, `/wirepane:team` the Agent tool to start designer subagents, and `/wirepane:setup` Bash and PowerShell to run read-only checks: whether the agent command exists, `wirepane status`, and `claude mcp list`. If it finds a duplicate Wirepane server, it tells you how to remove it instead of removing it. No skill changes your permission settings.
- **What Claude sees.** Tool results, such as canvas screenshots, layer trees and your selection, go into your Claude conversation like any other tool output.
- **Consent.** Wirepane refuses a session's tool calls until you click **Connect** in the app, and you can disconnect at any time.

The Wirepane app's own data handling, including syncing designs across your computers, is covered by its [privacy policy](https://wirepane.design/privacy).

## Requirements

- The Wirepane desktop app, from the [latest release](https://github.com/Saif1803/wirepane-releases/releases/latest). Open it once so it can set up its agent command (`~/.wirepane/bin/wirepane`, or `%USERPROFILE%\.wirepane\bin\wirepane.cmd` on Windows).
- Claude Code 2.1.328 or later.

The plugin runs on Windows, macOS and Linux. The Wirepane app is out for Windows now; the macOS and Linux apps are coming, and the plugin will work with them as soon as they're installed, with no update needed.

## Install

```
claude plugin marketplace add wirepane/wirepane-plugin
claude plugin install wirepane@wirepane
```

Or, from app 0.8.0, in Wirepane: **Agent setup** → **Claude Code** → **Install the plugin**.

Restart Claude Code afterwards.

## Connecting

The first time Claude calls a Wirepane tool, Wirepane shows a request card. Click **Connect** and the call goes through. With **Remember for this project** ticked, Wirepane connects this app in this project folder by itself next time. You can disconnect any time from the agent menu in Wirepane.

If Wirepane is closed, the first tool call opens it.

If you added Wirepane to Claude Code earlier from the app (Agent setup → Claude Code), remove that entry once the plugin is installed: click **Remove duplicate** in the same place, or run `claude mcp remove wirepane -s user`. Otherwise every Wirepane tool loads twice. It shows "Added by the Wirepane plugin" when only the plugin is left.

Other ways to connect (a project `.mcp.json` for a team, direct HTTP, Claude Desktop's Chat tab, a development checkout) are in [skills/setup/references/connecting.md](skills/setup/references/connecting.md).

## Tips

- Select layers on the canvas and say "make this denser": Claude reads your selection. Or press **Send to agent** (Ctrl+Enter) and say "work on what I sent".
- For several agents on one design, turn on **Work together** in Wirepane's agent menu (**Multi-agent mode** before app 0.7.0). Each agent then names itself and stays in its own area. From 0.7.0 you can also reserve an artboard for one agent under **Manage**.
- Ask for light and dark: Claude themes both, and you flip between them on the artboard.
- Press **Shift+P** on a linked screen to click through a prototype.

## Troubleshooting

Run `/wirepane:setup`. It checks the app, the bridge and Claude's MCP servers, and explains each error. In short:

- **No Wirepane tools.** Run `/mcp` in Claude Code. If `wirepane` failed, make sure the Wirepane app is installed and has been opened at least once, then reconnect it.
- **"The Wirepane app isn't open."** Open Wirepane, or let the call open it for you, and try again.
- **"hasn't connected you to the Wirepane canvas."** Click **Connect** on the request card in Wirepane.
- **A tool named here is missing.** Your Wirepane app is older than the plugin. Update the app; until then Claude uses the tools it has.
