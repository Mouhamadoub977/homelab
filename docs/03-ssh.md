# 03 · SSH hardening

Administration of `homelab-01` from the Mac: key authentication only, no root login, no password, through Tailscale.

```mermaid
flowchart LR
    Client["MacBook Air\nEd25519 private key"]
    VPN["Tailscale"]
    Host["homelab-01\nOpenSSH, authorized public key"]
    Client -->|"SSH, TCP 22"| VPN
    VPN --> Host
```

| Control | State |
|---|---|
| Admin account | `mouhamadou` |
| Client key | Dedicated Ed25519 pair, passphrase-protected, private key on the Mac only |
| Password authentication | Off |
| Keyboard-interactive authentication | Off |
| Root login | Off |
| Remote path | Tailscale, works from outside the home network |

## Server side

The policy lives in its own drop-in file, so that package upgrades never overwrite it:

```text
/etc/ssh/sshd_config.d/00-homelab-hardening.conf
```

```sshconfig
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

**Trap met during setup.** cloud-init had created `50-cloud-init.conf` with `PasswordAuthentication yes`. For most options OpenSSH keeps the **first** value it reads, and drop-ins are read in alphabetical order. Naming the file `00-…` makes it win. The only reliable check is the effective configuration, not the files:

```bash
sudo sshd -t        # syntax check; silent when the configuration is valid
sudo sshd -T        # effective configuration after merging every file
```

### Socket activation

On this Ubuntu release, systemd listens on port 22 (`ssh.socket`) and starts `sshd` when a connection arrives. That is why `systemctl is-enabled ssh` answers `disabled` while SSH works.

```ini
# systemctl cat ssh.socket
ListenStream=0.0.0.0:22
ListenStream=[::]:22
BindIPv6Only=ipv6-only
```

To change the port or the listening address: edit `Port` / `ListenAddress` in `sshd_config`, then `sudo systemctl daemon-reload` and `sudo systemctl restart ssh.socket`. A systemd generator turns those settings into socket settings; restarting `ssh.service` alone changes nothing.

```bash
systemctl is-enabled ssh.socket
systemctl cat ssh.socket
sudo ss -tlnp | grep ':22'
```

**Before any SSH change:** keep the current session open, test a new login in another terminal, close the old one only when it works.

## Client side (macOS)

```sshconfig
Host homelab
    HostName 100.80.166.89
    User mouhamadou
    IdentityFile ~/.ssh/id_ed25519_homelab
    IdentitiesOnly yes      # offer only this key, not every key of the agent
    AddKeysToAgent yes
    UseKeychain yes         # passphrase stored in the macOS Keychain
```

```bash
chmod 600 ~/.ssh/config                                   # readable by me only; ssh refuses a looser file
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_homelab    # load the key, keep the passphrase in Keychain
ssh-add -l                                                # keys loaded in the agent
```

The fingerprint shown by `ssh-add -l` is the **client** key's, not the server's.

## Tests

| Test | Command | Result |
|---|---|---|
| Syntax | `sudo sshd -t` | OK |
| Effective policy | `sudo sshd -T` | Settings above |
| Key login | `ssh homelab` | Works |
| Password only | `ssh -o PubkeyAuthentication=no homelab` | `Permission denied (publickey)` |
| From outside | `ssh homelab` on a 4G hotspot | Works |
| Agent | `ssh-add -l` | Key loaded |
| Socket | `systemctl is-enabled ssh.socket` | `enabled` |

## Server host key

On first connection, SSH shows the server's host key fingerprint and stores it in `known_hosts`. The Tailscale endpoint presented:

```text
SHA256:GLKeqd/+OECgKVyRNGs1ypDjSSATFLdrnvxpg3yfCGY  (ED25519)
```

I accepted it without comparing it to the console. The proper check, from the server's own screen:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

A changed host key later on means something to investigate, never something to accept automatically.

## Mistakes made along the way

- **Wrong machine.** I ran an `ssh -i ~/.ssh/id_ed25519_homelab …` command from the Ubuntu shell. The key only exists on the Mac, so: `Permission denied (publickey)`. Read the prompt before typing. Never copy the private key to the server to "fix" this.
- **Missing alias.** `ssh homelab` failed with a name resolution error because `~/.ssh/config` did not exist yet.
- **`Broken pipe`** once on the LAN, at the very beginning; the next attempt worked. Cause unknown, not seen again.

## To do

- UFW: SSH allowed from `tailscale0` and the LAN only ([09](09-maintenance-audit-upgrade.md)).
- Verify the host key from the console.
- Review the Tailscale ACLs and authorised devices.
- SSH login alerts.
- Manage this configuration with Ansible.
