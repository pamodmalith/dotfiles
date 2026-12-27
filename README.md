# dotfiles

Personal dotfiles for a **CachyOS** desktop built around **[Umbriel](https://docs.noctalia.dev/umbriel/)** and **[Noctalia](https://noctalia.dev/)**, managed with GNU Stow.

> **Before reusing on another machine:** several files contain hardcoded machine-specific or personal values — `/home/pamod` paths, monitor names (`eDP-1`, `HDMI-A-1`), external drive paths (`/mnt/data_drive`), git/pnpm author info, and personal compose sequences in `.XCompose`. Update these after cloning. See [Hardcoded Values to Customize](#6-hardcoded-values-to-customize).

## Components

| Component | Choice | Config |
| --- | --- | --- |
| OS | [CachyOS](https://cachyos.org/) (Arch-based) | — |
| Compositor | [Umbriel](https://docs.noctalia.dev/umbriel/) (horizontal scrolling) | [`umbriel/.config/umbriel/`](umbriel/.config/umbriel/) |
| Shell & Bar | Noctalia (top bar + auto-hiding dock) | `~/.local/state/noctalia/settings.toml` (not stowed) |
| Notifications | Noctalia (built-in center & popups) | `~/.local/state/noctalia/settings.toml` |
| Lock & Idle | Noctalia idle service & lockscreen widgets | `~/.local/state/noctalia/settings.toml` |
| Launcher & Clipboard | Noctalia launcher (`/emo` for emoji) & clipboard panel | [`umbriel/.config/umbriel/modules/keybinds.toml`](umbriel/.config/umbriel/modules/keybinds.toml) |
| Terminal | Kitty (`FiraCode Nerd Font`) | [`kitty/.config/kitty/kitty.conf`](kitty/.config/kitty/kitty.conf) |
| Shell | Zsh (framework-free, modular) | [`zsh/`](zsh/) |
| Prompt | Starship | [`starship/.config/starship.toml`](starship/.config/starship.toml) |
| Editor | Neovim (LazyVim) + VS Code (optional) | [`nvim/.config/nvim/`](nvim/.config/nvim/) |
| File Manager | Luciole (primary, `Mod+E`) + Thunar | [`umbriel/.config/umbriel/modules/keybinds.toml`](umbriel/.config/umbriel/modules/keybinds.toml) |
| Browser | Firefox | — |
| PDF Viewer | Zathura | [`zathura/.config/zathura/zathurarc`](zathura/.config/zathura/zathurarc) |
| Video Player | mpv (Wayland, `gpu-hq`) | [`mpv/.config/mpv/mpv.conf`](mpv/.config/mpv/mpv.conf) |
| System Info | Fastfetch (`pokeget` sprite logo) | [`fastfetch/.config/fastfetch/config.jsonc`](fastfetch/.config/fastfetch/config.jsonc) |
| System Monitor | btop (`Ctrl+Shift+Escape`) | — |
| Theming | Noctalia wallpaper-based palette + templates | `~/.local/state/noctalia/settings.toml` |
| Cursor | `Bibata-Modern-Ice` (24px) | [`umbriel/.config/umbriel/modules/input.toml`](umbriel/.config/umbriel/modules/input.toml) |
| Color Picker | `hyprpicker` (`Mod+P`) | [`umbriel/.config/umbriel/modules/keybinds.toml`](umbriel/.config/umbriel/modules/keybinds.toml) |
| Screenshots | Noctalia built-in region/fullscreen capture | [`umbriel/.config/umbriel/modules/keybinds.toml`](umbriel/.config/umbriel/modules/keybinds.toml) |
| Compose Key | XCompose (`compose:ralt` via `xim`) | [`xcompose/.XCompose`](xcompose/.XCompose) |
| AI Assistant | OpenCode | [`opencode/.config/opencode/opencode.jsonc`](opencode/.config/opencode/opencode.jsonc) |
| Git & Node | Git + pnpm + mise | [`git/`](git/), [`pnpm/.config/pnpm/config.yaml`](pnpm/.config/pnpm/config.yaml) |
| Backups | rclone + systemd user timer *(optional; not enabled on this machine)* | [`rclone/`](rclone/) |

## Screenshots

<!-- Add screenshots to the repo (e.g. under assets/) and embed them here:
![Desktop](assets/desktop.png)
![Overview](assets/overview.png)
-->

*No screenshots are currently committed to this repository.*

## Highlights

### Umbriel

Modular TOML configuration rooted at [`umbriel/.config/umbriel/config.toml`](umbriel/.config/umbriel/config.toml), which includes 11 modules under [`umbriel/.config/umbriel/modules/`](umbriel/.config/umbriel/modules/) plus an optional Noctalia-generated `noctalia.toml` color palette:

- **Scrolling layout** (`layout.toml`): horizontal scrolling with `gap = 8`, `default_extent_fraction = 0.5`, extent presets `[0.333, 0.5, 0.667]`, and `new_tab_position = "after_active"`.
- **Outputs** (`outputs.toml`): `eDP-1` (`1920x1080@60` at `[0, 0]`) and `HDMI-A-1` (`1920x1080@60` at `[1920, 0]`, `vrr = "fullscreen"`), both using dynamic workspaces with `min_workspaces = 5`.
- **Autostart & environment** (`general.toml`): starts `noctalia` and runs `xhost +SI:localuser:root`; enables XWayland native resolution and XSettings; attaches modal dialogs; sets `BROWSER`, `QT_QPA_PLATFORM`, `QT_QPA_PLATFORMTHEME`, `ELECTRON_OZONE_PLATFORM_HINT`, `GTK_IM_MODULE`, `QT_IM_MODULE`, and `XCOMPOSEFILE`; handles laptop lid close/open events for `eDP-1`.
- **Appearance** (`appearance.toml`): `prefer_no_csd = true`, 2px borders, 10px corner radius, `opaque_fullscreen = true`, and optimized 4-pass blur (`radius = 5`). Colors are overridden by `~/.config/umbriel/noctalia.toml` when present.
- **Input** (`input.toml`): flat acceleration for mouse and touchpad, natural scroll and tap-to-click, `compose:ralt`, NumLock toggle, `Bibata-Modern-Ice` 24px cursor, sloppy focus without hover-raise, and `middle_click_paste = false`.
- **Overview & hot corner** (`hot-corners.toml`): tapping standalone `Mod` toggles the overview; the top-left hot corner opens it after `500ms`.
- **Window & layer rules** (`window-rules.toml`, `layer-rules.toml`): wallpaper blur on windows and Noctalia layers (with live unoptimized blur for notifications, dock, panels, and OSDs), PiP pinned bottom-right, games/Steam routed to `HDMI-A-1` with pointer confinement, Discord/Vesktop and `.exe`/launcher windows routed to `eDP-1`, and floating rules for dialogs, Thunar operations, Luciole, mpv, Zathura, pavucontrol, qView, Ark, Swash, AB Download Manager, Zoom, and Obsidian secondary windows.
- **Named scratchpads** (`workspaces.toml`): `s` and `magic`.
- **Effects** (`effects.toml`): commented reference template for bundled border/cursor/audio-reactive presets (none enabled).

### Noctalia

Noctalia's active configuration is stored outside this repo at `~/.local/state/noctalia/settings.toml` (not stowed). Current setup snapshot:

- **Top bar**:
  - Start: `workspaces` (`minimal`), `ocr` (`fel/ocr`), `wallhaven` (`noctalia/wallhaven`), `widget` (`adam-gassem/pomodoro-heatmap`), `bar` (`noctalia/umbriel-companion`)
  - Center: `cat` (`dotnetrob/cat`), `clock`, `taskbar` (`only_active_workspace = true`)
  - End: `media`, `tray` (capsule), `notifications`, `clipboard`, `network` (peek on hover), `bluetooth`, `volume`, `brightness` (`ddcutil` enabled), `battery` (`hide_when_full`), `caffeine`, `session`
- **Dock**: enabled, `active_monitor_only = true`, `smart_auto_hide = true`, `icon_size = 35`, pinned `dev.noctalia.luciole`, `firefox`, and `kitty`.
- **Idle & lockscreen**: locks after `180s` (3m), turns screen off after `240s` (4m), locks and suspends after `900s` (15m). Separate `login_box` widgets are configured for `eDP-1` (regular, with weather and unlock hint) and `HDMI-A-1` (compact).
- **Theming**: wallpaper-driven (`source = "wallpaper"`, `wallpaper_scheme = "soft"`, `pure_black_dark = true`) with built-in templates for `foot`, `gtk3`, `gtk4`, `kcolorscheme`, `kitty`, `luciole`, `qt`, and `umbriel`, plus community template `vscode`.
- **Shell features**: built-in polkit agent, screen time tracking, translucent glass panels, `umbriel_audio_provider_enabled = true`, and disabled shell animations.
- **Enabled plugins**: `kjvdven/case-convert`, `dotnetrob/cat`, `fel/ocr`, `noctalia/wallhaven`, `yuuto/arch-updater`, `thepunkoff/pomodoro`, `adam-gassem/pomodoro-heatmap`, `noctalia/umbriel-companion`, `noctalia/bongocat`, and `noctalia/wallpaper_depth`.

### Zsh

Framework-free, modular config split across [`zsh/.zshrc`](zsh/.zshrc) and [`zsh/.config/zsh/`](zsh/.config/zsh/):

- **Load order**: `exports` -> `aliases` + `aliases-omarchy` -> `functions` + `functions-omarchy` -> `completion` -> `plugins` -> `keybindings` -> `options`.
- **Guarded integrations** (`plugins.zsh`): Starship, zoxide, fzf (`Ctrl-R`, `Ctrl-T`), mise, `zsh-autosuggestions`, `zsh-syntax-highlighting`, and `zsh-history-substring-search`. Every integration is skipped cleanly if its tool isn't installed.
- **Also initialized in `.zshrc`**: `uv generate-shell-completion zsh` when `uv` is installed, plus optional `~/.secrets` sourcing (see note below).
- **Aliases & helpers**: `eza` (`ls`, `ll`, `la`, `lsa`, `lt`, `lta`), `bat` (`cat` + `MANPAGER`), `paru` (`s`, `i`), `fzf` finder (`ff` with kitty image preview, `eff`, `sff`), zoxide-backed `cd` (`zd`), `mkcd` + auto-`ls` `chpwd` hook, `open`, `n` (`nvim`), git shortcuts (`g`, `gcm`, `gcam`, `gcad`), and Omarchy-ported helpers (`compress`/`decompress`, worktrees `ga`/`gd`, SSH port forwards `fip`/`dip`/`lip`, rsync watchers `rsw`/`lsw`/`dsw`, reconnecting `ssh` wrapper, `format-drive`, and tmux layouts `tdl`/`tds`/`tdlm`/`tsl`).
- **History & completion**: 10,000-line shared, deduplicated, timestamped history; cached `compinit` with case-insensitive menu selection; Emacs keybindings with word movement and prefix history search.

> **Known typo in [`zsh/.zshrc`](zsh/.zshrc):** line 36 reads `source ~/.secretseval` instead of `source ~/.secrets`. Fix it locally if you use a `~/.secrets` file.

### Scripts

Executable utilities in [`scripts/.local/bin/`](scripts/.local/bin/) (symlinked to `~/.local/bin/` when stowed):

| Script | Purpose |
| --- | --- |
| [`update`](scripts/.local/bin/update) | Checks connectivity (`archlinux.org`), runs `sudo pacman -Syu`, runs `paru -Sua` if installed, and lists orphan packages without removing them. |
| [`cleanup`](scripts/.local/bin/cleanup) | Runs `sudo paccache -r` (if `pacman-contrib` is installed), vacuums systemd journal to 2 weeks, lists orphan packages, and clears `~/.cache/thumbnails/*`. |
| [`extract`](scripts/.local/bin/extract) | Extracts `.tar.bz2`/`.tbz2`, `.tar.gz`/`.tgz`, `.tar.xz`/`.txz`, `.tar`, `.zip`, `.7z`, `.rar`, `.gz`, `.bz2`, and `.xz` archives. |
| [`update-spotify-adblock`](scripts/.local/bin/update-spotify-adblock) | Fetches upstream `abba23/spotify-adblock` `config.toml` into `/etc/spotify-adblock/config.toml` (only runs if that directory exists). |

## Directory Structure

```text
dotfiles/
├── .gitignore                  # Ignores ~/.secrets
├── .luarc.json                 # Legacy LuaLS stub path (/usr/share/hypr/stubs)
├── .vscode/
│   └── settings.json           # Legacy workspace Lua stub & cSpell words
├── LICENSE                     # MIT License
├── README.md
├── archive/                    # Retired configs
│   ├── hypr/                   # Hyprland (Lua modules, hypridle, hyprlock, scripts)
│   ├── swaync/                 # SwayNC notification daemon
│   └── waybar/                 # Waybar status bar
├── docs/                       # Notes (architecture.md, cli-tools.md, umbriel-migration.md; partly outdated)
├── fastfetch/
│   └── .config/fastfetch/config.jsonc
├── git/
│   ├── .gitconfig
│   ├── .gitignore_global
│   └── README.md
├── kitty/
│   └── .config/kitty/kitty.conf
├── mpv/
│   └── .config/mpv/mpv.conf
├── nvim/
│   └── .config/nvim/           # LazyVim starter config (init.lua, lua/, lazy-lock.json, stylua.toml)
├── opencode/
│   └── .config/opencode/opencode.jsonc
├── pnpm/
│   └── .config/pnpm/config.yaml
├── rclone/                     # Optional Google Drive backup (not currently active)
│   ├── .config/rclone/filters.txt
│   ├── .config/systemd/user/rclone-backup.{service,timer}
│   ├── .local/bin/rclone-backup.sh
│   └── README.md
├── rofi/                       # Unused (still outside archive/)
├── scripts/
│   ├── .local/bin/{cleanup,extract,update,update-spotify-adblock}
│   └── README.md
├── setup/
│   └── setup_zsh.sh            # Zsh-only installer & stow helper (not a full dotfiles installer)
├── starship/
│   └── .config/starship.toml
├── umbriel/
│   └── .config/umbriel/
│       ├── config.toml
│       └── modules/            # appearance, effects, general, hot-corners, input,
│                               # keybinds, layout, outputs, window-rules, workspaces, layer-rules
├── uwsm/
│   └── .config/uwsm/env        # Legacy/reference session env (Umbriel sets [environment] directly)
├── wayle/                      # Unused (still outside archive/)
├── wlogout/                    # Unused (still outside archive/)
├── xcompose/
│   └── .XCompose               # Personal compose sequences (review/replace before stowing)
├── xfce4/
│   └── .config/xfce4/helpers.rc
├── zathura/
│   └── .config/zathura/zathurarc
└── zsh/
    ├── .zshrc
    ├── .config/zsh/            # aliases, aliases-omarchy, completion, exports,
    │                           # functions, functions-omarchy, keybindings, options, plugins
    └── README.md
```

## Install Guide (Fresh CachyOS / Arch)

### 1. Prerequisites

Install base tools from the official repositories:

```bash
sudo pacman -S --needed git curl base-devel stow
```

`paru` is available directly from the CachyOS repository (`sudo pacman -S --needed paru`). On plain Arch Linux, build `paru` from the AUR if you want an AUR helper.

### 2. Packages

Every package below was verified against this machine's CachyOS/Arch sync databases (`pacman -Si`) or the AUR (`paru -Si`).

**Official repositories (`core`, `extra`, `cachyos`, `cachyos-v4`, `cachyos-extra-v4`):**

```bash
# Desktop, compositor, shell & apps
sudo pacman -S --needed \
  umbriel noctalia luciole bibata-cursor-theme xorg-xhost qt6ct ddcutil swash \
  kitty firefox thunar neovim mpv zathura zathura-pdf-poppler \
  btop gnome-calculator gnome-text-editor hyprpicker opencode fastfetch \
  ttf-firacode-nerd

# Zsh stack & CLI tools (same list installed by setup/setup_zsh.sh)
sudo pacman -S --needed \
  zsh zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search \
  starship zoxide fzf eza bat fd gum inotify-tools stow \
  parted exfatprogs mise

# Extras referenced by scripts, aliases, or configs
sudo pacman -S --needed \
  ripgrep jq pacman-contrib unzip 7zip unrar rclone pnpm uv
```

**Optional packages:**
- Official repos: `tmux` (for `t`, `tdl`, `tds`, `tdlm`, `tsl` in `zsh`), `yazi`, `uwsm`.
- AUR: `pokeget` (or `pokeget-git`) — required for the Fastfetch sprite logo; `visual-studio-code-bin` — if using VS Code with Noctalia's `vscode` theme template.

```bash
paru -S --needed pokeget visual-studio-code-bin
```

> **Note:** `umbriel`, `noctalia`, `luciole`, `bibata-cursor-theme`, `swash`, and `paru` are in the CachyOS repositories. On plain Arch Linux without CachyOS repos enabled, check upstream docs or the AUR for equivalents.

### 3. Clone the Repository

```bash
git clone https://github.com/pamodmalith/dotfiles ~/dotfiles
cd ~/dotfiles
```

### 4. Back Up Existing Configs

Move any conflicting plain files or directories aside before running `stow` so it can create symlinks cleanly:

```bash
backup_dir="$HOME/.dotfiles-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$backup_dir"

for path in \
  ~/.zshrc ~/.gitconfig ~/.gitignore_global ~/.XCompose \
  ~/.config/zsh ~/.config/umbriel ~/.config/fastfetch ~/.config/kitty \
  ~/.config/mpv/mpv.conf ~/.config/nvim ~/.config/opencode \
  ~/.config/pnpm ~/.config/starship.toml ~/.config/xfce4/helpers.rc \
  ~/.config/zathura ~/.config/rclone ~/.config/systemd/user/rclone-backup.service \
  ~/.config/systemd/user/rclone-backup.timer; do
  if [ -e "$path" ] && [ ! -L "$path" ]; then
    mv "$path" "$backup_dir/"
  fi
done
```

### 5. Stow Packages

Stow only the active packages you want from `~/dotfiles`:

```bash
cd ~/dotfiles
mkdir -p ~/.config ~/.local/bin ~/.cache/zsh

# Core setup
stow umbriel
stow zsh
stow git
stow nvim
stow fastfetch
stow mpv
stow zathura
stow pnpm
stow xfce4
stow scripts

# Optional / review before stowing
stow kitty      # On this machine, ~/.config/kitty/kitty.conf is kept unstowed so Noctalia can include themes/noctalia.conf
stow starship   # On this machine, ~/.config/starship.toml differs from the repo copy
stow opencode   # Expects OPENROUTER_API_KEY / NVIDIA_API_KEY in environment
stow xcompose   # Contains personal sequences — edit before stowing
stow rclone     # Only if you configure the Google Drive remote and update paths
```

Alternatively, `setup/setup_zsh.sh` automates **only the Zsh stack** (installs the Zsh/CLI packages via `pacman`, backs up and stows `zsh`, checks syntax with `zsh -n ~/.zshrc`, and runs `chsh -s /usr/bin/zsh`). It does **not** install or stow Umbriel, Noctalia, or any other package.

```bash
bash ~/dotfiles/setup/setup_zsh.sh
```

> **Note:** Noctalia's settings live at `~/.local/state/noctalia/settings.toml` and are **not** managed by this repo. Configure Noctalia via its settings UI (`Mod+Z`) after logging into Umbriel; enable the `umbriel` theme template so it generates `~/.config/umbriel/noctalia.toml`.

### 6. Hardcoded Values to Customize

Before or right after stowing, update these for your machine:

| File | What to change |
| --- | --- |
| [`umbriel/.config/umbriel/modules/general.toml`](umbriel/.config/umbriel/modules/general.toml) | `XCOMPOSEFILE = "/home/pamod/.XCompose"`, `lid_close` / `lid_open` output name (`eDP-1`) |
| [`umbriel/.config/umbriel/modules/outputs.toml`](umbriel/.config/umbriel/modules/outputs.toml) | Monitor names (`eDP-1`, `HDMI-A-1`), modes, positions, scale, VRR (run `umbriel outputs` to list yours) |
| [`umbriel/.config/umbriel/modules/window-rules.toml`](umbriel/.config/umbriel/modules/window-rules.toml) | `default_output` values referencing `eDP-1` and `HDMI-A-1` |
| [`git/.gitconfig`](git/.gitconfig) | `[user]` name and email |
| [`pnpm/.config/pnpm/config.yaml`](pnpm/.config/pnpm/config.yaml) | `initAuthorName` and `initAuthorEmail` |
| [`xcompose/.XCompose`](xcompose/.XCompose) | Remove/replace personal info sequences |
| [`rclone/.config/systemd/user/rclone-backup.service`](rclone/.config/systemd/user/rclone-backup.service) | `ExecStart=/home/pamod/.local/bin/rclone-backup.sh` |
| [`rclone/.local/bin/rclone-backup.sh`](rclone/.local/bin/rclone-backup.sh) | `REMOTE` and `SOURCES` directories |
| [`rclone/.config/rclone/filters.txt`](rclone/.config/rclone/filters.txt) | Personal folder names excluded from backup |
| Noctalia (`~/.local/state/noctalia/settings.toml`) | `avatar_path`, `download_dir`, `screenshot.directory`, `wallpaper.*`, calendar account, lockscreen output names |

### 7. Post-Install Steps

**Default shell:** (skip if you ran `setup/setup_zsh.sh`)

```bash
chsh -s /usr/bin/zsh
```

**Optional — rclone Google Drive backup timer:**

1. Configure a remote matching `REMOTE` in [`rclone/.local/bin/rclone-backup.sh`](rclone/.local/bin/rclone-backup.sh) (default: `gdrive`):
   ```bash
   rclone config
   ```
2. Edit `SOURCES`, `REMOTE`, `filters.txt`, and `ExecStart` in `rclone-backup.service`.
3. Enable and start the daily 20:00 user timer (with `Persistent=true` and `OnBootSec=10min`):
   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now rclone-backup.timer
   ```

See [`rclone/README.md`](rclone/README.md) for manual runs and log inspection.

### 8. Verify Everything Works

```bash
# Validate Umbriel config (run inside or outside Umbriel)
umbriel config validate

# Check Zsh syntax and active shell
zsh -n ~/.zshrc
echo "$SHELL"

# Check stow symlinks
ls -la ~/.zshrc ~/.gitconfig ~/.XCompose
ls -la ~/.config/umbriel ~/.config/zsh ~/.config/nvim ~/.local/bin

# Verify scripts are on PATH
command -v update cleanup extract

# If rclone timer was enabled
systemctl --user list-timers | grep rclone-backup
```

Log out and select **Umbriel** in your display manager. Noctalia launches automatically via `[general].autostart`.

## Keybinds

Taken from [`umbriel/.config/umbriel/modules/keybinds.toml`](umbriel/.config/umbriel/modules/keybinds.toml). Defining `[keybinds]` replaces Umbriel's built-in bind table. Press `Mod+K` anytime to toggle Umbriel's built-in cheatsheet.

### Applications

| Keybind | Action |
| --- | --- |
| `Mod+Return` | Launch `kitty` |
| `Mod+E` | Launch `luciole` |
| `Mod+W` | Launch `firefox` |
| `Mod+Shift+T` | Launch `gnome-text-editor --new-window` |
| `Mod+Shift+C` / `XF86Calculator` | Launch `gnome-calculator` |
| `Ctrl+Shift+Escape` | Launch `kitty -e btop` |

### Noctalia & Session

| Keybind | Action |
| --- | --- |
| `Mod` (tap) | Toggle workspace overview |
| `Mod+K` | Toggle Umbriel keybind cheatsheet |
| `Mod+Space` | Toggle launcher |
| `Mod+Period` | Toggle emoji picker (`launcher /emo`) |
| `Mod+V` | Toggle clipboard panel |
| `Mod+N` | Toggle notification center |
| `Mod+X` | Toggle control center |
| `Mod+Z` | Toggle Noctalia settings |
| `Mod+Shift+W` | Toggle wallpaper picker |
| `Mod+L` | Lock screen |
| `Mod+Alt+C` | Toggle session / power menu |
| `Mod+Tab` | Open Noctalia window switcher |
| `Alt+Tab` | Focus next window |

### Window Management & Layout

| Keybind | Action |
| --- | --- |
| `Mod+Q` / `Mod+Shift+Q` | Close / force kill active window |
| `Mod+T` | Toggle floating |
| `Mod+D` | Toggle maximize |
| `Mod+Ctrl+F` | Maximize to edges |
| `Mod+F` | Toggle fullscreen |
| `Mod+Shift+P` | Toggle pinned |
| `Mod+M` / `Mod+Shift+M` | Minimize / restore minimized |
| `Mod+Shift+Escape` | Toggle shortcuts inhibitor |
| `Mod+R` / `Mod+Shift+R` | Cycle column width forward / backward (`33%`, `50%`, `67%`) |
| `Mod+Left/Right/Up/Down` | Focus window or output in direction |
| `Mod+Shift+Left/Right/Up/Down` | Move window or output in direction |

### Workspaces & Scratchpads

| Keybind | Action |
| --- | --- |
| `Mod+1..9, 0` | Switch to workspace 1–10 |
| `Mod+Shift+1..9, 0` | Move active window to workspace 1–10 |
| `Mod+Shift+Alt+1..9, 0` | Move active window silently to workspace 1–10 |
| `Mod+Ctrl+Left/Right` or `Up/Down` | Previous / next workspace |
| `Mod+Shift+Ctrl+Left/Right` | Move window to previous / next workspace |
| `Mod+WheelUp/Down` | Focus left / right window |
| `Mod+Ctrl+WheelUp/Down` | Previous / next workspace |
| `Mod+Shift+Ctrl+WheelUp/Down` | Move window to previous / next workspace |
| `Mod+S` / `Mod+Shift+S` | Toggle / send window to scratchpad `s` |
| `Mod+A` / `Mod+Shift+A` | Toggle / send window to scratchpad `magic` |

### Hardware, Media & Utilities

| Keybind | Action |
| --- | --- |
| `XF86AudioRaiseVolume` / `LowerVolume` | Volume up / down (Noctalia, works when locked) |
| `XF86AudioMute` / `XF86AudioMicMute` | Toggle audio / mic mute (Noctalia, works when locked) |
| `XF86AudioPlay` / `Pause` / `Next` / `Prev` | Media controls (Noctalia, works when locked) |
| `XF86MonBrightnessUp` / `Down` | Brightness up / down (Noctalia, works when locked) |
| `Mod+P` | Color picker (`hyprpicker -a -n`) |
| `Print` | Region screenshot (Noctalia, works when locked) |
| `Mod+Print` | Fullscreen screenshot (Noctalia, works when locked) |

## Archived & Unused Configs

These configurations are kept for reference and are not part of the active setup:

- **Inside [`archive/`](archive/):**
  - [`archive/hypr/`](archive/hypr/) — former Hyprland compositor setup (Lua modules, `hypridle.conf`, `hyprlock.conf`, screenshot/battery scripts).
  - [`archive/waybar/`](archive/waybar/) — former Waybar status bar config.
  - [`archive/swaync/`](archive/swaync/) — former SwayNC notification daemon config.
- **Still at repo root (no longer used):**
  - [`rofi/`](rofi/) — replaced by Noctalia launcher and clipboard panel.
  - [`wayle/`](wayle/) — replaced by Noctalia shell.
  - [`wlogout/`](wlogout/) — replaced by Noctalia session panel.
  - [`uwsm/`](uwsm/) — kept as reference; Umbriel manages `[environment]` in `modules/general.toml`.

## License

This project is licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Pamod Malith.
