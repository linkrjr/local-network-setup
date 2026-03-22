# Basic Ansible Project

This is a minimal starter Ansible project.

## Structure

- `inventory/`: Hosts and group variables
- `playbooks/`: Playbooks to run
- `roles/`: Reusable role definitions
- `group_vars/`: Variables per inventory group
- `host_vars/`: Variables per host

## Quick Start

1. Update `inventory/hosts.yml` with your target hosts.
2. Edit variables in `group_vars/` or `host_vars/` as needed.
3. Run:

```bash
ansible-playbook playbooks/site.yml
```
