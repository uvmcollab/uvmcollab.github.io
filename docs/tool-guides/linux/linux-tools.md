---
icon: material/screwdriver
---

# Linux Workstation

!!! warning

    The information on this page applies to **VCS Version X-2025.06-SP2**.  Flag behavior and availability may change in other releases.

!!! note
    Access to Synopsys documentation requires a valid SolvNetPlus account and license.

For up-to-date definitions, refer to the official Synopsys documentation on SolvNetPlus:


### Update and Upgrage

```bash
sudo apt update && sudo apt upgrade
```

## Install basic tools

```bash
sudo apt install vim
sudo apt install curl
```

## Configura Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
Check if everything is working as spected

```bash
systemctl is-enabled tailscaled
systemctl is-active tailscaled
tailscale status
```


sudo apt install make
sudo apt install git
sudo apt install g++
sudo apt install libtinfo6 libncurses6
cat /etc/os-release

sudo apt install tar
sudo apt install gzip
sudo apt install gcc
sudo apt install g++
sudo apt install make
sudo apt install build-essential
sudo apt install python3-pip

sudo apt-get install xclip

## Install starship

curl -sS https://starship.rs/install.sh | sh
in bashrc
eval "$(starship init bash)"
starship preset plain-text-symbols -o ~/.config/starship.toml


## Install EDA tools

```bash
sudo apt install ngspice
```

## Reference Material

### Starship

- [Startship website](https://starship.rs)
- [Startship installation guide](https://starship.rs/guide/)

### Tailscale

- [Tailscale website](https://tailscale.com) 
- [Tailscale installation guide](https://tailscale.com/docs/install) 

### Ngspice

- [Ngspice website](https://ngspice.sourceforge.io)
- [Ngpice user manual](https://ngspice.sourceforge.io/docs/ngspice-47-manual.pdf)
- [Ngspice Tutorials](https://ngspice.sourceforge.io/tutorials.html#)

