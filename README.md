# Network Automation with Ansible

Ansible playbooks and roles for automating common network operations — VLAN provisioning, OSPF deployment, configuration backups, and compliance checking. Built from 6 years of doing these tasks manually at ISPs and deciding there had to be a better way.

## Why Network Automation Matters

Every network engineer has a story about a late-night config change that went sideways because of a typo, or a compliance audit where half the devices had drifted from the baseline. Automation solves both problems: configs are templated (no typos), version-controlled (full audit trail), and repeatable (same result every time, on every device).

This project takes tasks I've done hundreds of times by hand — provisioning VLANs across a switch fabric, standing up OSPF adjacencies, backing up configs on a schedule, and checking devices against a security baseline — and turns them into idempotent, testable Ansible playbooks.

## What's Included

**Playbooks:**

- `vlan_provisioning.yml` — Pushes a consistent VLAN database and trunk configuration to all switches. Define VLANs once in `group_vars`, deploy everywhere.
- `ospf_configuration.yml` — Deploys OSPF using a Jinja2-templated role. Router IDs, networks, and passive interfaces are all driven by variables.
- `config_backup.yml` — Pulls running configs from every device, saves them with timestamps, and cleans up backups older than 30 days. Schedule it with cron and forget about it.
- `compliance_check.yml` — Audit-mode playbook that checks for SSH enforcement, syslog configuration, NTP sync, login banners, and other baselines. Reports violations without making changes.

**Roles:**

- `ospf_config` — Full Ansible role with Jinja2 templates, handlers, and variables. Generates per-device OSPF config from centralized variables and deploys it.

## Lab Environment

All playbooks were developed and tested in a GNS3 virtual lab simulating a simplified ISP topology with core routers, distribution switches, and access switches. See [`docs/lab_topology.md`](docs/lab_topology.md) for the full topology diagram and setup instructions.

## Prerequisites

- Python 3.8+
- Ansible 2.14+
- Ansible collections:
  ```bash
  ansible-galaxy collection install cisco.ios
  ansible-galaxy collection install ansible.netcommon
  ```
- Network devices reachable via SSH from the Ansible control node
- GNS3 or EVE-NG for lab testing

## Usage

```bash
# Clone the repository
git clone https://github.com/Satwinder7s/network-automation-ansible.git
cd network-automation-ansible

# Install required collections
ansible-galaxy collection install -r requirements.yml  # if provided
ansible-galaxy collection install cisco.ios ansible.netcommon

# Test connectivity
ansible all -m ping

# Run a playbook
ansible-playbook playbooks/vlan_provisioning.yml
ansible-playbook playbooks/ospf_configuration.yml
ansible-playbook playbooks/config_backup.yml
ansible-playbook playbooks/compliance_check.yml

# Dry run (check mode)
ansible-playbook playbooks/vlan_provisioning.yml --check --diff
```

## Project Structure

```
network-automation-ansible/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   └── group_vars/
│       ├── routers.yml
│       └── switches.yml
├── playbooks/
│   ├── vlan_provisioning.yml
│   ├── ospf_configuration.yml
│   ├── config_backup.yml
│   └── compliance_check.yml
├── roles/
│   └── ospf_config/
│       ├── tasks/main.yml
│       ├── templates/ospf.j2
│       ├── vars/main.yml
│       └── handlers/main.yml
└── docs/
    └── lab_topology.md
```

## Author

Built by [Satwinder](https://www.linkedin.com/in/satwinder7s/) — network engineer transitioning into cloud and automation.
