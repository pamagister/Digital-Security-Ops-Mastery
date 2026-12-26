# Kubuntu Setup Script

A comprehensive automated setup script for Kubuntu that installs essential software, configures system security, and sets up a productive desktop environment.

## ✨ Features

- Updates the system and enables automatic updates.
- Installs development tools and desktop applications.
- Can install Firefox from Mozilla's signed APT repository and prefer that package over Ubuntu's transitional Snap package (optional).
- Sets up security features (firewall, antivirus).
- Configures shell environment (Zsh + Oh My Zsh).
- Installs Flatpak applications and Snap packages.
- Configures selected applications, including Firefox, to start automatically at login.
- Interactive app group selection at startup; all prompts come first, then packages are installed in one batch.

## ⚙️ Set-Up

### Requirements

- A fresh installation of a current Ubuntu/Kubuntu LTS release. The setup script checks `VERSION_ID` and warns when it detects a different release than the one it was designed for.
- A user account with sudo privileges.
- An active internet connection.
- The setup verifies Mozilla's APT signing-key fingerprint before adding the repository.

### Installation

One-time setup script — not installed to `~/.local/bin/`.

```bash
set -e

BASE_URL="https://raw.githubusercontent.com/pamagister/Digital-Security-Ops-Mastery/main/docs/linux/kubuntu-setup"

curl -fL "$BASE_URL/setup_kubuntu.sh" -o setup_kubuntu.sh
chmod +x setup_kubuntu.sh
./setup_kubuntu.sh
```

### Manual installation

1. Download [`setup_kubuntu.sh`](setup_kubuntu.sh).
2. Make it executable:

   ```bash
   chmod +x setup_kubuntu.sh
   ```

3. Run the script:

   ```bash
   ./setup_kubuntu.sh
   ```

## 🚀 Usage

The script runs interactively and asks which app groups to install:

| Group | Included Programs |
|-------|-------------------|
| **Developer** | git, subversion, kdesvn, vim, nano, build-essential, software-properties-common, PyCharm (Snap) |
| **Internet / Browser** | Signal Messenger, Nextcloud-Desktop |
| **Firefox** (separate) | `s` = install/configure Snap; `m` = switch to Mozilla APT repository (incl. Snap removal, default browser, autostart); `n` = leave unchanged |
| **Audio/Video Editing** | ffmpeg, kdenlive, vlc, digikam, imagemagick, gthumb |
| **System Tools / Utilities** | curl, htop, unzip, p7zip-full, rsync, unison, unison-gtk, gocryptfs, baobab, keepassxc, veracrypt, tipp10 |
| **Security** | ufw (Firewall), ClamAV (Antivirus) |
| **Desktop / Shell** | Zsh + Oh My Zsh, Latte Dock (+ Autostart) |
| **Flatpak Apps** | NewPipe, FreeTube |

System update, automatic updates, and the Flatpak/Flathub base are always executed.

### Firefox options

- **s** – Install or configure Firefox from the Ubuntu Snap package.
- **m** – Switch to Mozilla's APT repository (current Firefox version, Snap removed, Firefox becomes the default browser, and it is added to autostart).
- **n** – Leave Firefox unchanged (do not install or modify it).

## 📝 Post-installation notes

### Manual steps required

1. **Reboot or logout/login** to activate Zsh as the default shell.
2. Review the automatic-update settings; the script enables `unattended-upgrades`. For scheduled automatic reboots, see [Automatic security updates](../auto-update/index.md).
3. If Firefox was already open, close it and rerun the setup when prompted; the script does not remove a running Firefox Snap.
4. **Set up your applications** (Firefox profile, KeePassXC database, Signal account, etc.).

### Customization

The script can be easily customized by:

- Modifying the application list in each section.
- Adding or removing autostart applications.

## 🔐 Security considerations

- UFW is enabled with its existing default rules; check them before relying on the firewall.
- Automatic security updates are enabled, but the script also installs software from Snap, Flathub, and Signal's package repository.
- ClamAV provides on-demand virus scanning.
- Review the script before running it: it installs software, changes system settings, adds an external Signal repository, and configures shell startup.

## 🔧 Troubleshooting

### Common issues

**Script fails during package installation:**
Review the failing package command, run `sudo apt update`, then retry the relevant step.

**Flatpak applications don't appear in menu:**
Log out and back in, or run `kbuildsycoca6 --noincremental` on KDE Plasma 6 (use `kbuildsycoca5` on older Plasma).

**Zsh not set as default shell:**
Reboot or manually run `chsh -s $(which zsh)`.

### Manual fixes

If any step fails, you can run individual sections by copying the relevant commands from the script.

### Firefox launcher after changing package source

Firefox is installed from Mozilla's APT repository, not Ubuntu's transitional Snap package. The setup removes the Snap only after the APT package installs successfully. If an old KDE panel launcher still has a blank icon, remove that pinned launcher and pin **Firefox** again from the application menu; do not pin a launcher whose command contains a versioned `/snap/firefox/<revision>/` path.

## Contributing

Feel free to submit issues and pull requests to improve this setup script.

## License

This script is released under the MIT License.