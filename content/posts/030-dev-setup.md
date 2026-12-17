---
title: "My development setup: tiled windows, push-to-talk dictation, and two agent harnesses"
description: "A tour of the machine I develop on: niri tiling windows over zellij sessions, voxtype push-to-talk dictation into any cursor, DankMaterialShell theming, fish, and the omp and Orca agent harnesses pointed at a remote A100 box."
categories: ["Workflow", "Linux"]
tags: ["niri", "zellij", "voxtype", "kitty", "DankMaterialShell", "fish", "Orca", "Wayland"]
date: 2026-12-17
---

This is the machine I develop on: Arch Linux on a Zen kernel, a Wayland session, and one design goal running through every choice below — type less, supervise more. Speech goes in through the microphone, agents do the first draft, and my hands mostly steer.

## Windows: niri over zellij

The compositor is [niri](https://github.com/YaLTeR/niri), a scrollable tiling Wayland compositor: windows live in columns, and the workspace scrolls horizontally instead of shoving everything onto one grid. `Mod+D` or `Mod+Tab` opens the overview when I need to see everything at once, and DankMaterialShell supplies the keybind cheatsheet (`Mod+Shift+/`) so I never have to remember more than the overview key.

Terminals come up from `Mod+T` / `Mod+Return` as [kitty](https://sw.kovidgoyal.net/kitty/), themed by DankMaterialShell below. Inside kitty, [zellij](https://zellij.dev) does the window juggling: one named session per project or worktree — `zellij a mstagent-feat` to jump into the agent's tree — with layouts and plugins under `~/.config/zellij`. Sessions survive a closed terminal, so a crashed kitty window costs me nothing but a reattach.

The split matters: niri owns spatial memory (where things are on screen), zellij owns stateful work (what is running per project). Neither tool is asked to do the other's job.

## Speaking instead of typing: voxtype

[voxtype](https://github.com/peteonrails/voxtype) is a local dictation daemon: it holds whisper.cpp on this machine, never sends audio anywhere, and types the transcript at the cursor — into the terminal, an editor, or an agent CLI alike. The config in `~/.config/voxtype/config.toml` is deliberately small:

- push-to-talk on `SCROLLLOCK`, plus a toggle from niri (`Mod+S` to dictate, `Mod+Shift+S` to cancel);
- local backend, `base.en` model, English, filler words filtered;
- output mode `type` (wtype/dotool/ydotool drivers, clipboard fallback) with zero inter-key delay.

It runs as a systemd user service with a GTK on-screen display (`voxtype-osd-gtk`) so I can see recording state without looking at a bar, and it writes a state file that bar integrations can read. Dictation that lands exactly where the cursor is — including mid-prompt in an agent session — is what makes the voice-first workflow practical.

## Editing and navigation inside the terminal

Everything inside the terminal stays keyboard-first: [Neovim](https://neovim.io) for text, [lazygit](https://github.com/jesseduffield/lazygit) for git, [yazi](https://github.com/sxyazi/yazi) for files. The surrounding CLI suite is the modern replacement for the old defaults — `bat` for previews, `glow` for markdown, `eza` for listings, `rg` for search, `fd` for file finding, `fzf` for fuzzy picking, `btop` for monitoring. The fish abbreviations above wire these into muscle memory, so the tooling never fights the reflexes.

## Shell and look: fish + DankMaterialShell

The shell is [fish](https://fishshell.com) with abbreviations doing most of the alias work: `ls`/`ll` expand to `eza`, `grep` to `rg`, `vi`/`n` to `nvim`, `c` to `opencode`, `lz` to `lazygit`, `yz` to `yazi`.

[DankMaterialShell](https://github.com/AvengeMedia/DankMaterialShell) is the theming and shell layer: the bar, the launchers (`Mod+Space` and friends), the wallpaper carousel (`Mod+P`), border blur, and the shared theme files that keep kitty and alacritty on the same palette as the bar. One theme layer across shell, terminal, and bar means my eyes are not paying for three unrelated color schemes.

## How the session boots

The desktop is systemd-managed: `niri.service`, `dms.service`, `voxtype.service`, and `xwayland-satellite.service` (for X11-only apps) run as user services, so a restart or relogin brings the whole stack back without a single manual step. niri itself spawns the polkit authentication agent and `fcitx5` — the input method that handles CJK composition — at startup, and an environment block puts Qt and Electron applications on Wayland (`QT_QPA_PLATFORM=wayland`, `ELECTRON_OZONE_PLATFORM_HINT=auto`). Anything else that should follow the session rides xdg-desktop-autostart.

## Harnesses: omp and Orca

Two agent harnesses sit on top of all this. **omp** is the terminal harness I use for editing, audits, and commits — scoped commits, subagents, and browser-driven verification included. **Orca** manages the worktrees, terminals, and paired sessions around it.

The remote half is a script, `quest-llm`, on my PATH: it starts a Slurm job on the quest cluster (2× A100), brings up a [vLLM](https://github.com/vllm-project/vllm) server serving Qwen3.8-27B, opens an SSH tunnel, and waits. `quest-llm launch --omp` then opens omp pointed at the remote model; `status`, `webui` (Open WebUI on `:3000`), and `terminal` (an agent shell on `:8010`) cover the rest. Local machine for editing and supervising, GPU box for inference-heavy runs, one command between them.

## Cheat sheet

The whole stack fits in two tables.

| Layer | Tool | Config |
|---|---|---|
| Compositor | niri | `~/.config/niri/config.kdl` |
| Terminal | kitty, DMS-themed | `~/.config/kitty/` |
| Sessions | zellij | `~/.config/zellij/` |
| Dictation | voxtype | `~/.config/voxtype/config.toml` |
| Shell and theme | fish + DankMaterialShell | `~/.config/fish/config.fish`, `~/.config/DankMaterialShell/` |
| Editing | nvim, lazygit, yazi | `~/.config/nvim/` |
| Remote GPU | quest-llm | `~/.local/bin/quest-llm` |

| Keys | Action |
|---|---|
| `Mod+D` / `Mod+Tab` | Overview |
| `Mod+T` / `Mod+Return` | Terminal |
| `Mod+S` / `Mod+Shift+S` | Dictation toggle / cancel |
| `Mod+P` | Wallpaper carousel |
| `Mod+Space` and friends | DMS launchers |
| `Mod+Shift+/` | Keybind cheatsheet |

## The loop in one paragraph

I speak (voxtype) into whatever window niri has tiled for me, zellij keeps each project's state alive inside that window, omp and Orca draft and verify the work, the quest tunnel supplies the heavy inference, and DankMaterialShell keeps the whole surface looking like one machine. Nothing in the stack exists for its own sake; each piece removes one kind of typing.