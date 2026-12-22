---
icon: material/screwdriver
---

# AMD Vivado 2025.2.1 - Ubuntu 24.04 Installation Guide

This guide describes how to install and configure **AMD Vivado 2025.2.1** on Ubuntu 24.04 LTS, including software dependencies, FPGA programming cable drivers, and shell environment configuration.

**System requirements and configuration:**

- **Operating system:** Ubuntu 24.04 LTS (64-bit)
- **Vivado version:** 2025.2.1
- **Installation directory:** `/opt/Xilinx`
- **Vivado executable directory:** `/opt/Xilinx/2025.2.1/Vivado/bin`

## 1. Download Vivado

Download the **AMD Unified Installer for FPGAs & Adaptive SoCs 2025.2.1** for Linux from the official AMD website:

https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2025-2.html

Select the Linux `.bin` installer.

For example:

```text
FPGAs_AdaptiveSoCs_Unified_SDI_2025.2.1_0320_0604_Lin64.bin
```

The web installer requires an internet connection and an AMD account to download the selected components.

## 2. Prepare the installation directory

By Linux convention, `/opt` is used for optional third-party software installed outside the system package manager.

Create the installation directory:

```bash
sudo mkdir -p /opt/Xilinx
```

Assign ownership of the directory to the current user:

```bash
sudo chown "$USER:$(id -gn)" /opt/Xilinx
```

Verify permissions:

```bash
ls -ld /opt/Xilinx
```

The `chown` command allows the graphical installer to write to `/opt/Xilinx` without administrator privileges.

**Note:** The command changes ownership of `/opt/Xilinx` itself, not its existing contents. For an existing installation, review directory permissions before making modifications.

## 3. Install Vivado

Navigate to the directory containing the downloaded installer:

```bash
cd ~/Downloads
```

Make the installer executable:

```bash
chmod +x FPGAs_AdaptiveSoCs_Unified_SDI_2025.2.1_0320_0604_Lin64.bin
```

Launch the graphical installer:

```bash
./FPGAs_AdaptiveSoCs_Unified_SDI_2025.2.1_0320_0604_Lin64.bin
```

Follow the installation wizard:

1. Sign in using an AMD account.
2. Select the download-and-install workflow.
3. Select the required Vivado edition.
4. Select only the FPGA device families needed for development.
5. Set the installation destination to obtain `/opt/Xilinx/2025.2.1/Vivado`.
6. Review the installation summary and disk-space requirements.
7. Complete the installation.

**Important:** Avoid running the graphical installer with `sudo` if the destination directory is already writable by the current user.

## 4. Install required libraries

Vivado may require Linux libraries that are not installed by default.

For Vivado 2023.2 and newer, AMD provides the `installLibs.sh` script to help install the required dependencies.

After completing the main installation, run:

```bash
cd /opt/Xilinx/2025.2.1/Vivado/scripts
sudo ./installLibs.sh
```

The script checks and installs supported dependencies required by Vivado.

If installation fails because of missing libraries before Vivado has been installed, use the `installLibs.sh` script from an extracted **Single File Download (SFD)** installation image, following AMD's instructions.

Do not manually install obsolete packages from unrelated Ubuntu releases simply to satisfy dependencies.

**References:**

- [AMD Vivado Installation and Licensing Guide — UG973](https://docs.amd.com/r/2025.2-English/ug973-vivado-release-notes-install-license)
- [AMD Answer Record 76616 — Missing Linux Libraries](https://adaptivesupport.amd.com/s/article/76616?language=en_US)

## 5. Install FPGA programming cable drivers

To communicate with FPGA development boards through USB/JTAG, install the Vivado cable drivers.

Navigate to the driver installation directory:

```bash
cd /opt/Xilinx/2025.2.1/Vivado/data/xicom/cable_drivers/lin64/install_script/install_drivers
```

Run the installation script:

```bash
sudo ./install_drivers
```

These drivers are used by Vivado Hardware Manager to communicate with supported FPGA programming cables and development boards.

After installation, disconnect and reconnect the FPGA board if necessary.

**Note:** The cable-driver installation is separate from `installLibs.sh`. The former configures USB/JTAG access, while the latter handles software library dependencies.

## 6. Configure the shell environment

Vivado provides a shell script that configures the required environment variables and executable search paths.

Load the environment in the current terminal:

```bash
source /opt/Xilinx/2025.2.1/Vivado/settings64.sh
```

This makes commands such as `vivado` available without specifying their absolute paths.

### Optional: Configure Vivado automatically

To load Vivado whenever a new Bash terminal is opened, edit:

```bash
nano ~/.bashrc
```

Add the following lines:

```bash
# AMD Vivado 2025.2.1
source /opt/Xilinx/2025.2.1/Vivado/settings64.sh
```

Apply the changes:

```bash
source ~/.bashrc
```

If multiple Vivado versions are installed, it may be preferable to load the desired version manually rather than automatically.

## 7. Verify the installation

Check that the Vivado executable is available:

```bash
command -v vivado
```

Check the installed version:

```bash
vivado -version
```

Verify the environment variable:

```bash
echo "$XILINX_VIVADO"
```

Launch Vivado:

```bash
vivado
```

The Vivado graphical interface should open.

### Verify FPGA connectivity

Connect a supported FPGA development board through USB.

Check whether Ubuntu detects the connected USB device:

```bash
lsusb
```

Then open Vivado Hardware Manager and attempt to connect to the hardware target.

USB detection alone does not guarantee successful JTAG communication. Both cable-driver configuration and hardware communication must be verified.

## 8. Troubleshooting

| Problem | Solution |
|---|---|
| `vivado: command not found` | Source `settings64.sh` and verify the installation path. |
| Missing shared libraries | Run `installLibs.sh` and inspect any reported errors. |
| Installer fails because of missing libraries | Follow AMD's instructions for running `installLibs.sh` from an extracted SFD image. |
| Permission denied during installation | Verify ownership and permissions of `/opt/Xilinx`. |
| FPGA board is not detected | Check `lsusb`, cable drivers, USB connectivity, and Hardware Manager. |
| Vivado GUI fails to launch | Inspect terminal error messages and required graphical libraries. |
| Installation fails unexpectedly | Inspect installer logs under `~/.Xilinx/xinstall/`, if available. |

## 9. Installation summary

The recommended installation sequence is:

1. Download the AMD Vivado 2025.2.1 Linux installer.
2. Prepare `/opt/Xilinx` and configure directory permissions.
3. Run the graphical installer.
4. Install missing library dependencies if required.
5. Install FPGA programming cable drivers.
6. Configure the shell environment using `settings64.sh`.
7. Verify the Vivado installation and FPGA connectivity.

## References

- [AMD Vivado 2025.2 Downloads](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2025-2.html)
- [Vivado Release Notes, Installation, and Licensing — UG973](https://docs.amd.com/r/2025.2-English/ug973-vivado-release-notes-install-license)
- [AMD Answer Record 76616 — Linux Library Dependencies](https://adaptivesupport.amd.com/s/article/76616?language=en_US)
- [AMD Answer Record 63794 — Ubuntu Requirements](https://adaptivesupport.amd.com/s/article/63794)