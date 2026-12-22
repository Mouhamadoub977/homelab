# 09 · Security audit, OS upgrade and reboot (December 2026)

2026-12-21: read-only audit done, 34 packages upgraded, host rebooted on kernel `7.0.0-48-generic`, every service and container came back with the same listening ports. UFW enabled on 2026-12-22 (section 5).

Each command below comes with what it does and, when it combines several parts, what each part does.

## 1. Why this audit

The host is about to run a new workload exposed to the public internet (a local LLM agent API, see [10, Local LLM agent deployment](10-local-llm-agent-deployment.md)). Before exposing anything, the baseline must be known: what listens, what runs, what is out of date, and how to roll back.

Method: **read first, change second, verify third**, one short phase at a time, with a rollback path written before each change.

### Shell notation used below

| Notation | Meaning | Example |
|---|---|---|
| `a \| b` | *Pipe*: the output of `a` becomes the input of `b` | `apt list --upgradable \| cat` |
| `a ; b` | Run `b` after `a`, whatever the result of `a` | `systemctl is-enabled x; systemctl is-active x` |
| `a && b` | Run `b` only if `a` succeeded (exit code 0) | `mkdir -p dir && cd dir` |
| `a \|\| b` | Run `b` only if `a` failed | `cat file \|\| echo "missing"` |
| `> file` | Write the output into `file`, replacing its content (`>>` appends) | `date > snapshot.txt` |
| `2>/dev/null` | Discard error messages | see below |
| `{ a; b; }` | Group commands so that one redirection applies to all of them | `{ date; uname -r; } > file` |
| `$(cmd)` | Replaced by the output of `cmd` | `$(date +%F)` → `2026-12-21` |

**About `2>/dev/null`.** Every process has three standard streams, numbered: `0` input, `1` normal output, `2` error output. `>` redirects stream 1 by default; `2>` redirects stream 2. `/dev/null` is a special file that discards everything written to it. So `2>/dev/null` means "do not show error messages". It is used here only where the error is expected and meaningless (a file that may legitimately not exist, or apt's notice that its command-line output is not a stable interface). It should not be used to hide errors you have not understood.

## 2. Phase 0: read-only audit

None of these commands changes the system.

### Host identity and pending work

```bash
hostnamectl
```
Shows the host name, OS version, kernel and hardware model. First command to run to make sure you are on the machine you think you are on.

```bash
uptime
```
Shows how long the host has been running and the load averages (1, 5 and 15 minutes). A long uptime with pending updates means the running kernel and libraries are old.

```bash
cat /var/run/reboot-required.pkgs 2>/dev/null
```
- `cat` prints a file.
- `/var/run/reboot-required.pkgs` is written by apt when an installed package (kernel, libc, dbus…) only takes effect after a reboot; it lists those packages.
- `2>/dev/null` sends error messages (stream 2) to the void, so nothing is printed if the file does not exist.

### Hardware capacity for a local model

```bash
nproc
```
Number of CPU threads available. LLM inference on CPU scales with it.

```bash
grep -o -m1 'avx2' /proc/cpuinfo
```
- `grep` searches text; `-o` prints only the match; `-m1` stops at the first match.
- `/proc/cpuinfo` is a virtual file describing the CPU.
- AVX2 vector instructions are what makes CPU inference of quantised models usable.

```bash
free -h
```
RAM and swap usage; `-h` means human-readable units (GiB). The column that matters is `available`.

```bash
df -h /
```
Free space on the root file system. A 7B quantised model needs about 5 GB.

### What listens on the network

```bash
sudo ss -tlnp
```
`ss` lists sockets.
- `-t` TCP only;
- `-l` listening sockets only;
- `-n` numeric addresses and ports (no DNS lookup);
- `-p` show the owning process (needs `sudo`).

The `Local Address` column is the key: `127.0.0.1` means local only, `0.0.0.0` or `[::]` means every interface.

```bash
sudo ufw status verbose
```
Firewall state and default policies.

```bash
tailscale version
tailscale serve status
tailscale funnel status
```
Tailscale version, then whether anything is already published inside the tailnet (`serve`) or on the internet (`funnel`).

### Docker

The administrative user is deliberately **not** in the `docker` group: membership of that group is equivalent to root. Docker commands therefore go through `sudo`.

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```
- `docker ps` lists running containers.
- `--format` chooses the columns with a Go template: `{{.Names}}`, `{{.Status}}`, `{{.Ports}}`; `\t` is a tab; `table` adds a header row.

```bash
sudo docker stats --no-stream
```
CPU and memory used by each container; `--no-stream` prints one snapshot instead of refreshing forever.

```bash
sudo docker inspect -f '{{.Name}} {{.HostConfig.RestartPolicy.Name}}' $(sudo docker ps -q)
```
- `$(sudo docker ps -q)` runs first and is replaced by the list of container IDs (`-q` = quiet, IDs only).
- `docker inspect -f '…'` prints, for each one, its name and restart policy.
- `unless-stopped` means the container restarts after a reboot unless it was stopped by hand.

### SSH and services at boot

```bash
systemctl is-enabled ssh tailscaled docker
```
Whether each service starts at boot.

```bash
sudo sshd -T | grep -E 'permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication'
```
- `sshd -T` prints the **effective** SSH server configuration after all files and drop-ins are merged; this is more reliable than reading `sshd_config` by eye.
- `|` (pipe) sends that output to the next command.
- `grep -E 'a|b|c'` keeps only the lines matching one of the alternatives (`-E` = extended regular expressions, which allow `|`).

```bash
ip -6 addr show scope global
```
- `ip addr` lists interface addresses; `-6` IPv6 only.
- `scope global` keeps only addresses routable on the internet, as opposed to link-local `fe80::` addresses.

```bash
apt list --upgradable 2>/dev/null | grep -c upgradable
```
- Lists packages with a newer version.
- `2>/dev/null` hides the notice "apt does not have a stable CLI interface".
- `| grep -c upgradable` counts (`-c`) the lines containing `upgradable`, i.e. one per package, instead of printing them.

```bash
ls /boot/vmlinuz-*
```
Installed kernels. The `*` wildcard is expanded by the shell to every matching file. Two kernels means one can be used as a fallback.

### Findings

| Area | Observation | Assessment |
|---|---|---|
| CPU | AMD Ryzen 5 PRO 6650H, 6 cores / 12 threads, AVX2 (no AVX-512) | Suitable for a quantised 7B model on CPU |
| Memory | ~11 GiB total, ~9.7 GiB available | Room for a 7B model (~5 GB) alongside existing services |
| Disk | ~80 GB free on `/` | Sufficient |
| Containers | Airflow ~1.1 GiB, Silo ~0.2 GiB, PostGIS ~0.02 GiB; all `unless-stopped` | Expected to return after a reboot |
| Docker ports | All published on `127.0.0.1` only | Good: nothing reachable from the LAN or internet |
| SSH policy | `permitrootlogin no`, `pubkeyauthentication yes`, `passwordauthentication no`, `kbdinteractiveauthentication no` | Good |
| SSH at boot | `ssh` service reported `disabled`, but port 22 is held by `systemd` (PID 1) | **Socket activation**: `ssh.socket` listens and starts `sshd` on demand (checked in phase 1) |
| SSH listening | `0.0.0.0:22` and `[::]:22` | Listens on every interface, so the firewall layer matters |
| IPv6 | The host has a **global IPv6 address**; its interface ID is EUI-64 (`…ff:fe…`), i.e. derived from the NIC's MAC address | Exposure test from outside pending; privacy addresses to consider later |
| Firewall | UFW inactive | To activate with physical access |
| Tailscale | No `serve` / `funnel` configuration | Nothing published yet |
| Packages | 34 upgradable; reboot required (kernel, libc6, dbus) | Phase 1 |
| Kernels | `7.0.0-43` (running) and `7.0.0-48` (installed) | `-43` stays as a fallback |

> **Note.** The host's public IPv6 address is deliberately **not** written in this public repository: unlike the private LAN and Tailscale addresses, it is reachable from the internet and it embeds the NIC's MAC address.

#### About SSH socket activation

On recent Ubuntu releases `ssh.service` is `disabled` and `ssh.socket` is `enabled`: systemd owns the listening socket on port 22 and starts `sshd` when a connection arrives. Two consequences:

1. Check `ssh.socket`, not `ssh`, before rebooting remotely.
2. The listening addresses belong to `ssh.socket`. On Ubuntu, a systemd generator translates `Port` and `ListenAddress` from `sshd_config` into socket settings, but only when the units are regenerated: after changing them, run `sudo systemctl daemon-reload` then `sudo systemctl restart ssh.socket`, and check the result with `systemctl cat ssh.socket` and `ss -tlnp`. Restarting `ssh.service` alone does not change where SSH listens.

## 3. Phase 1: upgrade and reboot

### Before

```bash
systemctl is-enabled ssh.socket; systemctl is-active ssh.socket
```
- `is-enabled`: will it start at boot? `is-active`: is it running now?
- `;` runs the second command after the first, whatever the result.
- Expected: `enabled` then `active`. Anything else: **do not reboot remotely**.

Result: `enabled`, `active`.

```bash
mkdir -p ~/audits && { date; uname -r; sudo docker ps; sudo ss -tlnp; } > ~/audits/avant-reboot-$(date +%F).txt
```
- `mkdir -p ~/audits`: create the folder; `-p` = no error if it already exists.
- `&&`: run what follows only if the previous command succeeded.
- `{ …; }`: group several commands so that their outputs can be redirected together (the spaces and the final `;` are required).
- `date; uname -r; …`: timestamp, kernel version, containers, listening ports.
- `>`: write the grouped output into a file (overwriting it).
- `$(date +%F)`: replaced by today's date as `YYYY-MM-DD`, giving one snapshot file per day.

This "before" snapshot is compared with the "after" state.

```bash
sudo apt update
```
Refreshes the package lists from the repositories (Ubuntu, Docker, Tailscale). It installs nothing.

```bash
apt list --upgradable 2>/dev/null | cat
```
Lists what would change. `| cat` disables the pager: without it, long output stops at the first screen (`lines 1-22`); press `q` to leave a pager.

Notable candidates: Docker Engine `29.10.0 → 29.10.2`, containerd `2.4.2 → 2.4.3`, Compose plugin `5.8.0 → 5.8.1`, GnuPG and apt (`resolute-updates`), fwupd `2.1.1 → 2.1.6`, ansible-core.

> `fwupd` is the firmware update **service**. Upgrading the package does not flash any firmware; that only happens with `fwupdmgr update`.

### Upgrade

```bash
sudo apt full-upgrade
```
Installs every available upgrade. Unlike `apt upgrade`, `full-upgrade` may install new dependencies or remove packages when required, which kernel and some library updates need. **Read the summary before answering yes**: if it plans to *remove* `docker-*`, `containerd`, `tailscale` or `openssh-*`, answer `n`.

Upgrading Docker restarts the daemon, so containers stop for a few seconds and come back through their restart policy.

At the end, `needrestart` reported deferred service restarts (dbus, systemd-logind, networkd-dispatcher…): running processes still used old libraries. The reboot resolves this.

### Reboot

```bash
sudo reboot
```
Restarts the host. The SSH session drops; reconnect after about a minute with `ssh homelab`.

### After

```bash
uname -r
```
Running kernel version. Expected `7.0.0-48-generic`. Result: `7.0.0-48-generic`.

```bash
cat /var/run/reboot-required 2>/dev/null || echo "no reboot pending"
```
`||` runs the right-hand command only if the left one fails; here, if the file does not exist, a message is printed instead of nothing. Result: no reboot pending.

```bash
systemctl --failed
```
Units that failed to start. Result: `0 loaded units listed`.

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
sudo ss -tlnp
```
Result: `airflow`, `silo` and `postgis` `Up`, still on `127.0.0.1:8080`, `127.0.0.1:9000-9001`, `127.0.0.1:5433`. Listening sockets identical to the pre-reboot audit, plus Tailscale's *peerapi* bound to the `tailscale0` interface only (random ports, tailnet-only).

Still to record: post-upgrade component versions.
```bash
docker --version; docker compose version; tailscale version
```

### Rollback

If the new kernel does not boot: hold `Esc` (or `Shift`) during boot to open GRUB, choose *Advanced options for Ubuntu*, then the `7.0.0-43` kernel. This requires physical access.

### Side notes

- The login banner reports 1 additional security update available through **Ubuntu Pro (ESM Apps)**, which is free for personal use on up to 5 machines. Not enabled yet.
- The login banner showed **68.5 °C** at a load of 0.55. To watch during sustained CPU inference.

## 4. Lessons

- `disabled` does not always mean "will not start": check for socket activation before rebooting a remote host.
- `full-upgrade` summaries must be read, not confirmed blindly.
- A written "before" snapshot turns "it looks fine" into a verifiable comparison.
- Container restart policies were validated by a real reboot, not assumed.

## 5. Phase 1b: IPv6 exposure and firewall (2026-12-22, at the machine)

UFW was enabled with physical access to the host, with a local console session left open as a fallback that does not depend on the network.

### IPv6 exposure from the internet

From the Mac on a 4G hotspot, with Tailscale disconnected on the Mac:

```bash
ping6 -c 2 2606:4700:4700::1111            # does the hotspot have IPv6? (Cloudflare DNS)
nc -6 -vz -w 5 <server-global-ipv6> 22     # -6 IPv6, -v verbose, -z only test the port, -w 5 timeout
```

Result: the hotspot has IPv6, and port 22 **timed out**. The router already drops unsolicited inbound IPv6. UFW is enabled anyway: the router's settings can change with a firmware update or a reset, and the host should not depend on them.

### Incident: Tailscale turned off on the server

During the test, the commands meant for the Mac were typed in an SSH session **on the server**:

- `tailscale down` without sudo was refused (`prefs write access denied`): a regular user cannot change Tailscale settings. Good default, kept as is (no `tailscale set --operator`).
- `nc -6` to the server's own address answered `succeeded`. Meaningless: the packet never left the machine.
- `sudo tailscale down` then disconnected the server from the tailnet and closed the session. This setting persists across reboots.

Recovery through the LAN path, which is exactly what it is for:

```bash
ssh -i ~/.ssh/id_ed25519_homelab mouhamadou@192.168.1.12   # from the Mac, on the home network
sudo tailscale up                                           # on the server
```

Lesson: check the prompt (`user@host`) before each command, and keep one terminal window per machine.

### UFW rules

Rules had been staged in November; `ufw show added` revealed them, and a broader duplicate added during this session was removed:

```bash
sudo ufw delete allow from 192.168.1.0/24 to any port 22 proto tcp
```
Deleting by rule rather than by number (`ufw delete 4`) avoids removing the wrong rule, since numbers shift after each deletion.

Final state:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)

22/tcp on tailscale0       ALLOW IN    Anywhere          # SSH via Tailscale
22/tcp on enp2s0           ALLOW IN    192.168.1.0/24    # SSH LAN recovery
41641/udp                  ALLOW IN    Anywhere          # Tailscale WireGuard
22/tcp (v6) on tailscale0  ALLOW IN    Anywhere (v6)     # SSH via Tailscale
41641/udp (v6)             ALLOW IN    Anywhere (v6)     # Tailscale WireGuard
```

- SSH is accepted only from Tailscale, or from the LAN over IPv4 on the Ethernet interface.
- `41641/udp` is WireGuard, used by Tailscale for direct peer-to-peer connections. WireGuard never answers a packet that is not authenticated with a known key, so the open port reveals nothing to a scanner.

### Verification

| Check | Command | Result |
|---|---|---|
| SSH via Tailscale | `ssh homelab` from the Mac | Works |
| SSH via LAN | `ssh -i … mouhamadou@192.168.1.12` from the Mac | Works |
| IPv6 SSH from the LAN | `nc -6 -vz -w 5 <server-global-ipv6> 22` from the Mac | Timed out |
| Proof that UFW dropped it | `sudo journalctl -k --since "10 min ago" \| grep 'UFW BLOCK' \| grep 'DPT=22'` | `[UFW BLOCK] IN=enp2s0 … PROTO=TCP … DPT=22 … SYN`, source = the Mac's IPv6, repeated SYN retries |
| Containers | `sudo docker ps` | 3 containers `Up` |
| Local service | `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9000/minio/health/live` | `200` |
| Tailscale path | `tailscale status` | Mac `active; direct`, over IPv6 on port 41641 |

The LAN test matters more than the 4G one: inside the home network the router filters nothing, so a timeout there can only come from UFW. The kernel log shows it explicitly.

The journal command, decomposed: `journalctl -k` reads kernel messages, `--since "10 min ago"` limits the time window, the first `grep` keeps packets blocked by UFW, the second keeps those aimed at port 22 (`DPT` = destination port).

### Host key verified

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
`-l` prints the fingerprint of a key, `-f` names the file. Run on the server's own console:

```text
256 SHA256:GLKeqd/+OECgKVyRNGs1ypDjSSATFLdrnvxpg3yfCGY root@homelab-01 (ED25519)
```

It matches the fingerprint accepted on the Mac at the first connection ([03](03-ssh.md)): the Mac has been talking to the real server from the start.

### Rollback

```bash
sudo ufw disable
```
Turns the firewall off immediately; the rules stay saved. From the local console if no SSH session works.

> Docker inserts its own firewall rules ahead of UFW for published ports, so UFW does **not** protect a port published on `0.0.0.0`. Containers here are protected by their `127.0.0.1` binding, not by UFW.
