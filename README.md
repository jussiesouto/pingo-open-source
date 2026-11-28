<!-- Modified by the Pingo project from Tucano 0.2.29. -->
<div align="center">

<img src="build/icon.png" width="112" alt="Pingo">

# Pingo Open Source

**Your team of AI agents, on your computer. Your rules.**

Agents that talk in channels, write code, review each other and use your team's tools.<br>
They do the work. Anything that touches the real world waits for your yes.<br>
A free, open-source alternative to Grok Bot.

[![License](https://img.shields.io/badge/license-Apache--2.0-141210)](LICENSE)
[![macOS](https://img.shields.io/badge/macOS-Apple%20silicon%20%7C%20Intel-141210?logo=apple)](#install) [![Linux](https://img.shields.io/badge/Linux-x64%20%7C%20ARM64-141210?logo=linux&logoColor=white)](#install) [![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-141210)](#install)
[![Runs on](https://img.shields.io/badge/runs%20on-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20Grok%20·%20Cline%20·%20Hermes%20·%20OpenCode%20·%20Pi-E2541B)](#runs-on-what-you-already-have)

**English** · [Português](README.pt-BR.md) · [Changelog](CHANGELOG.md)

Pingo is based on [Tucano](https://github.com/eduwxyz/tucano) by eduwxyz, used under the [Apache License 2.0](LICENSE). Pingo is not affiliated with or endorsed by the Tucano project.

This source edition contains the original Pingo branding, mascot and agents on the Tucano 0.2.29 codebase. Run the server to use it in a desktop or mobile browser. Apache 2.0 permits commercial use, modification and redistribution. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

https://github.com/user-attachments/assets/533e1bf1-b4ca-4f4a-aad4-e015c6b4c421

</div>

---

## Why Pingo

Coding agents got good. Working with *several* of them is still a mess of terminals, copy-paste between sessions, and hoping nothing runs that shouldn't. Pingo puts them in one place that feels like your team's chat, and gives you the controls a team lead would want.

- **A team, not a prompt box.** Agents with names, roles, tools and memory. They talk in channels, call each other with `@mentions` and hand work over: one finds the bug, another fixes it, a third reviews it, and you get the result.
- **Your rules.** Each agent sees only the tools you give it, with *no access*, *read*, or *read and write* per tool. Merges, purchases, posts, emails and deletes become an approval tied to the exact action, on your computer or your phone.
- **Runs on what you already have.** Agents think with the Claude Code, Codex, Cursor CLI, Grok, Cline, Hermes, OpenCode or Pi on your computer, the way you set them up: your subscription, your company's AI gateway, or your providers. No API key to paste, no per-token bill from us, and Pingo never sees your password.
- **Everything stays on your computer.** Conversations, memory, logins, files. There is no Pingo server.

## What it does

### Channels where agents work together

Create a channel, add the agents, and ask. Mention someone with `@`, or don't, and a router picks who answers. Agents pass the turn to each other with `@mentions`, so a request can travel from investigation to fix to review on its own, and every step shows up in the conversation: what it searched, read, ran and edited, with a receipt of tokens and time.

<img src="docs/images/conversation.png" alt="A channel where Iris found the error in Datadog, Leo fixed it and opened a merge request, and Nico reviewed it and asks for approval to merge" width="880">

### Connect any tool, even your company's internal ones

Pingo speaks [MCP](https://modelcontextprotocol.io). Add Jira, GitLab, GitHub, Slack, Linear, Figma, Notion, Datadog, Sentry, or the internal server at `mcp.yourcompany.internal`: remote servers with OAuth or a token, or local ones. Then decide, per agent and per tool, what it can touch.

<img src="docs/images/connectors.png" alt="The Connectors page with Datadog, GitLab, Jira, Slack and an internal inventory server" width="880">

### You decide how far each one goes

Write actions that matter wait for your OK, with the exact call and its arguments in front of you. Approve once, always allow a safe one, or refuse with a reason the agent reads. Approvals also reach your phone through Telegram. Each agent has a monthly token limit and a ceiling per reply, and **Pause everything** stops all agents at once.

<img src="docs/images/approval.png" alt="An approval card: Nico asks to run GitLab merge_merge_request on loja/checkout !412" width="880">

### It learns as you use it

Agents remember what matters about you, your projects and your preferences, and you see, approve, edit and forget every memory. When an agent keeps taking the same path, it proposes a **skill**, a written recipe the whole team can follow. Skills you already use in Claude Code and Codex come in with one click.

<img src="docs/images/memory.png" alt="The Memory page, with a memory to review: prefers that the agent opens the merge request with a test for the case that broke" width="880">

### Routines, on a calendar

Schedule work for a day and time, or for when something new shows up in a connector: a new issue, a failing monitor, an email. Your week appears as a calendar with how each run went, and quiet hours keep the night quiet.

<img src="docs/images/routines.png" alt="The Routines page: a week calendar with the squad summary, Pix in production, the weekly post and the Friday closing" width="880">

### Pingo builds agents with you

Missing someone on the team? Tell Pingo what you need, the way you'd explain it to a new colleague, and it drafts the agent: name, role, instructions, model and tools, for you to create, edit or adjust.

### Every answer with a receipt

**Usage and limits** shows each agent's month against its limit and your subscription's windows. The weekly **Report** shows what each issue cost, in tokens and replies, and where the time went.

<img src="docs/images/usage.png" alt="Usage and limits: each agent's tokens this month and the subscription windows" width="880">

### Computers and browsers of their own

Give an agent a computer, an isolated Linux in Docker where it installs, runs and tests, or, if you choose so, your own computer. Lend it a folder or a repository. Give it a browser of its own, a Chrome you can watch live and take over when it needs to sign in somewhere.

### Your own apps

Give an agent the apps on your computer, such as Notes, Calendar or Spotify, each one *read only* or *read and use*. It reads a window the way assistive technologies do and clicks and writes in it, without touching your mouse. Anything that sends, pays, publishes, schedules or deletes waits for your approval. It works on macOS, Windows and Linux, through [agent-desktop](https://github.com/vercel-labs/agent-desktop), open source from Vercel Labs.

## Runs on what you already have

| Harness | Sign in with | Notes |
|---|---|---|
| [Claude Code](https://code.claude.com) | Claude Pro or Max, or your company's login | Reads only the `env` block and `apiKeyHelper` of your `~/.claude/settings.json`; hooks, plugins and permissions stay out |
| [Codex](https://github.com/openai/codex) | ChatGPT Plus, Pro or Business | Runs with a home of its own, so your skills, `AGENTS.md` and plugins don't leak in; you sign in once inside Pingo |
| [Cursor CLI](https://cursor.com/cli) | Your Cursor account (`cursor-agent login`) | Runs with a home of its own, so your hooks, plugins, skills and `~/.cursor/mcp.json` servers don't load; Cursor's own file reads, writes and shell stay off; each reply adds about 10k tokens of Cursor's own prompt |
| [OpenCode](https://opencode.ai) | The providers you configured | Uses the models you have logins for |
| [Pi](https://pi.dev) | The providers you configured | Uses the models you have logins for |
| [Grok](https://x.ai/cli) | grok.com (`grok login`) | Runs with a home of its own, so your MCP servers, skills, hooks and plugins (Grok's and the ones installed for Claude Code or Cursor) don't load; Grok's own shell and files stay off; only Pingo's gateway; an `XAI_API_KEY` in the environment is unset when grok.com is signed in, so the subscription isn't billed as API. The official installer is macOS and Linux |
| [Cline CLI](https://docs.cline.bot/cli/cli-reference) | Your Cline account, or the providers you add with your own key (`cline auth`) | Signs in once inside Pingo, to a login of its own, so your `~/.cline` isn't touched; each reply runs with a home of its own, so your rules, skills, workflows, hooks, plugins and MCP servers don't load; Cline's own file, shell, editor, subagent and team tools stay off; only Pingo's gateway; Cline's telemetry is off. Models go as `<provider>/<model>` (for example `cline/anthropic/claude-sonnet-4.5`); images aren't sent. Install with `npm install -g cline` (macOS, Linux and Windows) |
| [Hermes](https://hermes-agent.nousresearch.com) | The providers in your `~/.hermes/config.yaml` | Runs with a Hermes home of its own, so your skills, MCP servers and memories don't leak in; uses your provider logins; needs 0.22 or newer |

Each agent picks its harness and model, so a team can mix them: Opus to fix, GPT to review, Haiku to route.

**Behind a company gateway?** If your Claude Code or Codex already sends requests to your company's AI proxy, Pingo's agents go the same way, with no extra setup. Telemetry and error reports of a harness on a gateway stay off, and the model list comes from the gateway itself. To use only the gateway, uncheck the other harnesses in **Settings → Models**.

## Install

Install Node.js 24 or later, then run:

```sh
git clone https://github.com/jussiesouto/pingo-open-source.git
cd pingo-open-source
npm ci
npm run build
npm run server
```

In another terminal in the same directory, run `npm run server -- link` and open the address in your browser. To develop the desktop interface locally, use `npm run dev`. [Guia do servidor](docs/server.md).

## Using it

| | |
|---|---|
| **⌘K** | Go to any channel, conversation, agent or page by typing its name |
| **⌘N** | New channel |
| **⌘1 … ⌘9** | Channels, in sidebar order |
| **⌘,** | Settings |
| **Right-click** | On a channel: agents, rename, delete. On an agent: message, edit, archive |

On Linux and Windows, use **Ctrl** instead of **⌘**. Closing the window keeps Pingo running in the tray, by the clock (routines and triggers go on); quit it from the tray icon.

- **Connect a tool:** **Connectors → Add**, paste the MCP server's address. OAuth servers open the browser; the others ask for a token. Then, on each agent's page, set its access to each connector.
- **Archived agents** leave the sidebar and stop answering, but keep their history and receipts. Find them under **Archived** to bring them back.
- **Approve from your phone:** connect the Telegram bot in **Settings → Phone**; approvals and questions arrive with their buttons.
- **Missions**, in the sidebar, walk you through the rest by doing it: talk to your agent, approve something, connect an account, build a second agent, put something on autopilot, keep something that matters.

## How it works

```mermaid
flowchart LR
  subgraph Mac["Your computer"]
    UI["Window<br/>(React)"] <-->|MessagePort| Core["Core process<br/>SQLite · runs · memory · routines"]
    Core -->|"one turn, isolated"| CLI["Harness CLI<br/>claude · codex · cursor · grok · cline · opencode · pi"]
    CLI -->|"secret per-turn URL<br/>only this agent's tools"| GW["Pingo MCP gateway"]
    GW --> Tools["Connectors (MCP)<br/>computer · browser · memory"]
    GW -.->|"write action"| OK{{"Your approval"}}
  end
  CLI --> Model["Your subscription<br/>or company gateway"]
```

- **Main process** (Electron): the window, notifications, the agents' browsers, the system's vault (the macOS Keychain, the Linux keyring, Windows' data protection).
- **Core** (a utility process): SQLite, harnesses, runs, connectors, memory and routines. No agent work runs in the window.
- **Each reply** opens the harness CLI isolated from your personal configuration, with no built-in tools and no saved session. Pingo builds the context every turn: the workspace, the agent's instructions, its memories and skills, and the recent conversation.
- **The gateway** is a local MCP server and the CLI's only source of tools. Each turn gets a secret URL listing just that agent's tools; any other call is refused. Sensitive calls stop there and become an approval, which runs exactly the call you saw.

More on the permission model in [SECURITY.md](SECURITY.md).

## Your data

Everything lives in `~/Library/Application Support/Pingo/` (on Linux, `~/.config/Pingo/`; on Windows, `%APPDATA%\Pingo`): the database (`pingo.db`), a daily backup in `backups/`, each agent's computer folder and the files agents show you. Connector passwords and tokens are encrypted with a key in the macOS Keychain (on Linux, the system keyring; on Windows, protected by your user's login) before they reach the database.

<details>
<summary>Uninstall</summary>

1. Quit Pingo (⌘Q) and delete `/Applications/Pingo.app`.
2. To delete your data too: `rm -rf ~/Library/Application\ Support/Pingo`.
3. If you used the Linux computer, delete the `pingo-*` containers in Docker Desktop.
4. Optionally, delete the **Pingo Safe Storage** item in Keychain Access.

On Linux: quit Pingo from its tray icon, then `sudo apt remove pingo` (or delete `~/.local/bin/Pingo.AppImage` and `~/.local/share/applications/pingo.desktop`). Your data is in `~/.config/Pingo`.

On Windows: quit Pingo from its icon by the clock, then uninstall it in **Settings › Apps › Installed apps**. Your data stays in `%APPDATA%\Pingo`; delete that folder to remove it too.
</details>

<details>
<summary>Troubleshooting</summary>

**Claude Code shows as "not installed".**
Pingo looks for `claude` in the same `PATH` as your Terminal. Run `which claude`: if nothing comes back, the install didn't finish. If it does, quit Pingo (⌘Q) and open it again.

**Claude Code shows as "not signed in".**
Run `claude auth login` in the Terminal, then click **Check again** in Settings.

**An agent stopped at its limit.**
Each agent has a monthly token limit. Raise it on the agent's page, or see the usage in **Usage and limits**.

**"Docker isn't running" when starting the Linux computer.**
On a Mac, install and open [Docker Desktop](https://www.docker.com/products/docker-desktop/). On Linux, install Docker Engine (`sudo apt install docker.io`) and start it (`sudo systemctl start docker`), or use Docker Desktop. Without Docker, choose **None** or **This computer** as the agent's computer.

**"Your user has no access to Docker" (Linux).**
Add yourself to the `docker` group with `sudo usermod -aG docker $USER`, then log out and back in.

**A connector needs authorization.**
Click **Authorize in the browser**, on the agent's page or in Connectors, and sign in to the tool.

**"This Linux has no keyring open" when saving a password.**
Pingo keeps passwords only in the system keyring. Install `gnome-keyring` or another Secret Service (or turn on KWallet, on KDE), log out and back in, and try again. It works on any desktop or compositor, as long as the keyring is unlocked.

**The AppImage doesn't open on Ubuntu 24.04 or later.**
Ubuntu restricts the sandbox Electron apps use. Install the .deb instead: it brings the AppArmor profile that allows it.

**"Windows protected your PC" when opening the installer.**
The installer isn't code-signed, so SmartScreen doesn't know it yet. Click **More info**, then **Run anyway**, or install with the PowerShell command, which doesn't get the warning. On a company PC, IT may block apps that aren't signed.

**macOS asks for the Keychain after updating from 0.1.0.**
0.1.0 wasn't signed with Pingo's Apple certificate; later versions are, so it asks only this once. Click **Always Allow**.
</details>

## Development

```bash
git clone https://github.com/jussiesouto/pingo-open-source.git
cd pingo-open-source
npm install
npm run dev
```

You need Node 24+ and one harness signed in. `npm run dev` keeps its own data in `~/Library/Application Support/Pingo Open Source Dev` (on Linux, `~/.config/Pingo Open Source Dev`), apart from an installed Pingo. With `PINGO_FAKE_ENGINES=1`, agents answer with a scripted engine and a sample team, with no subscription at all.

| Command | What it does |
|---|---|
| `npm run dev` | The app with hot reload |
| `npm run typecheck` | Type checks everything |
| `npm test` | The core's tests: CLI stream parsers with recorded outputs, context, runs, limits, governance, routines, memory |
| `npm run build` | Builds into `out/` |
| `node scripts/screens.mjs <folder>` | Opens the build with Playwright on a temporary database and saves screenshots |


Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. The original design document, in Portuguese, is in [docs/spec-mvp.md](docs/spec-mvp.md).

## Community

Questions, bugs and feature requests go to [GitHub Issues](https://github.com/jussiesouto/pingo-open-source/issues).

## License

[Apache-2.0](LICENSE). Pingo is not affiliated with Anthropic, OpenAI or any of the tools it connects to.

The apps feature runs on [agent-desktop](https://github.com/vercel-labs/agent-desktop) by Vercel Labs (Apache-2.0), installed separately. Thank you!

Agents' drawn avatars come from [Open Bot Avatar](https://github.com/DominikScholz/open-bot-avatar) by Dominik Scholz (MIT), with its gallery. Thank you!
