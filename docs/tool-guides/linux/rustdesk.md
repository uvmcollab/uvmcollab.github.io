---
icon: material/screwdriver
---

# RustDesk Installation Guide

RustDesk is an open-source remote desktop application that allows graphical access to a Linux workstation. This guide configures RustDesk for unattended access, including connections before login and after logout on **Ubuntu 24.04 LTS**.

## 1. Download RustDesk

Download the latest stable Ubuntu `.deb` package from the official repository:

https://github.com/rustdesk/rustdesk/releases/latest

For example, version 1.5.3 (x86_64):

```bash
wget https://github.com/rustdesk/rustdesk/releases/download/1.5.3/rustdesk-1.5.3-x86_64.deb
```

## 2. Install RustDesk

Install the downloaded package using APT:

```bash
sudo apt update
sudo apt install ./rustdesk-1.5.3-x86_64.deb
```

APT automatically resolves the required dependencies.

Verify the installation:

```bash
rustdesk --version
```

## 3. Enable the RustDesk service

To allow remote access without manually launching RustDesk:

```bash
sudo systemctl enable --now rustdesk
```

Verify that the service is running:

```bash
systemctl status rustdesk
```

Expected status:

```text
Loaded: loaded (...; enabled; ...)
Active: active (running)
```

## 4. Configure X11 for unattended access

RustDesk supports X11 and has experimental Wayland support. However, its standard Linux client requires an X11 login screen for unattended access before login or after logout.

First, verify that the system uses GDM:

```bash
cat /etc/X11/default-display-manager
```

Expected output:

```text
/usr/sbin/gdm3
```

Edit the GDM configuration:

```bash
sudo nano /etc/gdm3/custom.conf
```

Under `[daemon]`, uncomment or add:

```ini
[daemon]
WaylandEnable=false
```

Save the file and reboot:

```bash
sudo reboot
```

**Note:** Rebooting terminates active SSH and RustDesk connections. Ensure that you have an alternative remote-access method available when changing display settings.

## 5. Verify that GDM uses X11

List the current sessions:

```bash
loginctl list-sessions
```

Locate the session belonging to `gdm` and inspect it:

```bash
loginctl show-session <SESSION_ID> -p Name -p Type -p State
```

For example:

```bash
loginctl show-session c2 -p Name -p Type -p State
```

Expected output:

```text
Name=gdm
Type=x11
State=active
```

This confirms that the graphical login screen uses X11.

## 6. Configure remote access

Open RustDesk on Ubuntu and:

1. Locate the workstation's RustDesk ID.
2. Configure a permanent password for unattended access in RustDesk's security settings.
3. Install RustDesk on the client computer (Windows, macOS, or Linux).
4. Enter the workstation's RustDesk ID and connect using its configured password.

Test remote access in three situations:

- Before logging into Ubuntu.
- During an active GNOME desktop session.
- After logging out of GNOME.

**Important:** When logging out, RustDesk may disconnect because the graphical session terminates. Start a new connection to access the GDM login screen.

## 7. Update RustDesk

Download the desired release from:

https://github.com/rustdesk/rustdesk/releases

Install it over the existing package:

```bash
sudo apt install ./rustdesk-<version>-x86_64.deb
```

This upgrades the existing RustDesk installation rather than creating a second installation, provided the package name remains `rustdesk`.

When updating remotely, keep an SSH connection available because the RustDesk service may restart.

Verify:

```bash
rustdesk --version
systemctl is-active rustdesk
```

If necessary, restart the service:

```bash
sudo systemctl restart rustdesk
```

## 8. Troubleshooting

**Error: `Login screen using Wayland is not supported`**

Verify that `/etc/gdm3/custom.conf` contains:

```ini
[daemon]
WaylandEnable=false
```

Reboot and confirm that GDM uses X11.

**RustDesk is not accessible**

Check the service:

```bash
systemctl status rustdesk
```

Inspect recent service logs:

```bash
sudo journalctl -u rustdesk -b -n 50 --no-pager
```

**Connection lost after logging out**

This can be normal. GNOME closes the user's X11 session when logging out. Reconnect to RustDesk to access the login screen.

## References

- [RustDesk official website](https://rustdesk.com/)
- [RustDesk GitHub releases](https://github.com/rustdesk/rustdesk/releases)
- [RustDesk Linux documentation](https://rustdesk.com/docs/en/client/linux/)