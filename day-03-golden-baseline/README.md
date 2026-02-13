# Day 3 – Golden Baseline Build

Enterprise-style Ubuntu baseline using Ansible.

Controls implemented:

- Key-only SSH
- Disabled password authentication
- Disabled root SSH login
- SSH banner enforcement
- Chrony time sync
- Automatic security updates
- Idempotent execution

Validation:

/usr/sbin/sshd -T | egrep 'passwordauthentication|permitrootlogin|banner'
chronyc tracking
systemctl is-enabled unattended-upgrades

Key Objectives Learned:

- Ansible role structure
- Drop-in SSH configuration behavior
- Cloud-init override troubleshooting
- Idempotency design
- Secure privilege escalation
- Enterprise automation mindset
