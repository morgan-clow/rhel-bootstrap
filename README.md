# RHEL Bootstrap Baseline with Ansible (SSH Hardening + Firewall + rsyslog)

This project bootstraps RHEL-based systems by establishing a secure, repeatable baseline for:
- administrative access (user + SSH keys)
- privilege escalation (sudo)
- SSH hardening
- firewall rules (SSH access)
- system logging (rsyslog)

The goal is to take a newly provisioned host with temporary access and prepare it for ongoing management using Ansible.

---

## What This Project Does

- Creates and manages a dedicated administrative user (`admin_user`)
- Installs the admin user’s SSH public key into `authorized_keys`
- Configures passwordless sudo for the `wheel` group using a validated sudoers drop-in
- Hardens SSH using a managed `sshd_config` template (validated before deployment)
- Restricts SSH logins to approved users using `AllowUsers`
- Ensures firewalld allows inbound SSH (`ssh_port`)
- Ensures rsyslog is installed, enabled, and running

---

## Project Structure

rhel-bootstrap/
├── README.md
├── site.yml
├── files/
│ └── admin.pub
├── inventories/
│ └── lab/
│    ── inventory
│ └── group_vars/
│   └── all/
│     └── main.yml
└── roles/
├── bootstrap/
│ └── tasks/
│   └── main.yml
├── ssh_hardening/
│ ├── handlers/
│ │ └── main.yml
│ ├── tasks/
│ │ └── main.yml
│ └── templates/
│   └── sshd_config.j2
├── firewall/
│ └── tasks/
│   └── main.yml
└── rsyslog/
  └── tasks/
    └── main.yml

---

## Requirements

- Three RHEL target nodes, one RHEL control node
- Ansible installed on the control node
- Initial SSH access to target hosts
- A temporary user with sudo privileges on target hosts (bootstrap user)

---

## Configuration

Primary variables live in:

`inventories/lab/group_vars/all/main.yml`

Common variables:
- `admin_user` (final admin account Ansible creates/manages)
- `ssh_port`
- `admin_pubkey`  

Admin public key is stored in the repo at:

`files/admin.pub`

---

## How to Run

### 1) First Run (bootstrap user)

(bootstrap user had SSH key configured)

ansible-playbook site.yml

### 2) Cutover to final admin user (recommended)

After confirming the admin key was installed successfully:

1. Update inventory to connect as the final admin user:

`inventories/lab/inventory`

2. Run again

---

## System Changes

This project modifies the following:

- User accounts and group membership (`admin_user` in `wheel`)
- `/etc/sudoers.d/wheel-nopasswd`
- `/etc/ssh/sshd_config`
- firewalld runtime and permanent rules (SSH port)
- rsyslog service state (installed/enabled/running)

---

## Safety and Validation

- SSH config is validated before deployment using:
  - `sshd -T -f <tempfile>`
- sudoers config is validated before deployment using:
  - `visudo -cf <tempfile>`
- `sshd` is restarted only when the config changes (handler)
- Tasks are idempotent and safe to re-run

--- 

## Verification

Verify effective SSH settings:

- sudo sshd -T | egrep 'permitrootlogin|passwordauthentication|allowusers|port'

Verify passwordless sudo works for the admin user:

- sudo -n true
- echo $?

Verify rsyslog is running:

- systemctl status rsyslog

---

## Notes

This project intentionally focuses on system bootstrapping and access control.
It avoids application deployment to keep the scope aligned with baseline system administration and security practices.
