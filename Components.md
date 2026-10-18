# 📦 Packages/Programs

### 🛠️ _Basic_

| **Category**         | **Package**                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Compositor**       | [Hyprland](https://hyprland.org)[cite: 1]                                                                             |
| **Status Bar**       | [Waybar](https://github.com/Alexays/Waybar)[cite: 1]                                                                  |
| **Terminal**         | [kitty](https://github.com/kovidgoyal/kitty)[cite: 1]                                                                 |
| **Systemd Startup**  | [uwsm](https://github.com/Vladimir-csp/uwsm)[cite: 1]                                                                 |
| **Launcher & Menus** | [rofi](https://github.com/davatorium/rofi) (with [rofi-calc](https://github.com/svenstaro/rofi-calc) and [rofi-emoji](https://github.com/Mange/rofi-emoji))[cite: 1] |
| **Notifications**    | [dunst](https://github.com/dunst-project/dunst)[cite: 1]                                                              |
| **Screen Locker**    | [hyprlock](https://github.com/hyprwm/hyprlock)[cite: 1]                                                               |
| **Idle Daemon**      | [hypridle](https://github.com/hyprwm/hypridle)[cite: 1]                                                               |
| **Login Manager**    | [SDDM](https://github.com/sddm/sddm)[cite: 1]                                                                         |
| **Fonts**            | Nerd Fonts ([Caskaydia Mono](https://archlinux.org/packages/extra/any/ttf-cascadia-mono-nerd), [JetBrains Mono](https://archlinux.org/packages/extra/any/ttf-jetbrains-mono-nerd), [Hack](https://archlinux.org/packages/extra/any/ttf-hack-nerd), [Ubuntu](https://archlinux.org/packages/extra/any/ttf-ubuntu-nerd), [DejaVu](https://archlinux.org/packages/extra/any/ttf-dejavu-nerd)), Noto (incl. CJK and Emoji), [Font Awesome](https://archlinux.org/packages/extra/any/woff2-font-awesome/), Apple Fonts (AUR)[cite: 1] |
<br>

### 🔧 _Necessary_

| **Category**          | **Package**                                                                                              |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| **Shell**             | [zsh](https://www.zsh.org/) with [Zinit](https://github.com/zdharma-continuum/zinit) and [Starship](https://starship.rs)[cite: 1] |
| **Editor**            | [neovim](https://github.com/neovim/neovim)[cite: 1]                                                               |
| **Browser**           | [Firefox](https://www.mozilla.org/firefox/)[cite: 1]                                                              |
| **Clipboard Manager** | [cliphist](https://github.com/sentriz/cliphist)[cite: 1]                                                          |
| **File Manager**      | [yazi](https://github.com/sxyazi/yazi), [dolphin](https://github.com/KDE/dolphin) (GUI)[cite: 1]                  |
| **Wallpaper Daemon**  | [awww](https://codeberg.org/LGFae/awww) (formerly swww), with [waypaper](https://github.com/anufrievroman/waypaper) as the picker[cite: 1] |
| **Media Player**      | [mpv](https://github.com/mpv-player/mpv)[cite: 1]                                                                 |
| **PDF Reader**        | [zathura](https://github.com/pwmt/zathura)[cite: 1]                                                               |
| **Image Viewers**     | [imv](https://sr.ht/~exec64/imv/), [gwenview](https://apps.kde.org/gwenview/)[cite: 1]                            |
<br>

### 🌟 _Useful Tools_

| **Category**          | **Package**                                                                  |
| --------------------- | ---------------------------------------------------------------------------- |
| **Download Manager**  | [aria2](https://github.com/aria2/aria2)[cite: 1]                                      |
| **Calculator**        | [rofi-calc](https://github.com/svenstaro/rofi-calc)[cite: 1]                          |
| **Torrent Client**    | [qBittorrent](https://github.com/qbittorrent/qBittorrent) (GUI)[cite: 1]              |
| **System Info**       | [fastfetch](https://github.com/fastfetch-cli/fastfetch)[cite: 1]                      |
| **Color Picker**      | [hyprpicker](https://github.com/hyprwm/hyprpicker)[cite: 1]                           |
| **Screenshots**       | [grim](https://sr.ht/~emersion/grim/) + [slurp](https://github.com/emersion/slurp)[cite: 1] |
| **System Monitor**    | [btop](https://github.com/aristocratos/btop)[cite: 1]                                 |
| **Break Reminders**   | [ianny](https://github.com/zefr0x/ianny) - Save me from myself[cite: 1]              |
<br>

### 🧰 _Scripts_

Scripts live in `~/.local/bin`[cite: 1]:

| **Script**    | **Purpose**                                                           |
| ------------- | --------------------------------------------------------------------- |
| `upgrade`     | One-command system maintenance with live progress (needs `python-rich`)[cite: 1] |
| `firewall`    | Firewall helper (uses `ufw`)[cite: 1]                                          |
| `rofi-calc`   | Launches the Rofi calculator[cite: 1]                                          |
| `media-info`  | Reports the current media for the lock screen[cite: 1]                         |
<br>

### 🎮 _Optional Groups_

The installer asks about these separately[cite: 1]:

| **Group**     | **Packages**                                                                                         |
| ------------- | ---------------------------------------------------------------------------------------------------- |
| **Dev tools** | .NET SDK, ASP.NET runtime, GitHub CLI, pnpm[cite: 1]                                                          |
| **Gaming**    | Steam, GameMode, MangoHud, [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher), [ProtonPlus](https://github.com/Vysp3r/protonplus), Faugus Launcher[cite: 1] |
<br>

### ⚙️ _Other Components_

- _`adw-gtk3-dark`_ - GTK Theme (set up with `nwg-look`)[cite: 1]
- _`Breeze-Dark`_ - Icon Theme[cite: 1]
- _`macOS`_ - Cursor Theme (Hyprcursor + XCursor)[cite: 1]
- _`Kvantum`, `qt5ct`, `qt6ct-kde`_ - Qt Theming[cite: 1]
- _`eza`_ - Alternative to _`ls`_ command[cite: 1]
- _`xdg-desktop-portal-hyprland`_ - For Better Functionality and Compatibility[cite: 1]
- _`polkit-kde-agent`_ - Authentication Agent[cite: 1]
- _`gnome-keyring`_ - Secrets and Password Storage[cite: 1]
- _`brightnessctl`_ - Monitor and Keyboard Brightness Control[cite: 1]
- _`pipewire`_ - Audio Playback (pipewire, pipewire-pulse, pipewire-alsa)[cite: 1]
- _`wireplumber`_ - Session Manager for Pipewire[cite: 1]
- _`bluez`_ - Bluetooth Support[cite: 1]
- _`networkmanager`_ - Connection Manager (nmcli, used by the WiFi menu)[cite: 1]
- _`wtype`_ - Types the emoji you pick in the emoji selector[cite: 1]
- _`udiskie`_ - USB Device Manager[cite: 1]
- _`ufw`_ - Firewall[cite: 1]