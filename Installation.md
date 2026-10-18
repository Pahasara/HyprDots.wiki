This guide walks you through installing HyprDots, a complete and customized Hyprland environment for Arch Linux.

## 📋 Prerequisites

Before beginning the installation, ensure your system meets these requirements:

- **Arch Linux** or an Arch-based distribution (EndeavourOS, CachyOS, etc.)
- **Wayland-compatible** graphics hardware and drivers
- **Internet connection** for downloading packages
- **multilib** enabled in `/etc/pacman.conf` (only if you want the optional gaming packages, Steam needs it)

> [!NOTE]
> The installer does not install GPU drivers (they depend on your hardware). Install yours first, for example `vulkan-intel` and `intel-media-driver` for Intel, or `vulkan-radeon` for AMD.

## 🔍 Pre-Installation Checklist

1. **Back up your data**: the installer backs up the configs it replaces, but it's good practice to back up anything important yourself.

2. **Update your system**:
   ```bash
   sudo pacman -Syu

```

3. **Install git** if you don't have it:
```bash
sudo pacman -S git

```



## 🛠️ Installation Steps

### 1️⃣ Clone the Repository

```bash
cd
git clone --depth 1 [https://github.com/Pahasara/HyprDots.git](https://github.com/Pahasara/HyprDots.git)
cd HyprDots

```

### 2️⃣ Review the Installation Script (Optional)

```bash
less install.sh

```

The package lists and the GTK theme names are variables at the top of the file, so you can adjust them before running it. The script will:

1. **Check your system**: Arch-based, not running as root, run from the repo root
2. **Update the system** with `pacman -Syu`
3. **Back up** everything it is about to overwrite to `~/hyprdots_backup_<date>`
4. **Install packages** from the official repos and the AUR (it installs `yay` if missing)
5. **Ask about optional groups**:
* Dev tools: .NET SDK, ASP.NET runtime, GitHub CLI, pnpm
* Gaming: Steam, GameMode, MangoHud, umu-launcher, ProtonPlus, Faugus Launcher


6. **Sync the dotfiles** into `~/.config`, `~/.local` and your wallpapers folder
7. **Configure GTK** (adw-gtk3-dark, Breeze Dark icons) and install the macOS cursors (Hyprcursor + XCursor, downloaded once)
8. **Set up Zsh** with Zinit and make it your default shell
9. **Enable services**: user services (it asks first), plus SDDM, Bluetooth and PipeWire
10. **Refresh** the font and icon caches

### 3️⃣ Run the Installation Script

```bash
chmod +x install.sh
./install.sh

```

> [!WARNING]
> Do not run the script with sudo. It will ask for your password when needed.

During installation:

* You'll be asked to confirm before proceeding
* You may be prompted for your password a few times
* You'll be asked about the optional package groups and the user services
* At the end, you'll be asked if you want to reboot

### 4️⃣ Post-Installation

After rebooting you'll see the SDDM login screen. Pick **Hyprland (uwsm)** as the session and log in.

Key things to know after first login:

* The **Super (Windows) key** is the main modifier
* **Super + Space** opens the application launcher
* **Super + Return** opens a terminal
* **Super + W** opens the WiFi menu
* **Super + X** opens the power menu

The first time Zsh starts, Zinit downloads the shell plugins. Give it a moment.

> [!IMPORTANT]
> If you run into issues, see *[Troubleshooting](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/Pahasara/HyprDots/wiki/Troubleshooting)*.

## 🔄 Updating HyprDots

1. Pull the latest changes:
```bash
cd ~/HyprDots
git pull

```


2. Run the installer again:
```bash
./install.sh

```



> [!WARNING]
> `hypr`, `mpv`, `waybar` and `rofi` are **managed directories**: files that no longer exist in the repo are removed from them, so renamed or deleted scripts can't linger and keep loading. Any change you made directly inside those folders is overwritten. Everything is backed up to `~/hyprdots_backup_*` first, and the other config folders are only added to, never pruned.

## 🧰 Keeping Your System Up to Date

HyprDots ships an `upgrade` script in `~/.local/bin` that runs the routine maintenance in one command: system and AUR updates, plugin updates and cache cleanup. Steps run one at a time with live progress and a summary at the end. It needs `python-rich`, which the installer already installs.

```bash
upgrade

```

## 🧹 Uninstallation

1. Restore your backups from `~/hyprdots_backup_*`, or
2. Remove the configs manually from `~/.config`, `~/.local/bin` and your home directory.

## 📚 Next Steps

* [Keybindings](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/Pahasara/HyprDots/wiki/Keybindings) - Learn all available keyboard shortcuts
* [Customization](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/Pahasara/HyprDots/wiki/Customization) - Personalize your setup
* [Components](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/Pahasara/HyprDots/wiki/Components) - Learn about the included software

---

If you encounter any issue not covered here, please [open an issue](https://www.google.com/search?q=https://github.com/Pahasara/HyprDots/issues) on GitHub.
