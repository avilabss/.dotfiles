# OpenCode setup

OpenChamber is the interface; it runs OpenCode underneath. This repository
supplies OpenCode's configuration: one agent that does the work, a reviewer, a
final check before anything reaches you, and an expert for hard problems.

## Install and connect

OpenChamber does not install OpenCode, so install that first with its official
installer (on macOS: `brew install anomalyco/tap/opencode-v2`):

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

Then, from the dotfiles repository:

```bash
./bootstrap.sh --tags opencode,openchamber
```

The `openchamber` tag installs OpenChamber with npm; it needs Node.js and npm at
the version OpenChamber's package declares (24.14 or newer for 2.7). The
`opencode` tag links
this configuration to `~/.config/opencode/`. The configuration uses OpenCode 2.x's
native format, and the built-in Claude provider needs OpenCode 2.2.3 or newer.

Then connect the two providers, from OpenChamber's provider settings or with
`/connect` in the `opencode` terminal UI:

1. **OpenAI**: sign in with ChatGPT.
2. **Claude Agent**: first sign the Claude Code CLI in to your Claude plan (check
   `claude auth status`, or run `claude auth login --claudeai`), then choose its
   Claude Code login. `dev` and `big-brain` run on this provider. OpenCode 2.2.3
   and later ship it, so no plugin is needed, and it lists the models your
   `claude` CLI offers.

Only the `openai` and `claude-agent` providers are allowed. The `policies` list
in [`opencode.json`](../opencode/.config/opencode/opencode.json) denies the rest.

## How to work

Open a repository and say what you want. The default agent, `dev`, does the work
itself:

- Small or clear requests are done straight away.
- For larger or unclear ones it reads the code, gives a short plan and waits for
  your yes.
- It checks its work by running it, and tells you what it ran and what it didn't.
- When a change deserves it, `dev` asks `reviewer` for one pass over the finished
  diff, fixes what holds up and reports. There are no review rounds to manage.
- Hand it a ticket and ask for an MR, and it takes the work through to a draft:
  it asks what it needs up front, builds, gets the review, has `final-review`
  check the whole deliverable (rerunning the tests itself), then pushes and opens
  the draft. What is left is your review.
- Merging, deploying and anything else that leaves the machine still happen only
  when you ask.
- Agents don't post comments or replies in your name. When asked to address
  review comments they fix the code and mark each one with a ✅ reaction. If a
  reply is worth sending they draft it and post it only once you approve the text.

You can always steer: "skip the review", "review only, don't fix", "plan first",
"ask big-brain".

## Agents

| Agent | Use | Model |
|---|---|---|
| [`dev`](../opencode/.config/opencode/agents/dev.md) | Default. Plans when needed, edits, runs, verifies and reports | `claude-agent/opus#high` |
| [`reviewer`](../opencode/.config/opencode/agents/reviewer.md) | One read-only pass over a finished change; can run tests | `openai/gpt-6.2-astra#high` |
| [`final-review`](../opencode/.config/opencode/agents/final-review.md) | Once, before a draft MR is opened: is the whole deliverable ready for you? Reruns the checks itself | `claude-agent/fable#high` |
| [`big-brain`](../opencode/.config/opencode/agents/big-brain.md) | Second opinion on a hard problem or an expensive decision | `claude-agent/fable#xhigh` |

The author and the reviewer are on different vendors on purpose, so one model's
blind spots get a second look, and the final check is a third model again. The
fast model does the interactive work and the slower one makes its single review
pass. `opus` and `fable` are the Claude CLI's names for the current Opus and
Fable (5.5 and 5.2 today); they move when a new one ships, and the CLI drops the
versioned id for whichever model is current.

To change a model, edit the `model:` line in the agent's file and restart
OpenCode. `/audit` runs `dev` on its own model, set in its command file. The hidden `title` agent's model is in `opencode.json`.

One limit worth knowing: the reviewers cannot use the edit tool but do have a
shell, so "read-only" is an instruction, not a sandbox.

## Commands

| Command | Purpose |
|---|---|
| [`/review [scope]`](../opencode/.config/opencode/commands/review.md) | One independent review of the current change |
| [`/simplify [scope]`](../opencode/.config/opencode/commands/simplify.md) | Simplify the current change without changing what it does |
| [`/handoff [focus]`](../opencode/.config/opencode/commands/handoff.md) | Write a note under `~/.local/state/opencode/handoffs/` for a fresh session |
| [`/audit [scope]`](../opencode/.config/opencode/commands/audit.md) | Audit a repository or module with the `code-audit` skill; reports first, fixes only when asked |
| [`/harvest [scope]`](../opencode/.config/opencode/commands/harvest.md) | Up to three lasting improvements from finished work, and what to delete |
| [`/wb-start <ticket> <branch> [context]`](../opencode/.config/opencode/commands/wb-start.md) | Start or continue a Whitebox ticket |
| [`/wb-review <url> [...]`](../opencode/.config/opencode/commands/wb-review.md) | Read-only review of one Whitebox effort |
| [`/remote-compute-cleanup`](../opencode/.config/opencode/commands/remote-compute-cleanup.md) | Tear down the active remote-compute worker |

## Skills

Skills load on their own when a task matches. To force one, name it: "use the
whitebox-review skill on this MR".

| Skill | Use it when |
|---|---|
| [`diagnosing-bugs`](../opencode/.config/opencode/skills/diagnosing-bugs/SKILL.md) | A hard, intermittent, recurrent or performance bug needs disciplined diagnosis |
| [`code-audit`](../opencode/.config/opencode/skills/code-audit/SKILL.md) | Auditing or maintaining a whole repository or module rather than one change |
| [`remote-compute`](../opencode/.config/opencode/skills/remote-compute/SKILL.md) | All project execution should run on a disposable SSH worker while the local worktree stays authoritative |
| [`technical-documentation`](../opencode/.config/opencode/skills/technical-documentation/SKILL.md) | Writing or reviewing substantial docs, onboarding or non-obvious code contracts |
| [`unslop`](../opencode/.config/opencode/skills/unslop/SKILL.md) | Polishing prose for clarity without changing meaning or voice |
| [`frontend-design`](../opencode/.config/opencode/skills/frontend-design/SKILL.md) | Building new UI or reshaping an existing one with a deliberate visual direction |
| [`whitebox-development`](../opencode/.config/opencode/skills/whitebox-development/SKILL.md) | Working a Whitebox ticket across core, plugins and SDKs, including [publication and merging](../opencode/.config/opencode/skills/whitebox-development/references/merge-request-workflow.md) and [SBC testing](../opencode/.config/opencode/skills/whitebox-development/references/sbc-testing.md) |
| [`whitebox-review`](../opencode/.config/opencode/skills/whitebox-review/SKILL.md) | Reviewing Whitebox core, plugin or cross-repository changes |
| [`freecad-design`](../opencode/.config/opencode/skills/freecad-design/SKILL.md) | Editable native FreeCAD models, parameter and geometry checks, mechanical exports |
| [`kicad-design`](../opencode/.config/opencode/skills/kicad-design/SKILL.md) | Exact parts, native schematic and PCB work, electrical and release checks |
| [`hardware-integration`](../opencode/.config/opencode/skills/hardware-integration/SKILL.md) | Board and enclosure interfaces, STEP exchange and fit evidence |

`remote-compute user@host` treats the whole worker as disposable: after it
verifies SSH access, the agent may install packages, change services, prune
containers and reboot that host without asking again. Point it only at a machine
you are happy to lose. `/remote-compute-cleanup` wipes the worker's local state.
Neither ever covers external or shared systems.

The hardware skills were proven on Fedora 44 with the FreeCAD 1.1.4 Flatpak and
KiCad CLI 10.0.8. You install those applications; bootstrap does not. The skills
use headless macros and the KiCad CLI. The `freecad` MCP server is also enabled
(see [MCP servers](#mcp-servers)); it needs freecad-mcp v0.1.32 or later, the
first release whose client never resends a call after a lost response. Older
versions could apply one change twice.

## MCP servers

OpenCode starts a stdio MCP server once per open directory, and OpenChamber gives
every chat its own directory, so local servers used to pile up. Instead, one
systemd user service, `opencode-mcp`, runs [`mcp-proxy`](https://github.com/sparfenyuk/mcp-proxy)
with one copy of each server, and `opencode.json` connects to it over HTTP:

| Server | URL | Needs |
|---|---|---|
| `blender` | `http://127.0.0.1:18765/servers/blender/mcp` | Blender 5.1+ running; the MCP add-on listens on port 9876 |
| `freecad` | `http://127.0.0.1:18765/servers/freecad/mcp` | FreeCAD running with the freecad-mcp add-on's RPC server |
| `rea` | `http://127.0.0.1:18765/servers/rea/mcp` | `rea-setup` (below) |

The servers are listed in
[`opencode/.config/opencode-mcp/servers.json`](../opencode/.config/opencode-mcp/servers.json);
the unit is [`opencode-mcp.service`](../opencode/.config/systemd/user/opencode-mcp.service).
Install or update everything with:

```bash
./bootstrap.sh --tags opencode   # links the files
opencode-mcp-setup               # mcp-proxy, Blender Lab's server and add-on, starts the service
```

`opencode-mcp-setup` pins `mcp-proxy` 0.15.0 and Blender Lab's official
[MCP server](https://www.blender.org/lab/mcp-server/) v1.0.3 (cloned to
`~/.local/share/blender-mcp`; the PyPI `blender-mcp` is a different project). It
installs the add-on from its checksummed release zip and turns on Blender's
**Allow Online Access**, without which the add-on won't listen. The FreeCAD
server comes from your freecad-mcp checkout under the FreeCAD Flatpak's `Mod`
directory; update it with `git pull` there.

The Blender and FreeCAD tools run any Python the model writes, with your
permissions. The proxy listens on loopback only with CORS off, so web pages
can't reach it, but any local program can. Blender's own HTTP mode is not used
because it allows every origin.

After editing `servers.json`, run `systemctl --user restart opencode-mcp`; open
directories reconnect on their next tool call, or use `/mcps` to reconnect.
`journalctl --user -u opencode-mcp` shows the servers' logs.

## Shared rules

[`opencode/.config/opencode/AGENTS.md`](../opencode/.config/opencode/AGENTS.md) is
stowed as `~/.config/opencode/AGENTS.md` and loaded for every agent, alongside
the project's own `AGENTS.md`. Keep it short: every line is paid for in every
session.

## After changing configuration

`~/.config/opencode` links into this checkout, so edits here are live. Changes to
the global `AGENTS.md` apply on the next request. Changes to agents, commands,
skills or `opencode.json` need OpenCode to reload: run `openchamber restart`, or
use **Settings → General → OpenCode CLI → Restart OpenCode** in OpenChamber. Do
it between tasks, because it cancels pending permission prompts. Existing
sessions keep the agent and model they started with; switch the agent in the
session or start a new one.

## Reverse engineering with REA

REA analyses binaries, packages and APKs through Ghidra and JADX. Install OpenCode
first, then opt in:

```bash
./bootstrap.sh --tags opencode
rea-setup
```

`rea-setup` installs the pinned `rea-agents@6.4.0` into `~/.local`, downloads
`jadx-headless-mcp` 0.7.1 with a fixed SHA-256 check, and links the bundled
`reverse-engineer-anything` skill into `~/.config/opencode/skills/`. It needs
Node.js 22.19+, 24.11+ or 26+, npm and curl. It does not install Ghidra, Java,
IDA or the JADX Flatpak. Supply Ghidra 12.1.x and a full 64-bit JDK 21+ yourself,
then set their paths in `~/.config/rea/env` (created from the tracked
`env.example`, ignored by Git):

```bash
export GHIDRA_INSTALL_DIR="$HOME/Extras/ghidra_12.1.4"
export JAVA_HOME="/absolute/path/to/full-jdk"
export IDA_INSTALL_DIR="$HOME/ida-free-9.4"  # Optional GUI launcher
```

| Command | Use |
|---|---|
| `rea-local` | REA CLI with the same host configuration as the MCP server |
| `ghidra-headless` | Ghidra's `analyzeHeadless` with the configured paths |
| `ghidra`, `ida-free` | Open the GUIs. IDA Free cannot serve REA's IDA provider |
| `jadx -d output app.apk` | Flatpak JADX CLI |

```bash
rea-local doctor --provider ghidra --format json
rea-local mcp doctor --json
rea-local function /absolute/path/to/program main --provider ghidra --format json
rea-local inspect-android-package /absolute/path/to/app.apk --format json
```

Agents use `rea-local` from the shell, and the `rea` MCP tools come through the
shared service (see [MCP servers](#mcp-servers)). A project-level `rea` entry
replaces the global one entirely. Don't run `rea setup` or `rea update` over this
configuration: REA 6.4.0 expects the older OpenCode config shape. To upgrade,
change the pinned version (and the engine URL and checksum when needed) in
`rea-setup` and rerun it.

## Running OpenChamber

OpenChamber's own CLI runs and supervises the server, so this repository only
installs it. Start a new login shell, or source `~/.zprofile`, before
`openchamber update` so npm uses the user-writable `~/.local` prefix.

```bash
openchamber serve --port 4097            # start in the background
openchamber status                       # what is running, and on which port
openchamber logs                         # follow the log
openchamber restart                      # stop and start; reloads OpenCode too
openchamber stop
openchamber startup enable --port 4097   # start at login (systemd user unit)
```

By default it listens on `127.0.0.1` only, so nothing is exposed. To use it from
a phone or another computer, pair that device instead of opening a port:

```bash
openchamber connect-url --port 4097 --qr --relay
```

The relay transport is end-to-end encrypted and works without any open port.

`--lan` binds to `0.0.0.0`. Use it only together with `--ui-password`: anyone who
reaches the UI gets a shell as you, and on Fedora Workstation the default
firewall zone leaves ports 1025–65535 open, so a LAN bind is reachable from
whatever network you are on.

### Database maintenance

`opencode-db-vacuum` checks and compacts the OpenCode database at
`~/.local/share/opencode/opencode.db`. It refuses to run while OpenCode or
OpenChamber is up, so run `openchamber stop` and close any `opencode` process
first. Sessions are kept; only free space is reclaimed.
