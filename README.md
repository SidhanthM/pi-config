# pi-config

My personal [Pi](https://github.com/earendil-works/pi) configuration for macOS: settings, packages, extensions, themes, skills, and agent definitions.

![Pi terminal](assets/pi-terminal.png)

This is **not** meant to be installed as one big package. Browse the repo and copy the pieces you want into your own Pi config. If you want the whole setup on a new Apple Silicon Mac, the installer below does that.

## Install the whole setup

On Apple Silicon macOS, install Command Line Tools and [Homebrew](https://brew.sh/) first:

```bash
xcode-select --install
```

Then:

```bash
git clone https://github.com/SidhanthM/pi-config.git ~/pi-config
cd ~/pi-config
./install --dry-run   # preview the plan
./install
```

`./install` installs the Homebrew dependencies, copies the tracked files into `~/.pi-config`, points `PI_CODING_AGENT_DIR` at `~/.pi-config/pi/agent` through a managed block in `~/.zshenv`, installs Pi if it is missing, and restores the packages declared in `settings.json`. Any destination file it replaces is backed up to `~/.dotfiles-backups` first. Pass `--yes` to skip the confirmation prompt.

If the repo already lives at `~/.pi-config`, run `./install` there. No copy is needed.

> **Existing Pi users:** do not clone over `~/.pi-config` or `~/.pi/agent`. Copy the pieces you want instead, so your own auth, sessions and settings stay in place.

## Copy a piece

Single-file extension:

```bash
cp pi/agent/extensions/header.ts ~/.pi/agent/extensions/
```

Directory extension or agent:

```bash
cp -r pi/agent/extensions/subagent ~/.pi/agent/extensions/
cp pi/agent/agents/scout.md ~/.pi/agent/agents/
```

Then restart Pi or run `/reload`.

## Contents

### Extensions

- `ask-user-question.ts`: lets the agent ask you a question through a UI popup
- `header.ts`: the Ouroboros startup header, rendered as Braille art; `/builtin-header` restores Pi's default
- `statusline.ts`: a custom status line
- `turn-timing.ts`: records how long each turn takes
- `subagent/`: delegates tasks to specialized agents, each in a separate `pi` process

### Agents

- `executor.md`: owns implementation work such as features, fixes, tests and docs; needs a goal, owned paths and a runnable check
- `scout.md`: fast, read-only codebase reconnaissance
- `researcher.md`: web research and synthesis
- `verifier.md`: fresh-context adversarial verification of completed work; reports CONFIRMED or REFUTED with evidence and never fixes

### Themes

- `fuji-night.json` (the default)
- `muted-dark.json`

### Packages

Declared in `pi/agent/settings.json` and restored with `pi update --extensions`:

- `pi-effort`: per-model reasoning effort and fast mode
- `pi-web-search`: web search
- `pi-observational-memory`: session memory; uses its own configured model
- `pi-reset-usage-limit`: usage-limit reset
- `pi-google-services`: Google services
- `pi-mcp-adapter`: MCP server adapter (`pi/agent/mcp.json`; no servers are declared yet)

## Requirements

- Apple Silicon macOS (the installer uses `/opt/homebrew`)
- Node.js 22.19.0 or newer, for Pi
- Homebrew, for `./install`

## After installing

Open a new terminal and run `pi`. Then:

1. `/login` to sign in.
2. `/model` to pick a model your account supports. Model IDs in the settings can become unavailable, so check them rather than assuming they still work.
3. Send a small test prompt. This uses model usage.

Authentication, sessions and caches are never stored in this repo.

## Sources

- [Pi](https://github.com/earendil-works/pi), the coding agent this config runs on
- [Homebrew](https://brew.sh/)
