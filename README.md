# Ansible Workstation Bootstrap

This project automates the setup of a Linux workstation using Ansible.

## Features

- Update the system
- Install development tools
- Install security tools
- Configure Git
- Create project directories
- Configure useful Bash aliases

## Requirements

- Linux
- Ansible

## Run

```bash
ansible-playbook -i inventory.ini playbook.yml -K
```
