### 1. Waybar is not displaying correctly
**Solution:** Restart Waybar after changing its settings. Press `Super + SHIFT + B`, or run:
```sh
systemctl --user restart waybar.service

```

### 2. Hyprland is not launching

**Solution:** At the SDDM login screen, choose the **Hyprland (uwsm)** session. Then check that Hyprland is installed:

```sh
which Hyprland

```

If it's not found, install it:

```sh
sudo pacman -S hyprland

```

### 3. Vulkan is not working with mpv

**Solution:** The installer doesn't install GPU drivers, so make sure the Vulkan driver for your GPU is installed:

```sh
sudo pacman -S vulkan-intel      # Intel
sudo pacman -S vulkan-radeon     # AMD

```

You can also set `gpu-api=auto` in `~/.config/mpv/mpv.conf`.

### 4. How do I change Waybar presets and themes?

Use the `waymod` script:

```sh
waymod <preset> <theme>

```

Presets live in `~/.config/waybar/presets/`.

### 5. How do I apply config changes without logging out?

```sh
hyprctl reload

```

### 6. Where did the old `.conf` files (`keybinds.conf`, `general.conf`, ...) go?

The Hyprland config is now written in Lua and split into modules inside `~/.config/hypr/`: `core/`, `binds/`, `look/` and `rules/`, loaded by `hyprland.lua`. See [Customization](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/Pahasara/HyprDots/wiki/Customization).

### 7. I re-ran `install.sh` and my changes in `~/.config/hypr` (or mpv, waybar, rofi) are gone

Those four folders are managed by the installer, so files that aren't in the repo are removed. Your previous version is saved in `~/hyprdots_backup_<date>`. See [Installation](https://www.google.com/search?q=https://github.com/Pahasara/HyprDots/wiki/Installation%23-updating-hyprdots).

### 8. Which wallpaper daemon does HyprDots use?

**awww**, which is the new name of swww. Use `Super + B` for a random wallpaper or `Super + SHIFT + W` for the picker.
