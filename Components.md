# 📦 Packages/Programs

### 🛠️ _Basic_

| **Category**         | **Package**                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Compositor**       | [Hyprland](https://hyprland.org)                                                                             |
| **Status Bar**       | [Waybar](https://github.com/Alexays/Waybar)                                                                  |
| **Terminal**         | [kitty](https://github.com/kovidgoyal/kitty)                                                                 |
| **Systemd Startup**  | [uwsm](https://github.com/Vladimir-csp/uwsm)                                                                 |
| **Launcher & Menus** | [rofi](https://github.com/davatorium/rofi) (with [rofi-calc](https://github.com/svenstaro/rofi-calc) and [rofi-emoji](https://github.com/Mange/rofi-emoji)) |
| **Notifications**    | [dunst](https://github.com/dunst-project/dunst)                                                              |
| **Screen Locker**    | [hyprlock](https://github.com/hyprwm/hyprlock)                                                               |
| **Idle Daemon**      | [hypridle](https://github.com/hyprwm/hypridle)                                                               |
| **Login Manager**    | [SDDM](https://github.com/sddm/sddm)                                                                         |
| **Fonts**            | Nerd Fonts ([Caskaydia Mono](https://archlinux.org/packages/extra/any/ttf-cascadia-mono-nerd), [JetBrains Mono](https://archlinux.org/packages/extra/any/ttf-jetbrains-mono-nerd), [Hack](https://archlinux.org/packages/extra/any/ttf-hack-nerd), [Ubuntu](https://archlinux.org/packages/extra/any/ttf-ubuntu-nerd), [DejaVu](https://archlinux.org/packages/extra/any/ttf-dejavu-nerd)), Noto (incl. CJK and Emoji), [Font Awesome](https://archlinux.org/packages/extra/any/woff2-font-awesome/), Apple Fonts (AUR) |
<br>

### 🔧 _Necessary_

| **Category**          | **Package**                                                                                              |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| **Shell**             | [zsh](https://www.zsh.org/) with [Zinit](https://github.com/zdharma-continuum/zinit) and [Starship](https://starship.rs) |
| **Editor**            | [neovim](https://github.com/neovim/neovim)                                                               |
| **Browser**           | [Firefox](https://www.mozilla.org/firefox/)                                                              |
| **Clipboard Manager** | [cliphist](https://github.com/sentriz/cliphist)                                                          |
| **File Manager**      | [yazi](https://github.com/sxyazi/yazi), [dolphin](https://github.com/KDE/dolphin) (GUI)                  |
| **Wallpaper Daemon**  | [awww](https://codeberg.org/LGFae/awww) (formerly swww), with [waypaper](https://github.com/anufrievroman/waypaper) as the picker |
| **Media Player**      | [mpv](https://github.com/mpv-player/mpv)                                                                 |
| **PDF Reader**        | [zathura](https://github.com/pwmt/zathura)                                                               |
| **Image Viewers**     | [imv](https://sr.ht/~exec64/imv/), [gwenview](https://apps.kde.org/gwenview/)                            |
<br>

### 🌟 _Useful Tools_

| **Category**          | **Package**                                                                  |
| --------------------- | ---------------------------------------------------------------------------- |
| **Download Manager**  | [aria2](https://github.com/aria2/aria2)                                      |
| **Calculator**        | [rofi-calc](https://github.com/svenstaro/rofi-calc)                          |
| **Torrent Client**    | [qBittorrent](https://github.com/qbittorrent/qBittorrent) (GUI)              |
| **System Info**       | [fastfetch](https://github.com/fastfetch-cli/fastfetch)                      |
| **Color Picker**      | [hyprpicker](https://github.com/hyprwm/hyprpicker)                           |
| **Screenshots**       | [grim](https://sr.ht/~emersion/grim/) + [slurp](https://github.com/emersion/slurp) |
| **System Monitor**    | [btop](https://github.com/aristocratos/btop)                                 |
| **Break Reminders**   | [ianny](https://github.com/zefr0x/ianny) - Save me from myself              |
<br>

### 🧰 _Scripts_

Scripts live in `~/.local/bin`:

| **Script**    | **Purpose**                                                           |
| ------------- | --------------------------------------------------------------------- |
| `upgrade`     | One-command system maintenance with live progress (needs `python-rich`) |
| `firewall`    | Firewall helper (uses `ufw`)                                          |
| `rofi-calc`   | Launches the Rofi calculator                                          |
| `media-info`  | Reports the current media for the lock screen                         |
<br>

### 🎮 _Optional Groups_

The installer asks about these separately:

| **Group**     | **Packages**                                                                                         |
| ------------- | ---------------------------------------------------------------------------------------------------- |
| **Dev tools** | .NET SDK, ASP.NET runtime, GitHub CLI, pnpm                                                          |
| **Gaming**    | Steam, GameMode, MangoHud, [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher), [ProtonPlus](https://github.com/Vysp3r/protonplus), Faugus Launcher |
<br>

### ⚙️ _Other Components_

- _`adw-gtk3-dark`_ - GTK Theme (set up with `nwg-look`)
- _`Breeze-Dark`_ - Icon Theme
- _`macOS`_ - Cursor Theme (Hyprcursor + XCursor)
- _`Kvantum`, `qt5ct`, `qt6ct-kde`_ - Qt Theming
- _`eza`_ - Alternative to _`ls`_ command
- _`xdg-desktop-portal-hyprland`_ - For Better Functionality and Compatibility
- _`polkit-kde-agent`_ - Authentication Agent
- _`gnome-keyring`_ - Secrets and Password Storage
- _`brightnessctl`_ - Monitor and Keyboard Brightness Control
- _`pipewire`_ - Audio Playback (pipewire, pipewire-pulse, pipewire-alsa)
- _`wireplumber`_ - Session Manager for Pipewire
- _`bluez`_ - Bluetooth Support
- _`networkmanager`_ - Connection Manager (nmcli, used by the WiFi menu)
- _`wtype`_ - Types the emoji you pick in the emoji selector
- _`udiskie`_ - USB Device Manager
- _`ufw`_ - Firewall