# 01 · Installation and storage layout

`homelab-01` is a GMKtec M8 mini-PC that replaced its original Windows 11 with Ubuntu Server 26.04.1 LTS. It is the first node of the platform: no redundancy and no automated rebuild yet. Both become necessary when the next nodes join.

## Hardware

| Component | Value |
|---|---|
| Model | GMKtec M8 |
| CPU | AMD Ryzen 5 PRO 6650H, 6 cores / 12 threads |
| Memory | 16 GB LPDDR5-6400 (4 × 4 GB) |
| Storage | 512 GB NVMe SSD |
| Network | 2 × Realtek 2.5 GbE, MediaTek MT7922 Wi-Fi |
| Graphics | Integrated AMD Radeon 680M |
| Virtualisation | AMD-V enabled |

Ubuntu only sees about 11.9 GiB of the 16 GB: the integrated GPU reserves 3 GiB of VRAM (`amdgpu` reports 3072 MiB), and the firmware keeps a little more. This matters when sizing workloads: plan with 11 GiB, not 16.

Commands to rebuild this inventory:

```bash
lscpu                                   # CPU model, cores, threads, flags
free -h                                 # usable RAM
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
ip -br link                             # network interfaces, brief format
sudo dmidecode -t system -t memory      # model and memory modules from the firmware
```

## Installation

- Ubuntu Server 26.04.1 LTS AMD64 image written to a USB stick with Rufus, UEFI boot (`F7` opens the boot menu on the M8).
- Standard server profile (not minimised), English locale, French keyboard, official mirror, no proxy.
- Ubuntu Pro skipped, OpenSSH Server selected, no extra snaps.

The installation was done by hand. Automating it (autoinstall or an Ansible baseline) is on the roadmap.

## Storage: LVM with free space kept aside

Guided partitioning with LVM, volume group `ubuntu-vg`:

| Volume | Size | Use |
|---|---:|---|
| `/boot/efi` | 1 GB | UEFI boot files |
| `/boot` | 2 GB | Kernels |
| `/` | 100 GB | Root file system |
| Free extents in `ubuntu-vg` | ~374 GB | Kept for future volumes |

The root volume is deliberately small. The free space will become dedicated logical volumes for container data and databases, so that a full database cannot fill `/` and stop the system. LVM makes that possible without repartitioning; it is not a backup.

State on 2026-11-10: disk 476.9 GiB, `ubuntu-vg` 473.89 GiB, root 100 GiB, 373.89 GiB free.

```bash
lsblk -f                  # disks, partitions and file systems
df -hT                    # usage per mounted file system, with its type
sudo pvs; sudo vgs        # LVM physical volumes and volume groups
sudo lvs -a -o +devices   # logical volumes and the disks behind them
```

## Identity and first access

| Setting | Value |
|---|---|
| Hostname | `homelab-01` |
| Admin account | `mouhamadou` |
| Interface | `enp2s0`, Cat 6 to the home router |
| LAN IPv4 | `192.168.1.12` (DHCP, no reservation yet) |

Password SSH was enabled only for the first login. It was then replaced by key authentication and the hardening described in [03](03-ssh.md).

## Checks after installation

| Check | Command | Result |
|---|---|---|
| Identity | `hostname`, `whoami` | `homelab-01`, `mouhamadou` |
| Network | `ip -br addr` | `enp2s0` up with its IPv4 |
| Packages | `apt update` | Mirror reachable |
| Updates | `apt full-upgrade` | Applied |
| Boot | reboot, then `systemctl --failed` | 0 failed units after the Netplan fix ([02](02-networking.md)) |
| Remote access | SSH through Tailscale from another network | Works |

The login banner later reported three devices with firmware updates available (`fwupdmgr get-upgrades` lists them). Not handled yet.

## To do

- Allocate logical volumes for Docker and databases.
- Backups with a tested restore.
- Review the pending firmware updates.
- Enable the firewall ([09](09-maintenance-audit-upgrade.md)).
- Make the base configuration reproducible with Ansible.
