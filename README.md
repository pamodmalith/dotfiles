# dotfiles

Personal dotfiles for a **CachyOS** desktop built around **[Umbriel](https://docs.noctalia.dev/umbriel/)** and **[Noctalia](https://noctalia.dev/)**, managed with GNU Stow.

![Desktop screenshot showing Umbriel and Noctalia](docs/screenshots/screenshot_20261227_084157.png)

## Components

| Component | Choice | Config |
| --- | --- | --- |
| OS | [CachyOS](https://cachyos.org/) (Arch-based) | — |
| Compositor | [Umbriel](https://docs.noctalia.dev/umbriel/) | [`umbriel/.config/umbriel/`](umbriel/.config/umbriel/) |
| Desktop Shell | [Noctalia](https://noctalia.dev/) (bar, dock, launcher, notifications, lock & idle) | Configured separately |
| Terminal | Kitty (`FiraCode Nerd Font Mono`) | [`kitty/.config/kitty/kitty.conf`](kitty/.config/kitty/kitty.conf) |
| Shell | Zsh (framework-free, modular) | [`zsh/`](zsh/) |
| Prompt | Starship | [`starship/.config/starship.toml`](starship/.config/starship.toml) |
| Editor | Neovim (LazyVim) | [`nvim/.config/nvim/`](nvim/.config/nvim/) |
| File Manager | Luciole + Thunar | [`umbriel/.config/umbriel/modules/window-rules.toml`](umbriel/.config/umbriel/modules/window-rules.toml) |
| Browser | Firefox | — |
| PDF Viewer | Zathura | [`zathura/.config/zathura/zathurarc`](zathura/.config/zathura/zathurarc) |
| Video Player | mpv (Wayland, `gpu-hq`) | [`mpv/.config/mpv/mpv.conf`](mpv/.config/mpv/mpv.conf) |
| System Info | Fastfetch (`pokeget` sprite logo) | [`fastfetch/.config/fastfetch/config.jsonc`](fastfetch/.config/fastfetch/config.jsonc) |
| System Monitor | btop | — |
| Cursor | `Bibata-Modern-Ice` (24px) | [`umbriel/.config/umbriel/modules/input.toml`](umbriel/.config/umbriel/modules/input.toml) |
| Color Picker | `hyprpicker` | [`umbriel/.config/umbriel/modules/keybinds.toml`](umbriel/.config/umbriel/modules/keybinds.toml) |
| Compose Key | XCompose (`compose:ralt`) | [`xcompose/.XCompose`](xcompose/.XCompose) |
| AI Assistant | OpenCode | [`opencode/.config/opencode/opencode.jsonc`](opencode/.config/opencode/opencode.jsonc) |
| Git & Scripts | Git + utility scripts | [`git/`](git/), [`scripts/.local/bin/`](scripts/.local/bin/) |
| Backups | rclone + systemd user timer (optional) | [`rclone/`](rclone/) |

## Highlights

- **Modular Umbriel config**: 11 focused TOML modules covering horizontal scrolling layout (`33%`, `50%`, `67%` presets), blur and rounded corners, sloppy focus, multi-monitor outputs, dynamic workspaces, named scratchpads (`s`, `magic`), window and layer rules, and a top-left overview hot corner.
- **Separate shell config**: Noctalia handles the bar, dock, notifications, launcher, clipboard panel, screenshots, idle handling, lock screen, and theming. Its settings live outside this repository and are configured separately via its UI (`Mod+Z`).
- **Framework-free Zsh**: lightweight modular layout with guarded integrations for Starship, zoxide, fzf, mise, autosuggestions, syntax highlighting, and history substring search. Includes `eza`/`bat` aliases, shared timestamped history, and Omarchy-ported helpers.
- **Utility scripts**: executable helpers in [`scripts/.local/bin/`](scripts/.local/bin/) for system updates (`update`), cache and journal cleanup (`cleanup`), archive extraction (`extract`), and Spotify adblock config updates (`update-spotify-adblock`).

## Quick Start

Install the prerequisites:

```bash
sudo pacman -S --needed git curl base-devel stow paru
```

Clone the repository:

```bash
git clone https://github.com/pamodmalith/dotfiles ~/dotfiles
cd ~/dotfiles
```

Install the core packages:

```bash
sudo pacman -S --needed \
  umbriel noctalia luciole bibata-cursor-theme xorg-xhost qt6ct ddcutil swash \
  kitty firefox thunar neovim mpv zathura zathura-pdf-poppler btop \
  gnome-calculator gnome-text-editor hyprpicker opencode fastfetch \
  ttf-firacode-nerd zsh zsh-autosuggestions zsh-syntax-highlighting \
  zsh-history-substring-search starship zoxide fzf eza bat fd gum \
  inotify-tools parted exfatprogs mise ripgrep jq pacman-contrib \
  unzip 7zip unrar rclone pnpm uv
```

Back up any conflicting configs:

```bash
backup_dir="$HOME/.dotfiles-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$backup_dir"
for path in ~/.zshrc ~/.gitconfig ~/.gitignore_global ~/.config/zsh \
  ~/.config/umbriel ~/.config/fastfetch ~/.config/mpv/mpv.conf \
  ~/.config/nvim ~/.config/xfce4/helpers.rc ~/.config/zathura; do
  [ -e "$path" ] && [ ! -L "$path" ] && mv "$path" "$backup_dir/"
done
```

Stow the core packages:

```bash
mkdir -p ~/.config ~/.local/bin ~/.cache/zsh
stow umbriel zsh git nvim fastfetch mpv zathura xfce4 scripts
```

Before logging into Umbriel, update the hardcoded monitor names, `XCOMPOSEFILE` path, and Git identity. See the [full installation guide](docs/installation.md) for optional packages, customization details, post-install steps, and verification.

## Essential Keybinds

| Keybind | Action |
| --- | --- |
| `Mod+Return` | Open Kitty terminal |
| `Mod+Space` | Toggle Noctalia launcher |
| `Mod+W` | Open Firefox |
| `Mod+E` | Open Luciole file manager |
| `Mod` (tap) | Toggle workspace overview |
| `Mod+Q` | Close active window |
| `Mod+F` | Toggle fullscreen |
| `Mod+R` | Cycle column width (`33%`, `50%`, `67%`) |
| `Mod+1`–`9`, `0` | Switch to workspace 1–10 |
| `Mod+K` | Toggle Umbriel keybind cheatsheet |

See [docs/keybinds.md](docs/keybinds.md) for the complete list.

## Documentation

- [Installation Guide](docs/installation.md) — full package list, optional configs, hardcoded values, post-install steps, and verification
- [Keybinds Reference](docs/keybinds.md) — every binding from Umbriel's `keybinds.toml`
- [System Architecture](docs/architecture.md) — overview of the stack
- [CLI Tools](docs/cli-tools.md) — modern command-line replacements used in Zsh

Previous configs are kept for reference in [`archive/`](archive/).

## License

Licensed under the [MIT License](LICENSE).
