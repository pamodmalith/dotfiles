# Installation Guide

Complete setup guide for a fresh **CachyOS** (or Arch Linux) installation using GNU Stow.

## Prerequisites

Install the base tools from the official repositories:

```bash
sudo pacman -S --needed git curl base-devel stow
```

On CachyOS, `paru` is available from the official repositories:

```bash
sudo pacman -S --needed paru
```

On plain Arch Linux, build `paru` from the AUR if you want an AUR helper.

> **Note:** `umbriel`, `noctalia`, `luciole`, `bibata-cursor-theme`, `swash`, and `paru` are packaged in the CachyOS repositories. On plain Arch Linux without CachyOS repos enabled, consult each project's documentation or the AUR for equivalents.

## Packages

### Official Repositories

Install the desktop, compositor, shell, fonts, and applications:

```bash
sudo pacman -S --needed \
  umbriel noctalia luciole bibata-cursor-theme xorg-xhost qt6ct ddcutil swash \
  kitty firefox thunar neovim mpv zathura zathura-pdf-poppler \
  btop gnome-calculator gnome-text-editor hyprpicker opencode fastfetch \
  ttf-firacode-nerd
```

Install the Zsh stack and CLI tools (the same list installed by [`setup/setup_zsh.sh`](../setup/setup_zsh.sh)):

```bash
sudo pacman -S --needed \
  zsh zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search \
  starship zoxide fzf eza bat fd gum inotify-tools stow \
  parted exfatprogs mise atuin
```

Install extras referenced by scripts, aliases, and configs:

```bash
sudo pacman -S --needed \
  ripgrep jq pacman-contrib unzip 7zip unrar rclone pnpm uv
```

### Optional Packages

Install any optional tools you want:

```bash
# Official repositories
sudo pacman -S --needed tmux yazi

# AUR (pokeget provides the Fastfetch sprite logo; VS Code is optional)
paru -S --needed pokeget visual-studio-code-bin
```

- `tmux`: enables the `t`, `tdl`, `tds`, `tdlm`, and `tsl` helpers in Zsh.
- `yazi`: optional terminal file manager.
- `pokeget`: required for the sprite logo in Fastfetch's config.
- `visual-studio-code-bin`: optional secondary editor.

## Clone the Repository

```bash
git clone https://github.com/pamodmalith/dotfiles ~/dotfiles
cd ~/dotfiles
```

## Back Up Existing Configs

Move any conflicting plain files or directories out of the way before stowing so GNU Stow can create symlinks cleanly:

```bash
backup_dir="$HOME/.dotfiles-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$backup_dir"

for path in \
  ~/.zshrc ~/.gitconfig ~/.gitignore_global ~/.XCompose \
  ~/.config/zsh ~/.config/umbriel ~/.config/fastfetch ~/.config/kitty \
  ~/.config/mpv/mpv.conf ~/.config/nvim ~/.config/opencode \
  ~/.config/starship.toml ~/.config/xfce4/helpers.rc \
  ~/.config/zathura ~/.config/rclone \
  ~/.config/systemd/user/rclone-backup.service \
  ~/.config/systemd/user/rclone-backup.timer; do
  if [ -e "$path" ] && [ ! -L "$path" ]; then
    mv "$path" "$backup_dir/"
  fi
done
```

## Stow Packages

Ensure the target parent directories exist, then stow the core packages:

```bash
cd ~/dotfiles
mkdir -p ~/.config ~/.local/bin ~/.cache/zsh

# Core packages
stow umbriel zsh git nvim fastfetch mpv zathura xfce4 scripts
```

### Optional Packages

Review these before stowing:

```bash
stow kitty      # Includes themes/noctalia.conf (generated when Noctalia's kitty template is enabled)
stow starship   # Minimal Starship timeouts (scan_timeout / command_timeout)
stow opencode   # Reads OPENROUTER_API_KEY and NVIDIA_API_KEY from the environment
stow xcompose   # Includes ~/.config/xcompose/personal.compose (gitignored; create or remove the include)
stow rclone     # Only if you configure a remote and update backup paths
```

> **Note:** Noctalia's settings are not stored in this repository and are configured separately. Launch Noctalia inside Umbriel and open its settings UI with `Mod+Z`.

### Zsh-Only Helper Script

If you only want the Zsh configuration, [`setup/setup_zsh.sh`](../setup/setup_zsh.sh) installs the Zsh and CLI packages via `pacman`, backs up conflicting Zsh files, stows `zsh`, validates `~/.zshrc`, and sets Zsh as your login shell:

```bash
bash ~/dotfiles/setup/setup_zsh.sh
```

It does not install or stow Umbriel, Noctalia, or any other package.

## Hardcoded Values to Change

Update these values to match your system before or immediately after stowing:

| File | What to change |
| --- | --- |
| [`umbriel/.config/umbriel/modules/general.toml`](../umbriel/.config/umbriel/modules/general.toml) | `XCOMPOSEFILE` path (replace with your home directory) and `lid_close` / `lid_open` output name (`eDP-1`) |
| [`umbriel/.config/umbriel/modules/outputs.toml`](../umbriel/.config/umbriel/modules/outputs.toml) | Monitor names (`eDP-1`, `HDMI-A-1`), resolution/refresh modes, positions, scale, and VRR (`umbriel outputs` lists yours) |
| [`umbriel/.config/umbriel/modules/window-rules.toml`](../umbriel/.config/umbriel/modules/window-rules.toml) | `default_output` values referencing `eDP-1` and `HDMI-A-1` |
| [`git/.gitconfig`](../git/.gitconfig) | `[user]` `name` and `email` |
| [`xcompose/.XCompose`](../xcompose/.XCompose) | Create `~/.config/xcompose/personal.compose` with your own sequences or remove the `include` line |
| [`rclone/.config/systemd/user/rclone-backup.service`](../rclone/.config/systemd/user/rclone-backup.service) | `ExecStart` path (replace with your home directory) |
| [`rclone/.local/bin/rclone-backup.sh`](../rclone/.local/bin/rclone-backup.sh) | `REMOTE` destination and `SOURCES` directories |
| [`rclone/.config/rclone/filters.txt`](../rclone/.config/rclone/filters.txt) | Excluded folder names |

If you stow `opencode`, set `OPENROUTER_API_KEY` and/or `NVIDIA_API_KEY` in `~/.secrets` (sourced automatically by [`zsh/.zshrc`](../zsh/.zshrc) when present).

## Post-Install Steps

### Default Shell

Skip this step if you ran `setup/setup_zsh.sh`:

```bash
chsh -s /usr/bin/zsh
```

### Environment Secrets (Optional)

Create `~/.secrets` (ignored by Git) for API keys or other private environment variables:

```bash
touch ~/.secrets
chmod 600 ~/.secrets
```

### Noctalia Theme Integration (Optional)

Noctalia is configured separately outside this repository. After logging into Umbriel, open Noctalia settings (`Mod+Z`) and enable its `umbriel` theme template if you want it to generate `~/.config/umbriel/noctalia.toml`, which [`umbriel/.config/umbriel/config.toml`](../umbriel/.config/umbriel/config.toml) includes as an optional file. If you also stowed `kitty`, enable Noctalia's `kitty` template so `themes/noctalia.conf` exists.

### rclone Backup Timer (Optional)

1. Configure a remote matching `REMOTE` in [`rclone/.local/bin/rclone-backup.sh`](../rclone/.local/bin/rclone-backup.sh) (default: `gdrive`):

   ```bash
   rclone config
   ```

2. Update `ExecStart`, `REMOTE`, `SOURCES`, and `filters.txt` as listed above.
3. Reload systemd user units and enable the daily 20:00 timer (`Persistent=true`, `OnBootSec=10min`):

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now rclone-backup.timer
   ```

See [`rclone/README.md`](../rclone/README.md) for manual runs and log inspection.

## Verification

Run these checks to confirm everything is linked and valid:

```bash
# Validate Umbriel configuration
umbriel config validate

# Check Zsh syntax and active login shell
zsh -n ~/.zshrc
echo "$SHELL"

# Confirm Stow symlinks exist
ls -la ~/.zshrc ~/.gitconfig ~/.config/umbriel ~/.config/zsh ~/.config/nvim ~/.local/bin

# Confirm utility scripts are on PATH
command -v update cleanup extract

# If you enabled the optional rclone timer
systemctl --user list-timers | grep rclone-backup
```

Log out and select **Umbriel** in your display manager. Noctalia launches automatically from `[general].autostart` in [`umbriel/.config/umbriel/modules/general.toml`](../umbriel/.config/umbriel/modules/general.toml).
