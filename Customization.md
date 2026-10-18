HyprDots is a fully customized Hyprland setup, optimized for Arch Linux users. This guide covers the customization of its core components, including configuration files, appearance tweaks, and script usage.

> [!TIP]
> Re-running `install.sh` overwrites the `hypr`, `mpv`, `waybar` and `rofi` config folders (after backing them up). Keep personal changes in a git branch or re-apply them from the backup in `~/hyprdots_backup_*`.

## Hyprland (Wayland Compositor)

Hyprland is the foundation of HyprDots, a dynamic tiling window manager with powerful features. The configuration is written in **Lua** and split into small modules. `hyprland.lua` is the entry point and loads the modules from these folders in `$HOME/.config/hypr/`:

| Folder | What lives there |
|--------|------------------|
| `core/` | Core behavior: startup programs, monitors and general settings |
| `binds/` | All keybindings (see [Keybindings](https://github.com/Pahasara/HyprDots/wiki/Keybindings)) |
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

```

Key features:

* Customizable background image or color
* Configurable clock/date format and position
* Current media info on the lock screen (via the `media-info` script in `~/.local/bin`)
* Customizable input field appearance

For detailed options, consult the [Hyprlock Wiki](https://wiki.hyprland.org/Hypr-Ecosystem/hyprlock/).

## Hypridle (Idle Daemon)

Hypridle manages what happens when you are idle. The configuration file is located at:

```sh
$HOME/.config/hypr/hypridle.conf

```

Key capabilities:

* Configurable timeout actions (lock screen, display off, sleep)
* Multiple timeout thresholds for different actions
* Custom script execution on idle/resume

For advanced options, refer to the [Hypridle Wiki](https://wiki.hyprland.org/Hypr-Ecosystem/hypridle/).

## Waybar (Status Bar)

Waybar is the status bar. Its config and style live in `$HOME/.config/waybar/`:

* `config.jsonc` and `style.css`: the active config and style
* `presets/`: ready-made layouts (for example `top`, `top-roman` and `stylish`), each with its own `config.jsonc`
* `modules/`: helper scripts for custom modules, including `window_title.py`, a small Python script that shows the focused window's title

Switch presets and themes without editing files by hand using the `waymod` script:

```sh
waymod <preset> <theme>

```

Waybar runs as a systemd user service, so restart it with `Super + SHIFT + B` or:

```sh
systemctl --user restart waybar.service

```

## Notifications (Dunst)

HyprDots uses **Dunst** for notifications. The configuration file is located at:

```sh
$HOME/.config/dunst/dunstrc

```

Key customization options:

* Notification appearance (size, position, colors)
* Behavior settings (timeout, actions, history)
* Sound and display rules

Refer to the [Dunst GitHub](https://github.com/dunst-project/dunst) for details.

## System Info (Fastfetch)

**Fastfetch** shows system information. Its config is at `$HOME/.config/fastfetch/config.jsonc`. Customize the modules and appearance by referring to the [Fastfetch documentation](https://github.com/fastfetch-cli/fastfetch).

## Video Player (mpv)

mpv is set up for high-quality playback on modern Intel Iris Xe graphics, but it works well on most modern systems. The config lives in `$HOME/.config/mpv/`:

* `mpv.conf` and `input.conf`: the main settings and key bindings. Both are heavily commented, so tweaking is easy.
* **ModernZ** (`scripts/modernz.lua`, `script-opts/modernz.conf`): the on-screen controller, with its own icon font.
* **thumbfast**: seek-bar thumbnail previews.
* **Shaders** (`shaders/`): Anime4K (Restore and Upscale CNN) for anime, and KrigBilateral for chroma. The number keys switch presets and `0` clears them (see `input.conf`).
* Small helper scripts: a pause indicator and an open-file helper.

Troubleshooting tips:

* The default `gpu-api` is `vulkan`. If your system doesn't support Vulkan, set it to `auto` or `opengl` in `mpv.conf`.
* If you see stutter or glitches, press `0` to clear the shaders first. They are the heaviest part.
* Further customization: the [mpv manual](https://mpv.io/manual/stable/).

## Editor (Neovim)

HyprDots includes a modular **Neovim** setup, located in `$HOME/.config/nvim/`:

* `lua/core/`: options, keymaps and the lazy.nvim bootstrap
* `lua/plugins/`: one file per plugin (Telescope, Treesitter, Mason, Conform, render-markdown, auto-session and more)
* `lua/lsp_config/`: language server settings (Lua and the Hyprland config language)
* `ftplugin/hyprland.lua`: filetype settings for Hyprland configs

Treesitter parsers need `tree-sitter-cli`, and some Mason-installed language servers need `nodejs`/`npm`. The installer takes care of both. For plugin details, refer to the [Neovim documentation](https://neovim.io/doc/).

## Rofi (Application Launcher)

HyprDots uses **Rofi** for multiple functions:

* Application launcher (Super + Space)
* Emoji selector       (Super + I)
* Calculator           (Super + V)
* Clipboard            (Super + C)
* WiFi menu            (Super + W)
* Power menu           (Super + X)
* Wallpaper manager    (Super Shift + W)

Themes live in `$HOME/.config/rofi/`: `theme.rasi` is the main one, `themes/` holds the extra ones (for example `blood.rasi`), and `presets/` holds per-menu tweaks like the calculator. Further customization: the [Rofi documentation](https://www.google.com/search?q=https://github.com/davatorium/rofi/wiki).

## Yazi (Terminal File Manager)

**Yazi** is a fast terminal file manager with image previews, custom keybindings and plugin support. Plugins are declared in `$HOME/.config/yazi/package.toml`; update them with:

```sh
ya pkg upgrade

```

Refer to the official [Yazi documentation](https://yazi-rs.github.io/) for more options.

## Shell (Zsh)

The shell is **Zsh** with the **Zinit** plugin manager and the **Starship** prompt. Your shell files are `~/.zshrc`, `~/.zshenv` and `~/.zsh_aliases`. Plugins install automatically the first time a new Zsh session starts, and `zinit update --all` updates them.

## Wallpapers

Wallpapers are handled by the **awww** daemon (formerly swww), with **waypaper** as a graphical picker. Wallpapers are copied to `~/Pictures/Wallpapers`.

* `Super + B`: set a random wallpaper
* `Super + SHIFT + W`: open the wallpaper manager
* The `wallpaper-rotate.timer` user timer can rotate wallpapers automatically

## Appearance (GTK, Qt, cursors)

* **GTK**: `adw-gtk3-dark` with Breeze Dark icons. The names are variables at the top of `install.sh` (`GTK_THEME`, `ICON_THEME`), and you can also change them live with `nwg-look`.
* **Qt**: styled through Kvantum, `qt5ct` and `qt6ct-kde`.
* **Cursor**: the macOS cursor theme (Hyprcursor for Hyprland, XCursor for everything else).

## User Services

HyprDots runs its background helpers as systemd user services, so they are easy to inspect and control:

```sh
systemctl --user status waybar.service
systemctl --user restart waybar.service
systemctl --user --failed

```

Enabled by default: battery, headphone and mic-LED monitors, the wallpaper daemon, udiskie automount, clipboard history, hypridle, the polkit agent, Waybar, the Wayland environment service, and the battery-warning and wallpaper-rotate timers. Others, like `shader-cleaner.service` and `steam.service`, are available but not enabled. Enable one with `systemctl --user enable <unit>`.

## Gaming (optional)

If you installed the gaming group, [MangoHud](https://github.com/flightlessmango/MangoHud) is configured in `$HOME/.config/MangoHud/MangoHud.conf`. Manage Proton builds with ProtonPlus, and use umu-launcher or Faugus Launcher to run non-Steam games.

## Further Customization

1. Check the dotfiles repository for the latest updates
2. Explore `~/.local/bin` for utility scripts
3. Review the [keybindings](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/Pahasara/HyprDots/wiki/Keybindings) guide for all available shortcuts
4. Join the Hyprland community for tips and shared configurations
