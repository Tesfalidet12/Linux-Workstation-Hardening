# Linux Server Hardening Lab (auditd, UFW, Fail2Ban & SSH)

**Repository Description:** Hands-on Ubuntu 26.04 LTS server hardening lab covering CIS-aligned `auditd` logging, UFW firewall configuration, Fail2Ban brute-force protection tested with Hydra, and Ed25519 key-only SSH hardening.

**GitHub Topics:** `linux-security` `server-hardening` `auditd` `ufw` `fail2ban` `ssh-hardening` `ubuntu` `cybersecurity` `homelab` `cis-benchmark`

---

## Project Overview

This repository documents a step-by-step Linux server hardening lab performed on an Ubuntu 26.04.1 LTS virtual machine (`192.168.13.138`). The goal was to secure the server using four practical defense layers:

1. **System Auditing (`auditd`)** using CIS-aligned rules to track privilege, time, locale, and account changes.
2. **Host Firewall (`UFW`)** enforcing a default-deny inbound policy with only SSH (`22/tcp`) permitted.
3. **Automated Intrusion Prevention (`Fail2Ban`)** integrated with UFW and tested against a live Hydra SSH brute-force attack.
4. **SSH Hardening (`sshd`)** enforcing Ed25519 public-key authentication and disabling root and password logins.

![Server Hardening Workflow](diagrams/hardening-workflow.png)
*Overview of the four-stage Ubuntu server hardening workflow completed in this lab.*

---

## Lab Environment

| Role | System | IP Address | Purpose |
| :--- | :--- | :--- | :--- |
| **Target Server** | Ubuntu 26.04.1 LTS (`tescrypt-server`) | `192.168.13.138` (`ens33`) | Hardened server running `auditd`, `ufw`, `fail2ban`, and `sshd` |
| **Client / Attacker** | Linux Host (`Tescrypt`) | `192.168.13.1` | SSH administration, Ed25519 key generation, and Hydra brute-force testing |

---

## Repository Structure

```text
linux-server-hardening-auditd-ufw-fail2ban-ssh/
├── README.md
├── LICENSE
├── .gitignore
├── diagrams/
│   └── hardening-workflow.png
└── screenshots/
    ├── 01-ssh-login-and-auditd-install.png
    ├── 02-auditd-start-and-status.png
    ├── 03-auditd-enable-service.png
    ├── 04-cis-benchmark-sudoers-reference.png
    ├── 05-cis-hardening-audit-rules.png
    ├── 06-augenrules-load.png
    ├── 07-auditctl-verify-rules.png
    ├── 08-ausearch-identity-test.png
    ├── 09-aureport-summary.png
    ├── 10-ufw-firewall-setup-and-test.png
    ├── 11-fail2ban-install.png
    ├── 12-fail2ban-enable-and-status.png
    ├── 13-fail2ban-jail-local-config.png
    ├── 14-fail2ban-status-before-attack.png
    ├── 15-hydra-ssh-bruteforce-test.png
    ├── 16-fail2ban-status-after-ban.png
    ├── 17-ssh-keygen-and-public-key.png
    ├── 18-sshd-backup-and-authorized-keys.png
    ├── 19-sshd-config-hardening.png
    ├── 20-cloud-init-disable-password-auth.png
    ├── 21-sshd-test-and-restart.png
    ├── 22-ssh-key-login-success.png
    └── 23-ssh-password-login-rejected.png
```

---

## Part 1: System Auditing with `auditd`

### 1. Connect to the Server & Install `auditd`
```bash
ssh tescrypt@192.168.13.138
sudo apt install auditd
```
![SSH Login and auditd Install](screenshots/01-ssh-login-and-auditd-install.png)
*Initial SSH connection to the Ubuntu 26.04.1 LTS server (`192.168.13.138`) and installing `auditd`.*

### 2. Start, Verify, and Enable `auditd`
```bash
sudo systemctl start auditd
sudo systemctl status auditd
sudo systemctl enable auditd
```
![auditd Start and Status](screenshots/02-auditd-start-and-status.png)
*Confirming `auditd.service` (v4.1.2) is active and listening for kernel audit events.*

![auditd Enable](screenshots/03-auditd-enable-service.png)
*Enabling `auditd` so audit logging starts automatically after reboots.*

### 3. Configure CIS-Aligned Audit Rules
Following the CIS Benchmark guidance for monitoring `/etc/sudoers`, system time, locale, and identity files, I created a custom rules file and loaded it with `augenrules`.

```bash
sudo nano /etc/audit/rules.d/cis-hardening.rules
sudo augenrules --load
sudo auditctl -l | head -20
```

![CIS Benchmark Reference](screenshots/04-cis-benchmark-sudoers-reference.png)
*CIS Benchmark reference for monitoring `/etc/sudoers` and `/etc/sudoers.d` scope changes.*

![CIS Hardening Rules](screenshots/05-cis-hardening-audit-rules.png)
*Custom `cis-hardening.rules` monitoring sudoers, time changes, network/locale files, identity files, and login logs.*

![Load Audit Rules](screenshots/06-augenrules-load.png)
*Running `sudo augenrules --load` to compile and activate the audit rules.*

![Verify Loaded Rules](screenshots/07-auditctl-verify-rules.png)
*Verifying the active rules in memory using `sudo auditctl -l | head -20`.*

### 4. Test Audit Logging & Review Summary
```bash
sudo useradd test
sudo ausearch -k identity | tail -l
aureport --summary
```

![Test Identity Rule](screenshots/08-ausearch-identity-test.png)
*Adding a `test` user and confirming `ausearch -k identity` logged the `useradd` syscall and `/etc/gshadow` changes.*

![aureport Summary](screenshots/09-aureport-summary.png)
*Viewing the `aureport --summary` output showing 388 total audit events and 10 account/group changes.*

---

## Part 2: Host Firewall with UFW

I configured UFW to deny all incoming and routed traffic by default, allow outbound traffic, and explicitly permit SSH on port `22/tcp`.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed
sudo ufw allow 22/tcp comment 'SSH'
sudo ufw enable
sudo ufw status verbose
```

![UFW Setup and Port Test](screenshots/10-ufw-firewall-setup-and-test.png)
*Setting UFW default policies, allowing `22/tcp`, enabling the firewall, and verifying port `80` is refused while port `22` responds.*

---

## Part 3: Brute-Force Protection with Fail2Ban

### 1. Install, Enable, and Configure `jail.local`
```bash
sudo apt install fail2ban
sudo systemctl start fail2ban
sudo systemctl enable fail2ban
sudo systemctl status fail2ban
sudo nano /etc/fail2ban/jail.local
```

![Fail2Ban Install](screenshots/11-fail2ban-install.png)
*Installing `fail2ban` (v1.1.0) and its dependencies on Ubuntu.*

![Fail2Ban Service Active](screenshots/12-fail2ban-enable-and-status.png)
*Starting and enabling `fail2ban.service` and confirming it is active and ready.*

![Fail2Ban jail.local Configuration](screenshots/13-fail2ban-jail-local-config.png)
*Configuring `/etc/fail2ban/jail.local` with `bantime = 600`, `findtime = 600`, `maxretry = 5`, `banaction = ufw`, and enabling the `[sshd]` jail.*

### 2. Baseline Check & Hydra Brute-Force Test
```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

![Fail2Ban Before Attack](screenshots/14-fail2ban-status-before-attack.png)
*Baseline `fail2ban-client status sshd` output before testing: 0 failed attempts and 0 banned IPs.*

From the client host (`192.168.13.1`), I ran a Hydra SSH brute-force attack against `192.168.13.138`:
```bash
hydra -l tescrypt -P /home/Tescrypt/Documents/wifi-t/rockyou.txt ssh://192.168.13.138
```

![Hydra SSH Brute-Force Test](screenshots/15-hydra-ssh-bruteforce-test.png)
*Running Hydra against `ssh://192.168.13.138:22`, which stops with connection errors once Fail2Ban blocks the source IP.*

![Fail2Ban After Attack](screenshots/16-fail2ban-status-after-ban.png)
*Checking `fail2ban-client status sshd` after the Hydra run: 98 total failed attempts detected and `192.168.13.1` automatically banned.*

---

## Part 4: SSH Hardening

### 1. Generate Ed25519 Key Pair & Install Public Key
On the client machine:
```bash
ssh-keygen -t ed25519 -C "tecrypt@tescrypt-Server"
cat ~/.ssh/id_ed25519.pub
```

On the Ubuntu server:
```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

![SSH Keygen and Public Key](screenshots/17-ssh-keygen-and-public-key.png)
*Generating an Ed25519 SSH key pair and displaying the public key (fingerprint and key value blurred).*

![sshd Backup and Authorized Keys](screenshots/18-sshd-backup-and-authorized-keys.png)
*Backing up `/etc/ssh/sshd_config`, creating `~/.ssh` with `700`/`600` permissions, and adding the public key to `authorized_keys` (key value blurred).*

### 2. Harden `sshd_config` & Disable Password Authentication
I updated `/etc/ssh/sshd_config` (`LogLevel INFO`, `PermitRootLogin no`, `MaxAuthTries 4`, `MaxSessions 10`, `PermitEmptyPasswords no`) and set `PasswordAuthentication no` in `/etc/ssh/sshd_config.d/50-cloud-init.conf`, then validated and restarted SSH.

```bash
sudo sshd -t
sudo systemctl restart sshd
sudo systemctl status sshd
```

![sshd_config Hardening](screenshots/19-sshd-config-hardening.png)
*Applying hardened authentication settings inside `/etc/ssh/sshd_config`.*

![Cloud-Init Disable Password Auth](screenshots/20-cloud-init-disable-password-auth.png)
*Setting `PasswordAuthentication no` in `/etc/ssh/sshd_config.d/50-cloud-init.conf` so cloud-init defaults do not override `sshd_config`.*

![sshd Test and Restart](screenshots/21-sshd-test-and-restart.png)
*Validating the SSH configuration with `sudo sshd -t` and restarting `sshd` cleanly.*

### 3. Verify Key-Only Login
```bash
ssh tescrypt@192.168.13.138
ssh -o PubkeyAuthentication=no tescrypt@192.168.13.138
```

![SSH Key Login Success](screenshots/22-ssh-key-login-success.png)
*Confirming passwordless Ed25519 key-based login succeeds immediately.*

![SSH Password Login Rejected](screenshots/23-ssh-password-login-rejected.png)
*Confirming password-only authentication is rejected with `Permission denied (publickey)`.*

---

## What I Learned

* **`auditd` catches silent system changes:** Watching `/etc/sudoers`, `/etc/passwd`, and `/etc/gshadow` immediately flagged `useradd` activity with full syscall and path details.
* **UFW + Fail2Ban work well together:** Setting `banaction = ufw` allowed Fail2Ban to block `192.168.13.1` automatically during the Hydra brute-force run.
* **Check `sshd_config.d/` drop-in files on Ubuntu:** Cloud-init drop-in files like `50-cloud-init.conf` can override `PasswordAuthentication` in the main `/etc/ssh/sshd_config` file if not updated.

---

## License

This project is licensed under the [MIT License](LICENSE) and is intended strictly for educational use in isolated lab environments.
