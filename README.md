# Ansible Server Bootstrap

Ansible-based server bootstrap project for automating the initial configuration, security hardening, and Docker setup of Linux servers.

The project uses an Ansible inventory to define target servers and reusable roles to apply common system configuration, security settings, and Docker installation.

---

## 📌 Project Overview

This project demonstrates how Ansible can be used to automate server provisioning and configuration management.

Instead of manually configuring each server, the playbook applies a consistent configuration across all machines in the `servers` inventory group.

### Key Objectives

- Automate initial server configuration
- Apply common system settings
- Improve server security
- Install and configure Docker
- Use reusable Ansible roles
- Manage multiple servers through inventory
- Reduce manual server administration

---

## 🏗️ Project Architecture

```text
                         Ansible Control Node
                                  │
                                  │ SSH
                                  ▼
                         ┌─────────────────┐
                         │    Inventory    │
                         │     servers     │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   playbook.yml  │
                         └────────┬────────┘
                                  │
                 ┌────────────────┼────────────────┐
                 │                │                │
                 ▼                ▼                ▼
          ┌────────────┐   ┌────────────┐   ┌────────────┐
          │   common   │   │  security  │   │   docker   │
          │    role    │   │    role    │   │    role    │
          └────────────┘   └────────────┘   └────────────┘
                 │                │                │
                 └────────────────┼────────────────┘
                                  ▼
                         Configured Servers

```

---

## 📋 Prerequisites

- Ansible installed on your machine (the control node)
- Linux target servers you can reach over SSH

The inventory in `inventory/hosts` currently points to `localhost` with a local connection, so you can try the playbook on your own machine first. To configure remote servers, replace that line with your server hostnames or IPs under the `[servers]` group.

## 🚀 How to Run

Clone the repository:

```bash
git clone https://github.com/spd-778/ansible-server-bootstrap.git
cd ansible-server-bootstrap
```

Check which hosts Ansible will target:

```bash
ansible -i inventory/hosts servers --list-hosts
```

Run the playbook:

```bash
ansible-playbook -i inventory/hosts playbook.yml
```

The playbook applies the `common`, `security`, and `docker` roles, in that order, to every host in the `servers` group.

## 👩‍💻 Author

**Sai Prathyusha Danthuluri**

DevOps Engineer | AWS | Terraform | Kubernetes | Linux | Docker

**GitHub:** https://github.com/spd-778
