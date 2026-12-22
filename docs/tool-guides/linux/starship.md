---
icon: material/console
---

# Starship Installation Guide

[Starship](https://starship.rs/) is a fast, lightweight, and customizable cross-platform shell prompt written in Rust. It provides useful information such as the current directory, Git branch, command execution status, and programming language versions.

This guide explains how to install Starship on **Ubuntu 24.04 LTS**, configure it for Bash, and apply the `plain-text-symbols` preset.

## 1. Install prerequisites

Update the package lists and install `curl`, which is required to download the Starship installer:

```bash
sudo apt update
sudo apt install curl
```

## 2. Install Starship

Starship provides an official installation script that automatically detects the operating system and architecture and downloads the appropriate precompiled binary.

Run:

```bash
curl -sS https://starship.rs/install.sh | sh
```

By default, the installer places the Starship executable in `/usr/local/bin`. Administrator privileges may be requested during installation.

### Verify the installation

Check the installed version:

```bash
starship --version
```

Verify the executable location:

```bash
command -v starship
```

Expected output for the default installation:

```text
/usr/local/bin/starship
```

## 3. Configure Bash

Starship must be initialized when a new shell session starts.

Open the Bash configuration file:

```bash
nano ~/.bashrc
```

Add the following line at the end of the file:

```bash
# Initialize Starship prompt
eval "$(starship init bash)"
```

Save the file and reload the configuration:

```bash
source ~/.bashrc
```

Starship should now replace the default Bash prompt.

## 4. Apply the plain-text-symbols preset

Starship provides several predefined presets to customize the appearance of the prompt.

The `plain-text-symbols` preset uses simple text symbols instead of decorative icons, making it suitable for terminal environments where Nerd Fonts are unavailable.

### Create the configuration directory

Starship stores its configuration in `~/.config/starship.toml`.

Create the directory if it does not already exist:

```bash
mkdir -p ~/.config
```

### Generate the configuration

Apply the preset:

```bash
starship preset plain-text-symbols -o ~/.config/starship.toml
```

This command generates a TOML configuration file containing the preset settings.

**Note:** If `~/.config/starship.toml` already exists, the command overwrites its contents. Back up any previous configuration before running it.

### Verify the configuration

Inspect the generated file:

```bash
cat ~/.config/starship.toml
```

Starship automatically reads the configuration whenever it renders the prompt. Restarting the terminal is generally unnecessary.

Additional customization is possible by editing:

```bash
nano ~/.config/starship.toml
```

For other available presets, consult the [official Starship presets documentation](https://starship.rs/presets/).

## 5. Update Starship

When Starship is installed using the official installation script, it is not managed by Ubuntu's APT package manager.

To update Starship, rerun the installation script:

```bash
curl -sS https://starship.rs/install.sh | sh
```

The installer downloads the current release and replaces the existing executable.

Verify the version:

```bash
starship --version
```

The existing configuration file at `~/.config/starship.toml` is preserved.

## 6. Uninstall Starship

To uninstall Starship, first verify its installation location:

```bash
command -v starship
```

If installed in the default directory, remove the executable:

```bash
sudo rm /usr/local/bin/starship
```

Next, open the Bash configuration:

```bash
nano ~/.bashrc
```

Remove the following lines:

```bash
# Initialize Starship prompt
eval "$(starship init bash)"
```

Optionally, remove the Starship configuration:

```bash
rm ~/.config/starship.toml
```

Start a new terminal session to restore the default Bash prompt.

## 7. Troubleshooting

| Problem | Solution |
|---|---|
| `starship: command not found` | Verify the installation directory and ensure it is included in `PATH`. |
| Starship prompt does not appear | Check that `eval "$(starship init bash)"` is present in `~/.bashrc`. |
| Prompt is overwritten | Place Starship initialization after other prompt-related configurations. |
| Preset does not appear | Verify that `~/.config/starship.toml` exists and contains the generated configuration. |
| Permission denied during installation | Ensure the installer can write to its destination directory. |

## 8. Installation summary

The complete installation and configuration procedure is:

1. Install `curl`.
2. Download and install Starship using the official installation script.
3. Add Starship initialization to `~/.bashrc`.
4. Generate the `plain-text-symbols` preset configuration.
5. Verify that the prompt works correctly.

The essential commands are:

```bash
# Install dependencies
sudo apt update
sudo apt install curl

# Install Starship
curl -sS https://starship.rs/install.sh | sh

# Configure Bash
echo 'eval "$(starship init bash)"' >> ~/.bashrc

# Create the configuration directory
mkdir -p ~/.config

# Apply the plain-text-symbols preset
starship preset plain-text-symbols -o ~/.config/starship.toml

# Reload Bash configuration
source ~/.bashrc

# Verify installation
starship --version
```

The configuration persists across terminal sessions and does not require additional fonts or graphical components.

## References

- [Starship Official Website](https://starship.rs/)
- [Starship Installation Guide](https://starship.rs/guide/#step-1-install-starship)
- [Starship Presets](https://starship.rs/presets/)
- [Starship Configuration Reference](https://starship.rs/config/)
- [Starship GitHub Repository](https://github.com/starship/starship)