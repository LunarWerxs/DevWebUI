<a href="https://devwebui.lunarwerx.com/"><img src=".github/readme.webp" alt="DevWebUI: all your dev servers in one pane, with Running and Stopped marks and a Restart menu" width="100%"></a>

# DevWebUI

A dashboard and MCP server for your local dev servers. Start, stop and watch them all from one page, and let your AI coding agent use the same controls.

**[Download](https://github.com/LunarWerxs/DevWebUI/releases/latest)** · [Quick start](#quick-start) · [Website](https://devwebui.lunarwerx.com/) · [For AI agents](#drive-it-from-an-ai-agent-mcp) · [FAQ](#faq) · [Changelog](CHANGELOG.md)

[![Stars](https://img.shields.io/github/stars/LunarWerxs/DevWebUI?color=f6b02e)](https://github.com/LunarWerxs/DevWebUI/stargazers) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lunarwerxs-devwebui-89a9de31/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lunarwerxs-devwebui-89a9de31)


## TL;DR

- **One click** to start, stop or restart any server, with live status, CPU, memory and logs.
- **One panel per repo.** A small `.devwebui` file keeps a project's servers together.
- **Port already taken?** It tells you what is holding it, and frees it if you ask.
- **Errors that stay put.** Repeats fold into one entry, and every `file:line` opens in your editor.
- **Made for agents too.** An MCP server drives the same servers you click.
- **Runs on your machine.** No account. On Windows it lives in the tray.

<img src="docs/screenshot.png" alt="DevWebUI with two projects, each showing its servers with status, port, uptime, CPU and memory" width="100%">

## Quick start

| System | Download |
|---|---|
| **Windows** | [devwebui-windows-x64.exe](https://github.com/LunarWerxs/DevWebUI/releases/latest/download/devwebui-windows-x64.exe) |
| **macOS**, Apple silicon | [devwebui-macos-arm64.tar.gz](https://github.com/LunarWerxs/DevWebUI/releases/download/v1.4.0/devwebui-macos-arm64.tar.gz) |
| **macOS**, Intel | [devwebui-macos-x64.tar.gz](https://github.com/LunarWerxs/DevWebUI/releases/download/v1.4.0/devwebui-macos-x64.tar.gz) |
| **Linux** x64 | [devwebui-linux-x64.tar.gz](https://github.com/LunarWerxs/DevWebUI/releases/latest/download/devwebui-linux-x64.tar.gz) |
| **Linux** ARM | [devwebui-linux-arm64.tar.gz](https://github.com/LunarWerxs/DevWebUI/releases/latest/download/devwebui-linux-arm64.tar.gz) |

**Windows:** run it. DevWebUI opens in your browser and lives in the tray: right-click for
**Open / Restart / Stop all processes / Quit**.

**macOS and Linux:** unpack it, then start it from a terminal:

```bash
tar -xzf devwebui-*.tar.gz
./devwebui          # then open http://localhost:4000
```

The newest Mac download is 1.4.0 for now; Windows and Linux are ahead of it.

The Windows and Mac programs are signed by **LUNARWERX LLC**, and Apple has notarized the Mac ones.
Checksums are in [SHA256SUMS.txt](https://github.com/LunarWerxs/DevWebUI/releases/latest/download/SHA256SUMS.txt). DevWebUI updates itself: **Check for updates** in the menu.

**On the 1.3.0 download?** That one cannot update itself. Download the newest version once by hand; from
then on it updates itself. Your projects and settings are kept.

**Installed from source before 1.3.0?** That copy keeps working but gets no more updates. Download the
program instead; your projects and settings in `~/.devwebui` are kept.

On its first launch DevWebUI scans once for [`.devwebui` files](#devwebui-files) and recognizable
dev-script projects. After that, startup scanning stays off unless you enable it in Settings; use
**Add project**, drop a folder or `.devwebui` file onto the Windows launcher, or run
`devwebui open <path>` whenever you want to register something new.
The GUI and API share one port (default `4000`); if it's
taken, the daemon hops to the next free one and opens the URL it actually bound.

## What you get

<details>
<summary>The full list, with pictures</summary>

- **One-click control**: start / stop / restart any dev server; live status, CPU, memory, logs.
- **One panel per repo**: a `.devwebui` file groups every process under one collapsible header; your projects auto-reload next launch.
- **Runtime-aware launches**: automatic mode follows each project's lockfile, and compatible Bun/Node commands launch without a permanent shell wrapper.
- **Port-conflict rescue**: detects a taken port, tells you which process is holding it, and frees it on request.
- **One origin for every server**: open any managed process through DevWebUI's own port at `http://<target>.localhost:4000` (or `/proxy/<target>/`), where `<target>` is a process id like `p1a2b3c4.web`, a project name like `my-app`, or a declared port; HTTP and WebSocket (HMR) are relayed, only to ports a registered process declares, behind the same cross-site guard as the API.
- **Persistent error log**: de-duplicated stderr / crashes / error-looking stdout that survives restarts. Every `file:line:col` in it is a link that opens that line in the editor you already have running (VS Code and its forks, JetBrains IDEs, Zed, Sublime Text, Notepad++); set `DEVWEBUI_EDITOR` to the editor's executable to pick one explicitly.
- **Desktop shortcuts (Windows)**: send any server (or a whole repo) to your Desktop from the ⋮ menu; double-click starts it, linked servers and all, in a small window with a Stop button.
- **Built for agents**: a full set of MCP tools drives the same daemon you click, off one shared state.
- **Localized & themed**: full i18n (English base), light/dark.
- **Lives in your tray**: a Windows tray app runs the daemon hidden; Open / Rebuild / Restart / Quit.

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Live logs, streamed</b><br/>
      Tail any process without leaving the pane.<br/><br/>
      <img src="docs/logs.png" alt="Live per-process logs streaming in DevWebUI" />
    </td>
    <td width="50%" valign="top">
      <b>De-duplicated error log</b><br/>
      Repeats collapse into one entry with a count, and it survives restarts.<br/><br/>
      <img src="docs/errors.png" alt="DevWebUI's de-duplicated error log, with occurrence counts" />
    </td>
  </tr>
</table>

<p align="center"><sub>Dark by default, a light theme ships too.</sub></p>
<p align="center"><img src="docs/light.png" alt="DevWebUI in its light theme" width="820" /></p>

</details>

## How it compares

<details>
<summary>Beside hotel, PM2 and Docker Compose</summary>

- **vs. hotel and exo**: both are local dev-server GUIs, but neither has shipped a release in a
  while. DevWebUI is actively maintained and pairs its GUI with an MCP server, which neither offers.
- **vs. PM2's web UI (PM2 Plus / PM2.io)**: PM2 itself is free from the CLI, but its hosted
  monitoring dashboard is a paid product beyond a limited free tier. DevWebUI's GUI is free and
  runs entirely on your machine, no account needed for core functionality.
- **vs. Docker Compose / devcontainers**: these give you full container isolation, which is more
  infrastructure than most local dev-server juggling needs. DevWebUI runs your existing commands
  (`npm run dev`, `bun run dev`, etc.) directly, no containers or config rewrite required.

</details>

## `.devwebui` files

<details>
<summary>How to describe a project</summary>

One small file per repo lists the servers to run. Drop it in the repo root and click **Add project**:

```jsonc
{
  "name": "Connections",
  "processes": [
    { "id": "main", "name": "Main SPA", "command": "bun run dev:main", "autostart": true },
    { "id": "pay", "name": "Pay plane", "command": "bun run dev:pay", "port": 4020 }
  ]
}
```

Per-process: `id`, `name`, `command`, plus optional `cwd`, `port`, `url`, `color`, `env`,
`autostart`, `waitForPort`, `links`, `companion`, `compose`, `answers`. You can also add and edit
processes right in the GUI, and DevWebUI writes them back to the file. `links` groups servers that
run as one unit (starting or stopping one starts or stops them all); `companion` marks a process,
like a shared database, that starts alongside any other process in the project you start by hand.
A `compose` block brings the repo's `docker compose` stack up first, waits for its ports, and
injects `DATABASE_URL`/`REDIS_URL`-style env derived from each service's image. `answers` lists expect/send rules that type a reply into stdin when a program that reads it without
a TTY check (a shell `read`, `set /p`, Python `input()`, a custom setup script) stops at a prompt,
so it does not wait forever with no terminal to type into.

**Full field spec + a copy-paste prompt that writes the file for you →** [`AI_GUIDE.md`](AI_GUIDE.md)

</details>

## Drive it from an AI agent (MCP)

<details>
<summary>Connect Claude Code, Cursor and others</summary>

The MCP server is a thin stdio client over the running daemon, so the GUI and your agents share one
state. Start the daemon, then register:

```jsonc
{
  "mcpServers": {
    "devwebui": {
      "command": "/absolute/path/to/devwebui",
      "args": ["mcp"]
    }
  }
}
```

45 tools cover projects, processes (start/stop/restart, enable/disable, all), logs, the error
log (with jump-to-source via `open_in_editor`), threshold alerts, and the live browser tabs of your dev apps: an opt-in `<script>` snippet lets
an agent read a page's client-side errors and call inspection tools the app registers on the page. **Full list →** [`AI_GUIDE.md`](AI_GUIDE.md#for-an-ai-driving-devwebui-over-mcp)

</details>

## CLI

<details>
<summary>Every command</summary>

```bash
devwebui start | stop | status | list                 # boot / stop the daemon, inspect state
devwebui start-process | stop-process | restart-process <id|name>
devwebui start-all | stop-all
devwebui alerts list | add | enable | disable | remove | events | clear  # threshold alert rules + fired-event history
devwebui open <folder|file.devwebui>                  # add/drop a project; starts it if already added
devwebui pairing codes | clients | revoke <id>        # local API auth: pairing codes + paired browsers
devwebui mcp                                           # the stdio MCP server for agents
```

A thin client over the same REST API the GUI and MCP use. Run `devwebui --help` for the rest;
`DEVWEBUI_URL` / `DEVWEBUI_PORT` point it at another daemon.

### Locking the local API to you

By default the daemon's REST API answers any local caller that is not a cross-site browser page.
Start it with `DEVWEBUI_REQUIRE_AUTH=1` to require a credential on every `/api` route except
`/api/health` and the pairing handshake. That includes `/api/browser/*`: the page snippet has no
credential to send, so with the flag on, dev pages cannot connect and the browser-tab tools find none.

- **Cookie file.** Every boot the daemon writes a fresh random secret to `.cookie` in its data dir
  (`~/.devwebui`, owner-only) and deletes it on exit. The CLI and the MCP server read it and send it
  automatically, so nothing needs configuring; a process that cannot read your data dir is refused.
  The secret is only ever sent to a loopback address, even when `DEVWEBUI_URL` points elsewhere.
- **Pairing a browser.** A browser cannot read that file, so the GUI shows a pairing screen. Click
  _Get a pairing code_, then type the 6-digit code the daemon prints (or that
  `devwebui pairing codes` lists). The browser keeps its own key in the GUI origin's local storage
  and sends it as a header, never as a cookie: browsers share cookies across every localhost port,
  so a cookie would reach the dev servers you open from the dashboard. List paired browsers with
  `devwebui pairing clients` and revoke one with `devwebui pairing revoke <id>`.
  Codes expire after 5 minutes. Ten wrong guesses (from anyone) lock pairing for 15 minutes, so a
  misbehaving local process can hold pairing shut for that long; the CLI and MCP are unaffected.

The tray's Restart, Quit and _Stop all processes_ carry its session token and keep working.

</details>

## Local-first

<details>
<summary>What it can reach and what it keeps</summary>

DevWebUI runs entirely on your machine: a single daemon on your localhost, under the
[PolyForm Noncommercial License](LICENSING.md). Core functionality needs no account and no cloud. Two optional extras:

- **Settings sync**: sign in with a LunarWerx Connections account to sync a small allowlist of
  portable prefs + theme across machines. Off by default; only runs after you explicitly enable it
  in Settings. Signing out on one computer leaves the others signed in. `@cnct/connect` (the SDK it needs, which also ships the settings-store locker
  client) is an optional dependency that is installed but never imported or initialized unless
  you do.
- **Anonymous install ping**: the update check (`GET /api/updates`, cached 5 minutes, fired when
  the GUI loads or on the opt-in auto-update timer) first asks an install counter at
  `studio.connectionsapi.com`, then GitHub's own releases feed. The request to the counter carries a
  random per-install id plus your app version and OS family (Windows / macOS / Linux) so we know
  roughly how many installs exist. From that request, the server also derives and stores a coarse
  location (country, region, city, timezone), your network's ASN, locale, and a truncated user
  agent, but never an IP address. No hostname, username, path, or account info is ever sent. The
  request also fails silently and never blocks anything if it can't reach the network. Once a day
  DevWebUI also sends, under the same id, counts of what was used: actions by name
  (`act.projects.start` 4), which settings were changed and which are not at their default. A count
  is a name from DevWebUI's own code and a number, never a project, command, path or a setting's
  value, and they wait in `~/.devwebui/usage-counts.json` until they go. A start-up event and a few
  project and process actions are counted separately, without any id. Set
  `DEVWEBUI_NO_PING=1` or `DO_NOT_TRACK=1` to turn it off (the older `DEVWEBUI_PULSE_DISABLE=1` /
  `CONNECTIONS_PULSE_DISABLE=1` still work too); it's already off automatically in dev/test/CI
  runs.

</details>

## Stack

<details>
<summary>What it is built with</summary>

Bun + Hono daemon (HTTP + SSE) with a zero-dependency stdio MCP engine; Vue 3 + Vite, shadcn-vue on
Reka UI, Tailwind v4 (zinc + indigo, light/dark). See the [changelog](CHANGELOG.md) for what's landed.

</details>

## FAQ

<details>
<summary>Questions and answers</summary>

**Is DevWebUI free?**
For personal and other noncommercial use, yes. DevWebUI is free under the PolyForm Noncommercial
License (commercial use needs a licence, see [licensing](LICENSING.md)), and core functionality,
starting, stopping,
and monitoring your dev servers from the GUI or over MCP, needs no account and no cloud. The only
optional extras are cross-machine settings sync, off unless you enable it, and an anonymous install
ping for update checks with anonymous feature counts, on unless you set `DEVWEBUI_NO_PING=1`.

**Does it work offline?**
Yes. The daemon and GUI run entirely on your local machine, and starting, stopping, and monitoring
dev servers works with no network connection at all. The only features that reach the internet are
optional: settings sync (off by default) and a lightweight install ping used for update checks and
anonymous feature counts, which you can disable with `DEVWEBUI_NO_PING=1`.

**Is my data sent anywhere?**
No project data, commands, logs, or file paths leave your machine. If you enable it, settings sync
shares a small allowlist of prefs and theme via a LunarWerx Connections account. A separate
anonymous install ping (disable with `DEVWEBUI_NO_PING=1`) sends a random install id, app version,
and OS family, and once a day how often each action and setting was used, but never your IP address,
hostname, username, or file paths.

**What are the system requirements?**
Windows x64, macOS 13 or newer (Apple silicon or Intel) or Linux (x64 or ARM). It is one file with
nothing else to install. macOS and Linux tray support is on the roadmap.

**How is DevWebUI different from PM2's web UI, hotel, or exo?**
Hotel and exo are local dev-server GUIs that haven't shipped a release in a while, and PM2's web
dashboard (PM2 Plus / PM2.io) is a paid product beyond its free tier. DevWebUI is actively
maintained, free, and local-first, and pairs its GUI with a 45-tool MCP server so AI agents can
drive the same daemon you click.

**Can AI agents control DevWebUI directly?**
Yes. DevWebUI ships a stdio MCP server (`devwebui mcp`) with 45 tools
covering projects, starting/stopping/restarting processes, enabling/disabling them, logs, the
error log, and threshold alerts. It's a thin client over the same running daemon the GUI uses, so
an agent and a human see and change the same state.

**What is safe mode?**
If the DevWebUI daemon did not shut down cleanly last time (a crash, or a hard kill), the next
launch comes up in safe mode: your projects load, but nothing starts automatically, so a dev
server that takes the daemon down on start cannot put it in a crash loop. A banner links to the
recorded crash entry and offers **Leave safe mode**, which runs the skipped `autoStartOnLaunch`
set (servers an auto-update was resuming are not restarted). A reboot or logoff is not a crash
and does not trigger safe mode. You can
also start quietly on purpose with `devwebui --safe-mode` (or `DEVWEBUI_SAFE_MODE=1`).

**How do I add a project?**
Drop a `.devwebui` file (one per repo, listing its dev servers) in the repo root and click **Add
project** in the GUI, or run `devwebui open <path>` from the CLI. On first launch DevWebUI also
scans once for `.devwebui` files and recognizable dev-script projects automatically.

**Can I use DevWebUI without the GUI?**
Yes. The `devwebui` CLI is a thin client over the same REST API the GUI and MCP server use:
`devwebui start` / `stop` / `status` / `list` manage the daemon, and `start-process` /
`stop-process` / `restart-process` control individual servers by id or name.

On the roadmap: macOS / Linux tray, an in-GUI env editor, and multi-host.

</details>

## What DevWebUI is

<details>
<summary>The longer description</summary>

DevWebUI is a GUI and MCP control plane for local dev servers that lets developers start, stop,
restart, and monitor every dev process in a project from one dashboard, and lets AI coding agents
drive the same daemon over MCP, replacing a dozen terminal tabs of manual `bun run dev` babysitting.

The good local-dev GUIs (hotel, exo) are abandoned. PM2's web UI is paid. Everything else that's
still maintained is a TUI or a heavy container/k8s tool. Nobody ships the one thing you actually
want for a fleet of dev servers: **a GUI and MCP over one daemon**, so you click, your agents
automate, and everyone works off a single source of truth.

DevWebUI is made by [LunarWerx Studios](https://lunarwerx.com), an independent software studio.

</details>

## License

[PolyForm Noncommercial 1.0.0](LICENSE) © LunarWerx Studios, from 2026-10-22 on. Free for
personal and other noncommercial use; commercial use needs a licence from
LunarWerx ([request one](https://github.com/LunarWerxs/DevWebUI/issues/new?template=licence_quote.yml)).
Releases through 1.2.0 were MIT, and that grant stays in effect for those copies; see
[licensing details](LICENSING.md).

Made by **[LunarWerx Studios](https://lunarwerx.com)**, also behind [RepoYeti](https://repoyeti.com),
[AgentHydra](https://agenthydra.lunarwerx.com), and [SageThumbs](https://sagethumbs.lunarwerx.com).
