### Common Issues

#### Missing Dependencies
If the installation fails due to missing packages, try running:
```bash
sudo pacman -S base-devel
```

#### AUR Helper Issues
If yay installation fails, you can install it manually:
```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

#### Display Problems
If you experience display issues after installation:
1. Switch to a TTY with Ctrl+Alt+F3
2. Log in with your user
3. Edit the Hyprland configuration:
   ```bash
   nano ~/.config/hypr/general.conf
   ```
4. Adjust monitor settings as needed

#### Service Startup Issues
If some services fail to start after installation:
```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

