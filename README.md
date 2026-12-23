# ansible-ubuntu-hardening

An Ansible playbook that applies a baseline of security settings to an Ubuntu Server (20.04 / 22.04 / 24.04): an admin user with SSH keys, a firewall, hardened SSH, kernel network settings, automatic security updates, and auditd. Every setting has a comment explaining why.

It connects to my ITS coursework ("Linux Server: hardening base") and is the configuration-management counterpart to the Terraform baseline: Terraform builds the server, Ansible hardens what runs on it.

> **Hardening SSH can lock you out.** This playbook is built not to, but read [the lock-out section](#not-locking-yourself-out) before the first real run, and keep a second SSH session open while you apply it.

## What it does

| Role | Changes |
|---|---|
| `common` | Creates a non-root admin user with your SSH key and passwordless sudo |
| `firewall` | ufw: default deny inbound, allow outbound, open only listed ports |
| `ssh` | Disables root login and (if a key is set) password auth; strong SSH options; validates the config before applying |
| `sysctl` | Network kernel settings against spoofing, redirects and SYN floods |
| `updates` | unattended-upgrades for security patches, optional auto-reboot |
| `auditd` | Installs auditd and watches accounts, sudoers, SSH config |

Full list of every setting and its reason in [docs/controls.md](docs/controls.md).

## Requirements

- Ansible (ansible-core 2.14+) on your machine
- The `ansible.posix` and `community.general` collections: `ansible-galaxy collection install -r requirements.yml`
- An Ubuntu target you can already SSH into
- Python 3 on the target (standard on Ubuntu Server)

## Use it

1. **Set your values** in `group_vars/all.yml`. The important ones:
   - `admin_user`: the non-root user to create.
   - `admin_ssh_public_key`: **your** SSH public key. Without it, password auth is kept (so you are not locked out).
   - `ssh_port`, `firewall_allowed_tcp_ports`: adjust if needed. To move SSH to another port, follow [Changing the SSH port](docs/controls.md#changing-the-ssh-port): on Ubuntu 22.10 and later it needs one manual step.
   - `sysctl_allow_forwarding`: set it to `true` if the machine runs Docker or Kubernetes.
2. **Set the target** in `inventory.ini` (copy `inventory.example.ini`). For the first run, `ansible_user` is the user you can already log in as.
3. **Dry run first:**
   ```
   ansible-playbook -i inventory.ini playbook.yml --check --diff
   ```
   `--check` changes nothing and `--diff` shows what would change. Read it.
4. **Apply**, with a second SSH session open as a safety net:
   ```
   ansible-playbook -i inventory.ini playbook.yml
   ```
5. **Verify** you can open a *new* SSH session as the admin user with your key before you close the safety-net session.
6. **For every later run, connect as the admin user**: set `ansible_user` to the value of `admin_user` in `inventory.ini`. After the first run `AllowUsers` lets only that user in over SSH, so the machine's original user (for example `ubuntu`) is refused.

## Not locking yourself out

Hardening SSH is where people lock themselves out of a server. This playbook has six guards:

- **Order:** `common` creates the admin user and installs your key *first*; `firewall` opens the SSH port *before* enabling ufw; `ssh` runs after both.
- **The firewall never closes the port sshd is really listening on.** On Ubuntu 22.10 and later (24.04 included) sshd is started by systemd's `ssh.socket`, and a new `Port` only takes effect after `systemctl daemon-reload` and a restart of the socket. If none of the ports the socket listens on is in `firewall_allowed_tcp_ports`, the playbook stops before touching ufw.
- **Password auth is only disabled if a key is set.** If `admin_ssh_public_key` is empty, the playbook keeps password login and prints a warning, instead of leaving you with no way in.
- **The SSH config is validated twice** with `sshd -t`: the new file on its own before it is written, then the complete configuration. If the complete check fails, the new file is removed and sshd is not reloaded, so a broken config is never loaded.
- **sshd is reloaded, not restarted**, so existing sessions stay alive.
- **The result is checked, not assumed.** The settings live in `00-hardening.conf` so they are read before `50-cloud-init.conf`, which on Ubuntu 24.04 turns password login back on. After applying, the role asks sshd for its effective settings (`sshd -T`) and stops if password authentication is not what it set.

Even so: dry-run first, and keep a second session open the first time. On a machine you care about, take a snapshot: it is the only complete way back. How to undo each role by hand is in [docs/controls.md](docs/controls.md#going-back).

## Idempotence

Running the playbook twice should report no changes the second time. That is the point of configuration management, and `--check` lets you confirm it before and after.

## Testing

What has been run (ansible-core 2.22, ansible.posix 2.2, community.general 14.1):

- `yamllint .`, `--syntax-check` and `ansible-lint`: clean, and ansible-lint passes its strictest profile (`production`).
- The three templates rendered with the real role variables, and the sudoers line checked with `visudo -c`.
- A `--check --diff` run against an Ubuntu 24.04 host, up to the first task that needs packages from the Ubuntu archive (which that host could not reach).

That run found two real problems, both fixed: the first `--check` run stopped at the SSH key task (the admin user does not exist yet in check mode), and `ansible.cfg` used an output plugin that community.general 12 removed. Reading the result also turned up the `50-cloud-init.conf` issue described above.

What has **not** been run: a real apply on an Ubuntu VM, so `sshd -t` on the rendered config, ufw and auditd have not been exercised on a target. To repeat the checks:

```
pip install -r .github/requirements-ci.txt                        # the exact versions the CI uses
ansible-galaxy collection install -r .github/requirements-collections.yml
yamllint .
ansible-playbook --syntax-check -i inventory.example.ini playbook.yml
ansible-lint
```

The best next test is `--check`, then a real apply, against a throwaway Ubuntu VM (Multipass or a cloud instance you destroy after), followed by `sudo sshd -T | grep -i passwordauthentication` from a second session.

## Scope and limits

- Ubuntu only. It asserts the target is Ubuntu and stops otherwise.
- A baseline, not a full CIS benchmark. It covers the settings that matter most and that you can explain, not every control.
- It does not manage application configs, TLS certificates, or intrusion detection beyond auditd.
- auditd rules are a small, readable set, not an exhaustive policy.

## License

MIT, see [LICENSE](LICENSE).
