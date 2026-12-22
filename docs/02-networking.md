# 02 · Network and remote access

One host on a home router, administered from a MacBook Air through Tailscale. Nothing is forwarded on the router.

```mermaid
flowchart LR
    Mac["MacBook Air\nSSH client + Tailscale"]
    Tailnet["Tailscale"]
    Server["homelab-01"]
    Router["Home router\nDHCP, internet gateway"]

    Mac -->|"SSH, TCP 22"| Tailnet
    Tailnet -->|"tailscale0"| Server
    Router -->|"Ethernet, enp2s0"| Server
```

| Parameter | Value |
|---|---|
| Wired interface | `enp2s0` (the second port, `eno1`, is unplugged) |
| LAN | `192.168.1.12/24`, gateway and DNS `192.168.1.254`, DHCP |
| Tailscale | `100.80.166.89` |
| Admin client | MacBook Air, Tailscale `100.104.23.26` |

The LAN address comes from DHCP and could change: a reservation on the router is still to do.

Netplan writes the configuration, `systemd-networkd` applies it. `tailscale0` resolves tailnet names through `100.100.100.100`.

```bash
ip -br addr              # addresses per interface, one line each
ip route                 # routing table, including the default gateway
networkctl list          # interfaces as seen by systemd-networkd
sudo netplan get         # merged Netplan configuration
resolvectl status        # DNS servers per interface
```

## Incident: `systemd-networkd-wait-online` failed at boot

**Symptom.** After installation, `systemctl --failed` showed `systemd-networkd-wait-online.service`. The network worked.

**Cause.** Netplan also configured DHCP on the unplugged `eno1`. At boot, the service waits for every configured interface to come online, so it waited for a cable that is not there, then timed out.

**Fix.** Mark the unused interface as optional:

```yaml
ethernets:
  eno1:
    optional: true
```

`optional: true` only removes the interface from the boot-time wait; it does not disable it. After `sudo netplan apply` and a reboot, `systemctl --failed` showed no failed unit.

Lesson: check interface names on the host before editing Netplan. An earlier hardware note called the second port `enp1s0`; the real name was `eno1`.

```bash
systemctl status systemd-networkd-wait-online.service --no-pager
systemctl --failed
```

## Remote access with Tailscale

Tailscale runs on the server and on the Mac. SSH goes through the tailnet:

```bash
ssh homelab
```

The `homelab` alias in `~/.ssh/config` points to the Tailscale address and selects the dedicated key ([03](03-ssh.md)). It works from outside the home network, for example on a 4G hotspot.

Tailscale is the network path; SSH still checks the key. Losing one layer does not open the other.

### How the traffic is routed

Tailscale adds a policy routing rule that sends tailnet traffic to routing table `52`:

```bash
ip rule show                 # rules that choose a routing table
ip route show table 52       # Tailscale routes, through tailscale0
tailscale status             # peers and how they connect
tailscale ping 100.104.23.26 # direct or relayed path to the Mac
```

During tests the Mac and the server connected directly (peer-to-peer WireGuard). When a direct path is impossible, Tailscale falls back to its DERP relays, which only see encrypted traffic.

## Firewall and exposure, audit of 2026-11-10

- UFW inactive. The only nftables rules are the ones Tailscale manages; the `INPUT` policy is `accept`. (UFW enabled since 2026-12-22, see [09](09-maintenance-audit-upgrade.md).)
- SSH listens on `0.0.0.0:22` and `[::]:22` through `ssh.socket`.
- No port forwarding on the router.

Listening on every interface does not mean reachable from the internet: the router filters inbound IPv4. **IPv6 is different**: the host has a public IPv6 address, and whether the router filters inbound IPv6 still has to be tested from outside ([09](09-maintenance-audit-upgrade.md)).

Rule for any change on the access path: keep a working session open, and test a new connection before closing it.

## Quick diagnostics

| Question | Command |
|---|---|
| Addresses | `ip -br addr` |
| Routes | `ip route` |
| DNS | `resolvectl status` |
| Link state | `networkctl status enp2s0` |
| Failed units | `systemctl --failed` |
| Tailscale daemon | `systemctl is-active tailscaled` |
| Peers | `tailscale status` |
| Effective SSH policy | `sudo sshd -T` |

## To do

- DHCP reservation on the router.
- Review the Tailscale access policy (ACLs).
- Monitoring of link, VPN and SSH.
