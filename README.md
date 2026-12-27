# Desma

Free, local and blazingly fast graphic design toolset for you and your agent.

A Mac app and a 3.4 MB download.

<https://statemachines.app/desma>

## Install

Download [Desma](https://github.com/shomoD9/desma-releases/releases/latest/download/Desma.dmg), open it, and drag the app into Applications.

Or in a terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/shomoD9/desma-releases/main/install.sh | sh
```

The app is signed and notarized by Apple. You need a Mac with Apple silicon and macOS 15 or later.

To update, do the same again. The app shows when there is a new version.

## Connect your agent

Open the app and press **Connect an agent**. It has the steps for Claude, Claude Code, Codex, Cursor and others.

Claude Code can also use [the plugin](https://github.com/shomoD9/design-machine).

## If you had Design Machine

Desma takes its place and installs beside it. The older app and its designs in `~/DesignMachine/` stay as they are. Desma doesn't open those designs. Delete the older app when you no longer need it.

## Where your work is

In `~/Library/Application Support/Desma/`. To uninstall, delete the app. Delete that folder as well if you want your designs gone.

This repository holds the releases only. The source is at [shomoD9/design-machine](https://github.com/shomoD9/design-machine), under MIT.
