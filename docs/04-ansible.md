# 04 · Ansible: inventory, audit and privilege escalation

2026-11-18. The controller is the MacBook Air (Ansible Core 2.18.7), the target is `homelab-01`. Ansible connects with the same SSH alias and key as a manual login, so everything runs from the Mac.

## Commands

```bash
ssh homelab "hostname"
ansible all -i 'homelab,' -m ansible.builtin.ping
ansible-inventory -i ansible/inventory/hosts.yml --graph
ansible all -i ansible/inventory/hosts.yml -m ansible.builtin.ping
ansible-playbook -i ansible/inventory/hosts.yml ansible/playbooks/system-audit.yml -K
```

Results: `homelab-01`, `pong`, then `ok=7 changed=0 unreachable=0 failed=0 skipped=1`. The playbook only reads: OS, host, CPU, RAM, interface names and UFW status (`inactive`). The task printing "UFW active" is skipped because its `when` condition is false, hence `skipped=1`.

## sudo-rs interaction

Ubuntu 26.04 uses `sudo-rs` (the Rust rewrite) by default: `update-alternatives` points `sudo` to `/usr/lib/cargo/bin/sudo`. It works in an interactive shell, but Ansible `become` timed out: it did not recognise the password prompt. The classic implementation is still installed as `/usr/bin/sudo.ws`:
```bash
ansible homelab -i ansible/inventory/hosts.yml \
  -m ansible.builtin.command -a 'id -un' -b -K \
  -e 'ansible_become_exe=/usr/bin/sudo.ws'
```

Result: `root`. The setting now lives in the inventory (`ansible_become_exe: /usr/bin/sudo.ws` for this host), so `-b -K` works without `-e`, and the system-wide sudo choice of Ubuntu stays untouched.

The inventory only contains the path of the SSH key. Keys, passwords and secret variables are not in Git (Ansible Vault is on the list).

## Key concepts

- `hosts` targets hosts/groups; `gather_facts` reads system attributes.
- `become: true` requests privilege escalation to root by default; `-K` prompts locally for the become password.
- `register` captures command output including `stdout` and `rc`.
- `changed_when: false` changes *reporting*, not actual command effects.
- `when` prevents execution when its expression is false; that task is `skipped`.
- Quote a YAML `when` value containing `Status: active`, e.g. `when: 'ufw_result.stdout | trim == "Status: active"'`.

Next: host and group variables, roles, handlers, Vault, idempotence tests, CI. The firewall will be enabled by hand first, with physical access ([09](09-maintenance-audit-upgrade.md)), then described in a role.
