### 1. Waybar is not displaying correctly
**Solution:** Restart Waybar after applying new settings:
```sh
pkill waybar && waybar &
```
Or press `Windows SHIFT + B`.

### 2. Hyprland is not launching
**Solution:** Check if Hyprland is installed:
```sh
which Hyprland
```
If not found, install it via Pacman:
```sh
sudo pacman -S hyprland
```

### 3. Vulkan is not working with MPV
**Solution:** Ensure Vulkan drivers are installed:
```sh
sudo pacman -S vulkan-intel
```
For AMD GPUs:
```sh
sudo pacman -S vulkan-radeon
```

### 4. How to change Waybar themes easily?
Use the `waymod` script:
```sh
./waymod <preset> <theme>
```
Example:
```sh
./waymod slant breeze
```

### 5. How to restart Hyprland without logging out?
```sh
hyprctl reload
```

---


