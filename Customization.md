HyprDots is a fully customized Hyprland setup, optimized for Arch Linux users. This guide covers the customization of its core components, including configuration files, appearance tweaks, and script usage.

> [!TIP]
> Re-running `install.sh` overwrites the `hypr`, `mpv`, `waybar` and `rofi` config folders (after backing them up). Keep personal changes in a git branch or re-apply them from the backup in `~/hyprdots_backup_*`.

## Hyprland (Wayland Compositor)

Hyprland is the foundation of HyprDots, a dynamic tiling window manager with powerful features. The configuration is written in **Lua** and split into small modules. `hyprland.lua` is the entry point and loads the modules from these folders in `$HOME/.config/hypr/`:

| Folder | What lives there |
|--------|------------------|
| `core/` | Core behavior: startup programs, monitors and general settings |
| `binds/` | All keybindings (see [Keybindings](Keybindings)) |
| `look/` | Appearance: colors, blur/glass effects, borders, animations |
| `rules/` | Window, workspace and layer rules |

Quick tips:
- Search instead of browsing: `grep -rn "monitor" ~/.config/hypr` finds your monitor settings, `grep -rn "<key>" ~/.config/hypr/binds` finds a keybinding.
- Session environment variables live in `~/.config/uwsm/env` and `~/.config/uwsm/env-hyprland` (not in the Hyprland config).
- The **vibrance** toggle (`Super + O`) uses the `vibrance.frag` shader next to the config.
- **Zen mode** (`Super + Z`) is a Lua module that strips the desktop down for focused work.
- Apply changes without logging out: `hyprctl reload`.

For in-depth customization, refer to the official Hyprland [Wiki](https://wiki.hyprland.org/).

## Hyprlock (Lock Screen)

Hyprlock is the official screen locker for Hyprland. The configuration file is located at:

```sh
$HOME/.config/hypr/hyprlock.conf