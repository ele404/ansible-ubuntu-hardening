# Controls and why

Every setting the playbook applies, and the reason. "Why" matters more than "what": in an interview you will be asked why, not what.

## common — admin user

| Setting | Why |
|---|---|
| Non-root user with sudo | Day-to-day work should not be done as root. sudo leaves an audit trail and can be revoked per user. |
| SSH public key installed | Key auth is stronger than passwords and lets you disable password login safely. |
| Passwordless sudo for the admin | Convenience for automation; the trade-off is that the SSH key becomes the single thing to protect. Change to require a password if you prefer. |
| `visudo -cf` validation | A broken sudoers file leaves you with no sudo. Validating before writing prevents that. |

## firewall — ufw

| Setting | Why |
|---|---|
| Default deny incoming | Only what you explicitly open is reachable. The safe default. |
| Default allow outgoing | The server can still reach package mirrors and services. |
| Open only listed ports | Least exposure. SSH is opened before ufw is enabled, so enabling it does not cut your session. |
| Stop if sshd's real port would be closed | On Ubuntu 22.10 and later sshd listens on the ports of systemd's `ssh.socket`. If none of them is in the list, ufw would block every new SSH connection, so the role stops before changing anything. |

The role only adds rules. A port you remove from `firewall_allowed_tcp_ports` stays open until you delete its rule by hand, for example `sudo ufw delete allow 22/tcp`.

## ssh

| Setting | Why |
|---|---|
| `PermitRootLogin no` | Root over SSH is a single, well-known target for guessing. Log in as a user and use sudo. |
| `PasswordAuthentication no` (if a key is set) | Removes password guessing entirely. Only disabled when a key exists, to avoid lock-out. |
| `PubkeyAuthentication yes` | The intended way in. |
| `MaxAuthTries 4`, `LoginGraceTime 30` | Limit guessing attempts and how long an unauthenticated connection can sit open. |
| `X11Forwarding no` | Not needed on a server; removes an attack surface. |
| `AllowUsers` | Only named users can log in, even if other accounts exist. |
| `ClientAliveInterval/CountMax` | Drop dead sessions. |
| Drop-in named `00-hardening.conf` | sshd keeps the first value it reads, and Ubuntu 24.04 (ISO and cloud images) ships `50-cloud-init.conf` with `PasswordAuthentication yes`. A file sorted after it would be silently ignored. After applying, the role reads the effective settings with `sshd -T` and stops if password authentication is not what it set. |
| `sshd -t` validation, twice | The new drop-in is syntax-checked before it is written, then the complete configuration is checked. If the second check fails, the drop-in is removed and sshd is not reloaded. |

## sysctl — kernel network settings

| Setting | Why |
|---|---|
| `accept_redirects = 0`, `secure_redirects = 0` | ICMP redirects can be used to reroute your traffic through an attacker. |
| `accept_source_route = 0` | Source-routed packets let a sender choose the path; disable it. |
| `rp_filter = 1` | Reverse-path filtering drops spoofed packets arriving on the wrong interface. |
| `log_martians = 1` | Log packets with impossible source addresses: useful signal. |
| `tcp_syncookies = 1` | Survive SYN flood attempts. |
| `icmp_echo_ignore_broadcasts = 1` | Do not answer broadcast pings (smurf amplification). |
| `ip_forward = 0` | This is a server, not a router; do not forward packets between interfaces. **On a host that runs Docker or Kubernetes, set `sysctl_allow_forwarding: true`**: containers need forwarding, and with `0` they lose their network. |

## updates — unattended-upgrades

| Setting | Why |
|---|---|
| Automatic security updates | Most compromises use known, already-patched bugs. Applying security updates automatically closes that window. |
| Auto-reboot (optional, off by default) | Some updates (kernel) need a reboot to take effect. Turn it on with a maintenance-window time if the server can reboot unattended. |
| Remove unused kernels/deps | Keeps disk usage and attack surface down. |

## auditd

| Setting | Why |
|---|---|
| Watch `/etc/passwd`, `group`, `shadow` | Detect account changes after the fact. |
| Watch `/etc/sudoers*` | Detect privilege changes. |
| Watch `/etc/ssh/sshd_config*` | Detect tampering with SSH access. |
| Watch `/etc/audit/` | Detect attempts to disable auditing itself. |

auditd does not prevent anything; it records, so that after an incident you can reconstruct what happened. It is the host-level counterpart to the CloudTrail analysis in my aws-security-audit tool.

## Changing the SSH port

On Ubuntu 20.04 and 22.04, set `ssh_port` (the firewall list follows it) and run the playbook: sshd moves to the new port when it is reloaded at the end of the run.

On Ubuntu 22.10 and later, 24.04 included, sshd is started by systemd's `ssh.socket`. The `Port` line only takes effect after `systemctl daemon-reload` and `systemctl restart ssh.socket` (or a reboot), and the playbook does not run them. To move to port 2222, for example:

1. Set `ssh_port: 2222` and keep the current port open for this run: `firewall_allowed_tcp_ports: ["22", "2222"]`.
2. Run the playbook, with a second SSH session open.
3. On the server: `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`.
4. From your PC, open a new session on the new port: `ssh -p 2222 <admin_user>@<host>`.
5. Only when that works: `sudo ufw delete allow 22/tcp`, remove `"22"` from the list, and add `ansible_port=2222` to `inventory.ini` for later runs.

On Ubuntu 20.04 and 22.04 the last step applies too: delete the old rule and set `ansible_port`.

## Going back

There is no undo playbook. A snapshot taken before the first run is the only complete way back; without one, from the console or a session that is still open:

| Role | To undo it |
|---|---|
| `ssh` | `sudo rm /etc/ssh/sshd_config.d/00-hardening.conf`, then `sudo sshd -t && sudo systemctl reload ssh` |
| `firewall` | `sudo ufw disable` (the rules stay, inactive) |
| `sysctl` | `sudo rm /etc/sysctl.d/60-hardening.conf` and reboot: values already loaded do not go back by themselves |
| `auditd` | `sudo rm /etc/audit/rules.d/hardening.rules`, then `sudo augenrules --load` |
| `updates` | Overwrites `/etc/apt/apt.conf.d/20auto-upgrades` and `50unattended-upgrades`: copy them first if you had changed them |
| `common` | Last, and only after another user can log in and use sudo: remove `/etc/sudoers.d/90-<admin_user>`, then the user |

Undo `ssh` first: it is the one that decides who gets in (`AllowUsers`). These steps follow from the files each role writes; they have not been tried on a real machine.

## What is deliberately left out

- No automatic password policy via PAM (pwquality): it interacts with how users are managed and is easy to get wrong; left as a conscious choice.
- No file integrity monitoring (AIDE): useful but heavier; a candidate for a future role.
- No fail2ban: disabling password auth removes most of what fail2ban defends against, so it is lower priority here.
