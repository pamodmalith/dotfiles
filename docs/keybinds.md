# Keybinds Reference

Every binding defined in [`umbriel/.config/umbriel/modules/keybinds.toml`](../umbriel/.config/umbriel/modules/keybinds.toml). Defining `[keybinds]` replaces Umbriel's built-in bind table. Press `Mod+K` at any time to toggle Umbriel's built-in cheatsheet.

## Launchers

| Keybind | Action | Options |
| --- | --- | --- |
| `Mod+Return` | `spawn kitty` | `repeat = false` |
| `Mod+E` | `spawn luciole` | `repeat = false` |
| `Mod+Shift+T` | `spawn gnome-text-editor --new-window` | `repeat = false` |
| `XF86Calculator` | `spawn gnome-calculator` | `repeat = false` |
| `Mod+Shift+C` | `spawn gnome-calculator` | `repeat = false` |
| `Mod+W` | `spawn firefox` | `repeat = false` |
| `Ctrl+Shift+Escape` | `spawn kitty -e btop` | `repeat = false` |

## Keybind Cheatsheet

| Keybind | Action |
| --- | --- |
| `Mod+K` | `spawn umbriel msg cheatsheet-toggle` |

## Noctalia Shell Controls

| Keybind | Action | Options |
| --- | --- | --- |
| `Mod+Z` | `spawn noctalia msg settings-toggle` | — |
| `Mod+X` | `spawn noctalia msg panel-toggle control-center` | — |
| `Mod+Space` | `spawn noctalia msg panel-toggle launcher` | — |
| `Mod+Period` | `spawn noctalia msg panel-toggle launcher /emo` | — |
| `Mod+L` | `spawn noctalia msg session lock` | — |
| `Mod+Alt+C` | `spawn noctalia msg panel-toggle session` | `repeat = false` |
| `Mod+Shift+W` | `spawn noctalia msg panel-toggle wallpaper` | — |
| `Mod+V` | `spawn noctalia msg panel-toggle clipboard` | — |
| `Mod+N` | `spawn noctalia msg panel-toggle control-center notifications` | — |
| `Mod+Tab` | `spawn noctalia msg window-switcher` | — |
| `Alt+Tab` | `window-focus-next` | — |

## Window Management

| Keybind | Action | Options |
| --- | --- | --- |
| `Mod+Q` | `window-close` | `repeat = false` |
| `Mod+Shift+Q` | `window-kill` | `repeat = false` |
| `Mod+Shift+Escape` | `shortcuts-inhibit-toggle` | `allow_when_inhibited = true`, `repeat = false` |
| `Mod+T` | `window-toggle-floating` | `repeat = false` |
| `Mod+D` | `window-toggle-maximize` | `repeat = false` |
| `Mod+Ctrl+F` | `window-toggle-maximize-to-edges` | `repeat = false` |
| `Mod+F` | `window-toggle-fullscreen` | `repeat = false` |
| `Mod+Shift+P` | `window-toggle-pinned` | `repeat = false` |
| `Mod+M` | `window-minimize` | `repeat = false` |
| `Mod+Shift+M` | `window-restore-minimized` | `repeat = false` |

## Change Focus

| Keybind | Action |
| --- | --- |
| `Mod+Left` | `window-focus-or-output-left` |
| `Mod+Right` | `window-focus-or-output-right` |
| `Mod+Up` | `window-focus-or-output-up` |
| `Mod+Down` | `window-focus-or-output-down` |

## Move Active Window & Column

| Keybind | Action |
| --- | --- |
| `Mod+Shift+Left` | `window-move-or-output-left` |
| `Mod+Shift+Right` | `window-move-or-output-right` |
| `Mod+Shift+Up` | `window-move-or-output-up` |
| `Mod+Shift+Down` | `window-move-or-output-down` |

## Scrolling Layout & Overview

| Keybind | Action | Options |
| --- | --- | --- |
| `Mod+R` | `window-cycle-primary-extent` | — |
| `Mod+Shift+R` | `window-cycle-primary-extent-back` | — |
| `Mod` | `overview-toggle` | `repeat = false` |

## Workspaces 1–10

### Switch to Workspace

| Keybind | Action |
| --- | --- |
| `Mod+1` | `workspace-switch --index 1` |
| `Mod+2` | `workspace-switch --index 2` |
| `Mod+3` | `workspace-switch --index 3` |
| `Mod+4` | `workspace-switch --index 4` |
| `Mod+5` | `workspace-switch --index 5` |
| `Mod+6` | `workspace-switch --index 6` |
| `Mod+7` | `workspace-switch --index 7` |
| `Mod+8` | `workspace-switch --index 8` |
| `Mod+9` | `workspace-switch --index 9` |
| `Mod+0` | `workspace-switch --index 10` |

### Move Active Window to Workspace

| Keybind | Action |
| --- | --- |
| `Mod+Shift+1` | `window-move-to-workspace --index 1` |
| `Mod+Shift+2` | `window-move-to-workspace --index 2` |
| `Mod+Shift+3` | `window-move-to-workspace --index 3` |
| `Mod+Shift+4` | `window-move-to-workspace --index 4` |
| `Mod+Shift+5` | `window-move-to-workspace --index 5` |
| `Mod+Shift+6` | `window-move-to-workspace --index 6` |
| `Mod+Shift+7` | `window-move-to-workspace --index 7` |
| `Mod+Shift+8` | `window-move-to-workspace --index 8` |
| `Mod+Shift+9` | `window-move-to-workspace --index 9` |
| `Mod+Shift+0` | `window-move-to-workspace --index 10` |

### Move Active Window Silently to Workspace

| Keybind | Action |
| --- | --- |
| `Mod+Shift+Alt+1` | `window-move-to-workspace-silent --index 1` |
| `Mod+Shift+Alt+2` | `window-move-to-workspace-silent --index 2` |
| `Mod+Shift+Alt+3` | `window-move-to-workspace-silent --index 3` |
| `Mod+Shift+Alt+4` | `window-move-to-workspace-silent --index 4` |
| `Mod+Shift+Alt+5` | `window-move-to-workspace-silent --index 5` |
| `Mod+Shift+Alt+6` | `window-move-to-workspace-silent --index 6` |
| `Mod+Shift+Alt+7` | `window-move-to-workspace-silent --index 7` |
| `Mod+Shift+Alt+8` | `window-move-to-workspace-silent --index 8` |
| `Mod+Shift+Alt+9` | `window-move-to-workspace-silent --index 9` |
| `Mod+Shift+Alt+0` | `window-move-to-workspace-silent --index 10` |

## Workspace Step Navigation

| Keybind | Action | Options |
| --- | --- | --- |
| `Mod+Ctrl+Right` | `workspace-next` | — |
| `Mod+Ctrl+Left` | `workspace-previous` | — |
| `Mod+Ctrl+Down` | `workspace-next` | — |
| `Mod+Ctrl+Up` | `workspace-previous` | — |
| `Mod+WheelDown` | `window-focus-right` | `cooldown_ms = 150` |
| `Mod+WheelUp` | `window-focus-left` | `cooldown_ms = 150` |
| `Mod+Ctrl+WheelDown` | `workspace-next` | `cooldown_ms = 150` |
| `Mod+Ctrl+WheelUp` | `workspace-previous` | `cooldown_ms = 150` |

## Move Active Window to Adjacent Workspace

| Keybind | Action | Options |
| --- | --- | --- |
| `Mod+Shift+Ctrl+Right` | `window-move-to-workspace-next` | — |
| `Mod+Shift+Ctrl+Left` | `window-move-to-workspace-previous` | — |
| `Mod+Shift+Ctrl+WheelDown` | `window-move-to-workspace-next` | `cooldown_ms = 150` |
| `Mod+Shift+Ctrl+WheelUp` | `window-move-to-workspace-previous` | `cooldown_ms = 150` |

## Special Workspaces (Scratchpads)

| Keybind | Action | Options |
| --- | --- | --- |
| `Mod+S` | `scratchpad-toggle s` | — |
| `Mod+Shift+S` | `window-move-to-scratchpad s` | `repeat = false` |
| `Mod+A` | `scratchpad-toggle magic` | — |
| `Mod+Shift+A` | `window-move-to-scratchpad magic` | `repeat = false` |

## Hardware Controls

| Keybind | Action | Options |
| --- | --- | --- |
| `XF86AudioRaiseVolume` | `spawn noctalia msg volume-up` | `allow_when_locked = true` |
| `XF86AudioLowerVolume` | `spawn noctalia msg volume-down` | `allow_when_locked = true` |
| `XF86AudioMute` | `spawn noctalia msg volume-mute` | `allow_when_locked = true`, `repeat = false` |
| `XF86AudioMicMute` | `spawn noctalia msg mic-mute` | `allow_when_locked = true`, `repeat = false` |
| `XF86AudioPlay` | `spawn noctalia msg media toggle` | `allow_when_locked = true`, `repeat = false` |
| `XF86AudioPause` | `spawn noctalia msg media toggle` | `allow_when_locked = true`, `repeat = false` |
| `XF86AudioNext` | `spawn noctalia msg media next` | `allow_when_locked = true` |
| `XF86AudioPrev` | `spawn noctalia msg media previous` | `allow_when_locked = true` |
| `XF86MonBrightnessUp` | `spawn noctalia msg brightness-up` | `allow_when_locked = true` |
| `XF86MonBrightnessDown` | `spawn noctalia msg brightness-down` | `allow_when_locked = true` |

## Utilities

| Keybind | Action | Options |
| --- | --- | --- |
| `Mod+P` | `spawn hyprpicker -a -n` | `repeat = false` |
| `Print` | `spawn noctalia msg screenshot-region` | `allow_when_locked = true`, `repeat = false` |
| `Mod+Print` | `spawn noctalia msg screenshot-fullscreen` | `allow_when_locked = true`, `repeat = false` |
