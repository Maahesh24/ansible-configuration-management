# ⚙️ Ansible Configuration Management

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white) ![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

> 🏷️ **GitOps Learning Project** — hands-on DevOps learning. Starter code only: no secrets, no production deployment.

Configure servers the repeatable way: **idempotent** Ansible playbooks that install packages, manage users, deploy a web page with a Jinja2 template, and restart services only when something changes (handlers).

## ✨ Features
- ♻️ **Idempotent tasks** — run it twice, nothing breaks, nothing duplicates
- 🧩 **Roles** — reusable `common` and `webserver` roles with tasks, handlers, templates
- 🗂️ **Inventory** — grouped hosts (`webservers`, `all`) with example variables
- 🔔 **Handlers** — nginx restarts only when its config or page changes
- 🔍 **Check mode friendly** — preview changes with `--check --diff`

## 🏗️ How it works
```mermaid
flowchart LR
    C[Control node] -->|SSH| W1[Web server 1]
    C -->|SSH| W2[Web server 2]
    P[playbooks/site.yml] --> R1[role: common]
    P --> R2[role: webserver]
    R2 --> H[handler: restart nginx]
```

## 🚀 Quick start
```bash
# 1. Edit inventory/hosts.ini with your TEST machines (never commit real secrets)
# 2. Preview changes safely:
ansible-playbook -i inventory/hosts.ini playbooks/site.yml --check --diff
# 3. Apply to your lab/test hosts:
ansible-playbook -i inventory/hosts.ini playbooks/site.yml
```

## 📁 Project structure
```text
.
├── ansible.cfg
├── inventory/hosts.ini
├── playbooks/site.yml
└── roles/
    ├── common/tasks/main.yml
    └── webserver/
        ├── tasks/main.yml
        ├── handlers/main.yml
        └── templates/index.html.j2
```

## 🗺️ Roadmap
- [ ] Ansible Vault example (encrypted, no real secrets)
- [ ] Molecule tests for roles
- [ ] Dynamic inventory (AWS EC2)

## 🔐 Safety notes
Inventory uses example hostnames/IPs. Use SSH keys and Vault for real environments — never plain-text passwords.

---
Built by [Mahesh Potdar (@Maahesh24)](https://github.com/Maahesh24) · ⭐ Star if it helps your DevOps journey!
