# dotfiles

Personal configuration files for **Pamod Malith** — a **CachyOS** / Hyprland desktop environment.

## System Overview

| Component     | Choice                                              |
| ------------- | --------------------------------------------------- |
| OS            | [CachyOS](https://cachyos.org/) (Arch-based)        |
| Compositor    | [Hyprland](hypr/.config/hypr/)                      |
| Session       | [UWSM](uwsm/.config/uwsm/env)                       |
| Shell         | Zsh (framework-free)                                |
| Prompt        | [Starship](https://starship.rs/)                    |
| Terminal      | [Kitty](kitty/.config/kitty/kitty.conf)             |
| Editor        | [Neovim](nvim/.config/nvim/) (LazyVim) + VS Code    |
| Launcher      | [Rofi](rofi/.config/rofi/) (12 themes)              |
| Bar           | [Noctalia](https://noctalia.dev/) (GTK4-based)      |
| Notifications | Noctalia (built-in center + popups)                 |
| Lock Screen   | hyprlock + hypridle                                 |
| Power Menu    | [wlogout](wlogout/.config/wlogout/)                 |
| PDF Viewer    | [Zathura](zathura/.config/zathura/zathurarc)        |
| File Manager  | Thunar + Yazi                                       |
| Clipboard     | cliphist + wl-clip-persist                          |
| Video         | [MPV](mpv/.config/mpv/mpv.conf)                     |
| Compose Key   | [XCompose](xcompose/.XCompose) (GTK/Qt via xim)     |
| AI Assistant  | [OpenCode](opencode/.config/opencode/)              |
| Theming       | Noctalia (Material 3, wallpaper-based, templates)   |

## Directory Structure

```
dotfiles/
├── hypr/         — Hyprland compositor (Lua modules)
├── uwsm/         — UWSM session environment variables
├── rofi/         — App launcher & menus
├── kitty/        — Terminal emulator
├── nvim/         — Neovim (LazyVim)
├── zsh/          — Shell config (modular)
├── starship/     — Prompt
├── mpv/          — Video player
├── zathura/      — PDF viewer
├── git/          — Global git config
├── opencode/     — AI coding assistant
├── setup/        — One-time machine setup (install + stow)
├── scripts/      — System utilities (update, cleanup, extract)
├── docs/         — Architecture notes
├── xfce4/        — XFCE helpers (kitty terminal)
├── xcompose/     — Custom compose key sequences
├── .vscode/      — Editor settings
└── archive/      — Retired configs (waybar, swaync, wayle, hypr screenshots)
```

Every config follows the `~/.config/<app>/` XDG convention. Apply with GNU `stow` or manual symlinks — or run `bash ~/dotfiles/setup/setup_zsh.sh` for a one-shot setup of the zsh stack (installs tools, stows the `zsh` package, sets zsh as login shell).

**Note:** Noctalia config lives at `~/.config/noctalia/` (not yet stowed). It uses Material 3 theming with wallpaper-based color generation (`m3-tonal-spot` scheme) and templates for GTK3/4, Kitty, Qt, btop, and more.

## Hyprland

Modular Lua configuration split into single-purpose files:

| Module              | Purpose                                                       |
| ------------------- | ------------------------------------------------------------- |
| `variables.lua`     | Central app paths, monitor names, workspace count             |
| `monitors.lua`      | eDP-1 laptop + HDMI-A-1 external display                      |
| `autostart.lua`     | Launches noctalia, cliphist, hypridle, polkit agent           |
| `binds.lua`         | Keybindings (`Super` + key combos)                            |
| `decorations.lua`   | Gaps, borders, shadows, blur                                  |
| `animations.lua`    | Curves and window animations                                  |
| `colors.lua`        | Cachy color definitions for decorations                       |
| `env.lua`           | Stub — env vars live in UWSM (`~/.config/uwsm/env`)           |
| `input.lua`         | Keyboard layout (US), touchpad, gestures                      |
| `layout.lua`        | Dwindle, Master, Scrolling layouts                            |
| `misc.lua`          | Misc settings                                                 |
| `windowrules.lua`   | Floating rules for dialogs, PIP, media apps                   |
| `workspaces.lua`    | Workspace rules                                               |

Also includes `hypridle.conf` (idle timeout → dim → lock → suspend) and `hyprlock.conf` (lock screen).

## Noctalia

GTK4-based bar/shell replacing Waybar/Wayle/SwayNC. Configured via `~/.config/noctalia/config.toml`:

**Bar layout** (top, 35px thick, concave corners):
- Start: `launcher`, `clock`, `spacer`, `group:g1` (temp, GPU, RAM)
- Center: `workspaces`, `spacer`, `active_window`
- End: `media`, `spacer`, `tray`, `notifications`, `network`, `volume`, `session`

**Widgets configured:**
| Widget | Purpose |
|--------|---------|
| `launcher` | App menu (secondary color) |
| `clock` | Time/date format: `HH:MM Day MM/DD/YY` |
| `workspaces` | Capsule pills, active=primary, inactive scaled 0.8 |
| `active_window` | Focused window title |
| `media` | Media player, hides when idle, title scroll on hover |
| `tray` | System tray in capsule (on_secondary fill) |
| `notifications` | Notification center with popups |
| `network` | WiFi/wired status |
| `volume` | Volume control |
| `session` | Power menu (error color) |
| `group:g1` | Capsule: CPU temp (no value), GPU temp, RAM used |

**Shell features:**
- Polkit agent enabled
- Apps launched as systemd services
- Screenshot → `swash` (clipboard + file)
- Greeter sync (manual)
- Session panel: floating, centered (lock/logout/suspend/reboot/shutdown)

**Theming:**
- Mode: dark
- Source: wallpaper (Material 3 tonal-spot scheme)
- Templates: btop, GTK3, GTK4, kcolorscheme, Kitty, Qt, alacritty
- Palettes stored in `~/.config/noctalia/palettes/`

## Rofi

12 themed launcher variants under `rofi/.config/rofi/themes/` (thanks to [newmanls](https://github.com/newmanls/rofi-themes-collection)) plus scripts:

| Script | Purpose |
|--------|---------|
| `launcher.sh` | Application launcher (`rofi -show drun`) |
| `cliphist-rofi-img` | Clipboard history with image previews (in `scripts/`) |
| `screenshot-menu.sh` | Screenshot type selection menu |

The active theme is set in `main.rasi` (currently `rounded-blue-dark`).

## Zsh

Framework-free modular config in `zsh/.config/zsh/`:

| File | Purpose |
|------|---------|
| `aliases.zsh` | `eza` (ls), `bat` (cat), `paru`, `pomo` |
| `aliases-omarchy.zsh` | Omarchy imports: eza extras, fzf finder (`ff`), git, AI/dev aliases |
| `completion.zsh` | `compinit` with caching |
| `exports.zsh` | PATH, `EDITOR`, `SDL_VIDEODRIVER`, bat-powered man pages |
| `functions.zsh` | `mkcd`, auto-`ls` on dir change |
| `functions-omarchy.zsh` | Omarchy ports: git worktrees, SSH tunnels, rsync watchers, tmux layouts |
| `keybindings.zsh` | Emacs mode, word movement, history search |
| `options.zsh` | History (10k lines, share, dedup) |
| `plugins.zsh` | Starship, zoxide, fzf, mise, autosuggestions, syntax highlighting, history-substring-search |

**Plugin integrations (guarded — only load if installed):**
- Starship prompt
- zoxide (smart `cd`)
- fzf (Ctrl-R history, Ctrl-T files)
- mise (dev runtimes: node, python, rust, etc. — replaces fnm)
- zsh-autosuggestions
- zsh-syntax-highlighting
- zsh-history-substring-search (arrow keys match typed prefix)

## Kitty

Terminal emulator config (`kitty/.config/kitty/kitty.conf`):
- Font: FiraCode Nerd Font (via `BEGIN_KITTY_FONTS` block)
- Wayland native, GPU accelerated
- Shell integration enabled (cursor shape at prompt, command output tracking)
- Scrollback pager: `less`
- URL handling with Ctrl+Click
- Extensive performance, mouse, and visual tuning (most settings commented as reference)
- Noctalia theme available at `~/.config/kitty/themes/noctalia.conf`

## Neovim (LazyVim)

`nvim/.config/nvim/` — LazyVim-based setup:
- `init.lua` → bootstraps `config.lazy`
- `lua/config/` — options, keymaps, autocmds, lazy.nvim setup
- `lua/plugins/` — plugin specifications
- `stylua.toml` — formatter config

## Starship

Minimal config (`starship/.config/starship.toml`):
- `scan_timeout = 2000`
- `command_timeout = 2000`
- Theme/palette driven by Noctalia's Material 3 theming

## MPV

`mpv/.config/mpv/mpv.conf`:
- Wayland native (`gpu-context=wayland`)
- High-quality profile (`gpu-hq`)
- `keep-open=yes`, `autofit=70%`
- `save-position-on-quit=yes` (resume movies)

## Zathura

`zathura/.config/zathura/zathurarc`:
- `selection-clipboard clipboard` (copy to system clipboard)

## Git

Global config (`git/.gitconfig`):
- User: Pamod Malith / dev.pamodmalith@gmail.com
- Default branch: `main`
- Editor: `nvim`
- Global excludes: `~/.gitignore_global`
- `push.autoSetupRemote = true`
- `pull.rebase = false`

## Wlogout

Power menu (`wlogout/.config/wlogout/`):
- `layout` — 6 buttons: Lock, Hibernate, Logout, Shutdown, Suspend, Reboot
- `style.css` — custom styling
- Keybinds: `l`/`h`/`e`/`s`/`u`/`r`

## UWSM

Session environment (`uwsm/.config/uwsm/env`):
- Browser: firefox
- TERM: xterm-kitty
- Qt/GTK: Wayland native with xcb fallback, qt6ct theming
- Cursor: Bibata-Modern-Ice (24px)
- Input method: xim (enforces XCompose across GTK/Qt)
- XCOMPOSEFILE: `~/.XCompose`
- NVIDIA env vars (commented)

## XCompose

Custom compose sequences (`.XCompose`):
- `<Multi_key> <g> <g>` → λ
- `<Multi_key> <less> <three>` → ❤️
- `<Multi_key> <minus> <minus> <greater>` → ⟶
- `<Multi_key> <asciitilde> <equal>` → ≈
- Personal info shortcuts: name, student ID, phone, emails

## XFCE4 Helpers

`xfce4/.config/xfce4/helpers.rc`:
- `TerminalEmulator=kitty` (for XFCE apps that launch terminals)

## Scripts

System utilities in `scripts/.local/bin/`:

| Script | Purpose |
|--------|---------|
| `update` | `pacman -Syu` + `paru -Sua` + orphan check (with network test) |
| `cleanup` | `paccache -r`, journal vacuum (2 weeks), orphan check, `~/.cache/thumbnails` |
| `extract` | Universal extractor: tar.bz2, tar.gz, tar.xz, tar, zip, 7z, rar, gz, bz2, xz |

## OpenCode

AI coding assistant config (`opencode/.config/opencode/opencode.jsonc`)

## Setup

`setup/setup_zsh.sh` — One-shot zsh stack installer:
1. Installs tools via pacman (zsh, starship, zoxide, fzf, eza, bat, fd, gum, inotify-tools, stow, mise, plugins)
2. Stows `zsh` package (backs up existing files)
3. Verifies config parses
4. Sets zsh as default shell

## CLI Tool Replacements

| Tool | Replaces |
|------|----------|
| `eza` | `ls` |
| `bat` | `cat` |
| `fd` | `find` |
| `rg` | `grep` |
| `jq` | JSON processor |
| `fzf` | Fuzzy finder |
| `zoxide` | `cd` |
| `mise` | `fnm` / `nvm` / `pyenv` / `rbenv` |
| `gum` | Shell script UI (input, confirm, spin, table) |
| `paru` | `yay` (AUR helper) |

## License

Private config — feel free to borrow ideas.