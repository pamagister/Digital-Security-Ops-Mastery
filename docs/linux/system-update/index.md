# Ubuntu System Update

A convenient way to update Ubuntu and Ubuntu-based systems, including APT packages and, when installed, Snap and Flatpak applications.

> **Note:** The script uses `apt-get full-upgrade`, which may remove packages to complete an upgrade. Review the proposed changes and keep backups of important data.

## ✨ Features

- Checks the system and APT repositories before upgrading.
- Checks package dependencies and performs a full system upgrade.
- Updates Snap and Flatpak applications when their package managers are available.
- Cleans up unused packages, cache files, and Flatpak runtimes when started from the application launcher (`--cleanup`), or optionally after a prompt in a terminal.
- Reports detected Flatpak end-of-life runtimes and whether a reboot is required.
- Stops when an update step fails and reports the error.

## ⚙️ Set-Up

### Requirements

- Ubuntu or an Ubuntu-based distribution (for example, Kubuntu).
- `sudo` privileges.
- `curl` for the installation command below.

If `curl` is not installed, install it using your package manager.

### Installation

The following installs the update script, registers its application launcher, and places a separate copy of the launcher in `~/Applications/`.

```bash
set -e

BASE_URL="https://raw.githubusercontent.com/pamagister/Digital-Security-Ops-Mastery/main/docs/linux/system-update"

mkdir -p "$HOME/.local/bin" "$HOME/.local/share/applications" "$HOME/Applications"

curl -fL "$BASE_URL/system-update.sh" -o "$HOME/.local/bin/system-update.sh"

curl -fL "$BASE_URL/system-update.desktop" \
    -o "$HOME/.local/share/applications/system-update.desktop"

sed -i "s|@HOME@|$HOME|g" "$HOME/.local/share/applications/system-update.desktop"

cp "$HOME/.local/share/applications/system-update.desktop" \
    "$HOME/Applications/system-update.desktop"

chmod +x "$HOME/.local/bin/system-update.sh" "$HOME/Applications/system-update.desktop"
```

The launcher in `~/.local/share/applications/` is used by the desktop environment. The copy in `~/Applications/` is for convenient access and can also be copied to the desktop.

### Manual installation

1. Download [`system-update.sh`](system-update.sh) to `~/.local/bin/`.
2. Download [`system-update.desktop`](system-update.desktop) to `~/.local/share/applications/`.
3. Replace `@HOME@` in the desktop file with your home directory path.
4. Make the script executable:

   ```bash
   chmod +x ~/.local/bin/system-update.sh
   ```

5. Place a configured copy of the desktop file in `~/Applications/` and make it executable:

   ```bash
   cp ~/.local/share/applications/system-update.desktop ~/Applications/system-update.desktop
   chmod +x ~/Applications/system-update.desktop
   ```

## 🚀 Usage

### From the application menu

Search for **System Update** in your desktop environment's application launcher. A terminal window opens and remains available until you press Enter.

### From a terminal

```bash
~/.local/bin/system-update.sh
```

Use `--pause` to keep an interactive terminal open after the script finishes:

```bash
~/.local/bin/system-update.sh --pause
```

Use `--cleanup` to perform the cleanup of unused packages, cache files, and Flatpak runtimes without being prompted. The application launcher in `~/.local/share/applications/` (and its copy in `~/Applications/`) passes both `--pause` and `--cleanup`, so starting **System Update** from the menu always runs the cleanup:

```bash
~/.local/bin/system-update.sh --pause --cleanup
```


