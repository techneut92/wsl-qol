# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Security

- `wsl-flatpak-wslg-sync` no longer lets a process of an admin-group user
  become root without a password. The script runs as root through a
  NOPASSWD sudo rule and trusted the paths under
  `~/.local/share/flatpak/exports`. It could publish files only root can
  read, overwrite and delete distro files, and write outside
  `/usr/share/icons`. It now reads the exports as the user, accepts only
  the names and file types flatpak exports, leaves files it didn't create
  alone, and syncs only the calling user.

  Existing installs keep the old script until `install.sh` is run again.
  To switch the sync off until then:
  `sudo rm /etc/sudoers.d/wsl-flatpak-wslg-sync`.

### Fixed

- A flatpak with the same name as a distro app no longer replaces that
  app's `.desktop` file and icons, and uninstalling it no longer deletes
  them.
- Files published by a sync run that was interrupted are still removed
  when the flatpak is uninstalled.
