---
icon: material/cloud-sync-outline
---

# MEGA Desktop App

This guide explains how to install the **MEGA Desktop App (MEGAsync)** on Ubuntu 24.04 LTS, configure a dedicated synchronization directory, and safely uninstall the application without unintentionally deleting cloud or local files.

**Platform:** Ubuntu 24.04 LTS (64-bit, AMD64)  
**Package format:** Official MEGA `.deb` package  
**Package name:** `megasync`

> **Important:** MEGA sync is bidirectional. A deletion or modification inside an active synced folder can propagate to the cloud and other devices. Always disconnect sync relationships before reorganizing or deleting synchronized files.

## Part I — Installation

## 1. Download the official Ubuntu package

Visit the [MEGA Desktop App download page](https://mega.io/desktop) and select **Linux → Ubuntu 24.04 → 64-bit**.

Alternatively, download the official Ubuntu 24.04 AMD64 package from a terminal:

```bash
mkdir -p ~/Downloads
cd ~/Downloads
wget https://mega.nz/linux/repo/xUbuntu_24.04/amd64/megasync-xUbuntu_24.04_amd64.deb
```

For ARM64 machines, select the appropriate ARM package from the official download page instead. Do not install a package built for a different Ubuntu release simply because its version number is newer.

## 2. Install with APT

Install the downloaded package:

```bash
sudo apt update
sudo apt install ./megasync-xUbuntu_24.04_amd64.deb
```

APT installs the package and resolves compatible dependencies. Review any proposed changes before confirming.

Verify the installation:

```bash
dpkg-query -W -f='${Package} ${Version} ${Status}\n' megasync
command -v megasync
```

The executable is commonly located at `/usr/bin/megasync`.

## 3. Create a dedicated local synchronization directory

To avoid synchronizing a broad directory such as `~/Documents` or `~/Downloads`, create a dedicated location:

```bash
mkdir -p ~/Cloud/MEGA
chmod 700 ~/Cloud ~/Cloud/MEGA
```

This restricts access to these directories to your user account (and privileged administrators). Also check the permissions on your home directory if the computer is shared with other Linux users:

```bash
ls -ld ~ ~/Cloud ~/Cloud/MEGA
```

For a private home directory, `chmod 700 ~` may be appropriate, but first verify that no legitimate shared workflow requires other users to traverse it.

## 4. Sign in and configure synchronization

Launch **MEGA** from the applications menu, or from a graphical terminal:

```bash
megasync
```

1. Sign in to your MEGA account.
2. In the setup wizard or **Settings → Syncs**, choose a *selective* sync rather than syncing an entire cloud drive.
3. Choose the specific **cloud folder** to synchronize.
4. Select `~/Cloud/MEGA` (or a dedicated subdirectory inside it) as the **local folder**.
5. Review the folder pairing carefully before enabling synchronization. An existing local folder and an existing cloud folder may contain different data; do not assume the first sync is a one-way download.
6. Allow initial synchronization to complete, then verify representative files both locally and through the MEGA web interface.

Check the application's **Backups** section separately. Backups and ordinary sync relationships may have different controls and behavior.

**Avoid placing confidential credentials, unrestricted project trees, or other users' files inside the sync directory.** For multi-user systems, create separate Linux accounts and explicitly shared directories.

## 5. Confirm the client is running

```bash
pgrep -a -f '[m]egasync|[m]ega-desktop-app-gfxworker'
```

You may also inspect the application status and synchronized folders through its graphical interface. Running processes alone do not prove that synchronization is complete.

## 6. Update MEGAsync

Download the current Ubuntu 24.04 `.deb` from the [official page](https://mega.io/desktop), then install it over the existing package:

```bash
sudo apt install ./megasync-xUbuntu_24.04_amd64.deb
```

APT will treat it as an upgrade if the package name is unchanged and the downloaded version is newer. Before updating, check for any pending transfers and preserve a backup of important data.

---

## Part II — Safe uninstallation

## 7. Record and disconnect existing syncs

Before uninstalling, **do not delete, move, or rename active synchronized folders**.

1. Open **MEGA → Settings → Syncs**.
2. Record the **local path** and corresponding **cloud folder** for every synchronization relationship.
3. Verify that important uploads have completed and that files exist in the cloud or another backup.
4. Right-click an entry and select **Remove synced folder**, then read the confirmation carefully. The intention is to remove the **sync relationship**, not delete either folder.
5. Repeat for all active sync relationships.
6. Check **Backups** separately and stop or remove backup relationships using their specific controls, confirming how they affect retained data.

Keep the existing local folders intact until you have reviewed their contents independently.

## 8. Quit MEGAsync

Use the notification-area icon and select **Quit**. Verify the program is no longer running:

```bash
pgrep -a -f '[m]egasync|[m]ega-desktop-app-gfxworker'
```

No matching processes should be reported. Do not remove local application state while the client is still running.

## 9. Remove the package

Uninstall MEGAsync through APT:

```bash
sudo apt remove megasync
```

Review APT's proposed removals before confirming. Then inspect its package status:

```bash
dpkg -l megasync
```

An entry beginning with `rc` means the package has been **removed** but package-managed **configuration files remain**:

```text
rc  megasync  ...
```

Optionally purge those residual package settings:

```bash
sudo apt purge megasync
```

Neither `apt remove` nor `apt purge` should be assumed to remove data stored in your home directory or the separate synced folders.

## 10. Remove the autostart entry

If the user startup entry remains, remove it:

```bash
rm -f -- ~/.config/autostart/megasync.desktop
```

Leave other startup entries untouched.

## 11. Inspect leftover application data

Find remaining MEGA-related files and directories:

```bash
find ~/.config ~/.local/share ~/.cache \
    -maxdepth 3 -iname '*mega*' -print
```

A common location is:

```text
~/.local/share/data/Mega Limited/MEGAsync/
```

Inspect it before removal:

```bash
du -sh -- ~/.local/share/data/'Mega Limited'
ls -lah -- ~/.local/share/data/'Mega Limited'/MEGAsync
```

Typical contents include:

| File or directory | Purpose |
| --- | --- |
| `MEGAsync.cfg`, `MEGAsync.cfg.bak` | Saved client settings and configuration backup |
| `megaclient_statecache*.db` | State, transfer, and synchronization metadata |
| `logs/` | Application logs |
| `icons/`, `avatars/` | Cached graphical resources |
| `file-service/` | Internal client data |

**This is application data, not necessarily your actual synchronized folder.** Ensure the path is correct and that you do not need its stored settings or session information.

## 12. Remove leftover application data (optional)

Only proceed after the application is uninstalled and stopped, sync/backup relationships are disconnected, and important files have been verified.

```bash
rm -rf -- ~/.local/share/data/'Mega Limited'
```

Option meanings:

- `-r`: remove directories recursively.
- `-f`: force removal without asking about write-protected files.
- `--`: stop interpreting subsequent arguments as command options.

Without `-f`, you may see a confirmation such as:

```text
rm: remove write-protected regular file '.../icons/Folder@3x.png'?
```

> **Warning:** `rm -rf` is destructive. Double-check the full path before pressing Enter. Do not use `sudo` for user-owned application state. Removing this directory also removes saved local client state and may require signing in again after a future installation.

Verify removal:

```bash
test ! -e ~/.local/share/data/'Mega Limited' && \
    echo 'MEGAsync application data removed'
```

Because the client is no longer running, removing this local application-data directory does not initiate a cloud deletion. It does **not** remove synced folders stored elsewhere.

## 13. Final verification

```bash
dpkg -l megasync
pgrep -a -f '[m]egasync|[m]ega-desktop-app-gfxworker'
ls -la ~/.config/autostart/
```

Optionally search again for leftover settings:

```bash
find ~/.config ~/.cache ~/.local/share \
    -maxdepth 3 -iname '*mega*' -print
```

Inspect any matches individually. Finally, check the former local synced folders and verify the relevant cloud folders through the MEGA website.

## 14. Reinstallation and changing the sync directory

To start over later, follow **Part I** and use `~/Cloud/MEGA` or another explicitly chosen private folder. **Do not simply move an active sync folder** and expect MEGA to update its relationship automatically. Remove or reconfigure the old sync first, then create the new folder pairing carefully.

## Summary

**Install:** Download the Ubuntu 24.04 `.deb` → install through APT → create a dedicated folder → configure selective sync → verify transfers.

**Uninstall:** Verify uploads → remove sync and backup relationships → quit MEGAsync → remove/purge the APT package → remove autostart entry → optionally clear verified application state → verify local and cloud files.

## References

- [MEGA Desktop App — Official downloads](https://mega.io/desktop)
- [MEGA Help Centre](https://help.mega.io/)
- [MEGA Desktop App — Source and platform information](https://github.com/meganz/MEGAsync)
- [Ubuntu — Package management](https://documentation.ubuntu.com/server/how-to/software/package-management/)

