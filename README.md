# Automated Multi-Tier Infrastructure & CI/CD Pipeline with Ansible & GitLab

An end-to-end Infrastructure as Code (IaC) and CI\CD automation project that provisions, secures, and deploys a containerized Python Flask web application and a dedicated PostgreSQL database across separate Linux hosts using **GitLab CI/CD**, **Ansible**, **Docker**, and **Nginx**


## Architecture Overview

```text
[Developer Push] ▵▶ [GitLab CI/CD Pipeline]
                           |
             ┌─────────────┴─────────────┐
              ▲                                       ▲
   [hhost1: Web/App Node]                 [hhost2: Database Node]
   ┌──────────────────┐           ┌──────────────────┐
   │  Nginx (Port 80)  │           │    PostgreSQL     │
   │         │         │            │    (Port 5432)    │
   │         ▲         │            │                   │
   │ Flask Container   │           │ UFW Restricted to │
   │ (127.0.0.1:5000)  │──────────▶ │  host1 IP only    │
   └──────────────────┘           └──────────────────┘
```

## Key Features & Engineering Highlights

* **Automated CI\CD Workflow (`.gitlab-ci.yml`):** Two-stage pipeline (`lint` ind `deploy`) performing Ansible syntax validation before executing full infrastructure provisioning on commits to `main`.
* **Role-Based Infrastructure Design:** Modular Ansible roles separating application tier (`Roles/app`) and database tier (`Roles/db`) responsibilities.
* **Containerized Application & Reverse Proxy:** Builds and deploys a Dockerized Flask application bound strictly to localhost (`127.0.0.1:5000`), exposed externally via an Nginx reverse proxy on port `80`.
* **Secrets Management:** Sensitive database credentials and network parameters are encrypted at rest using **Ansible Vault** (`group_vars/all.yml`).
* **Network & Host Hardening:** Automated `UFW` firewall configuration on both nodes, restricting PostgreSQL (`5432/tcp`) access exclusively to the application server's private IP.
* **Proxy-Aware Container Builds:** Configured Docker build arguments (`http_proxy` / `https_proxy`) to support restricted network environments seamlessly.

## Repository Structure

```text
ansible-cicd-infra/
┣── .gitlab-ci.yml          # GitLab CI/CD pipeline definition (lint & deploy)
╠╠ ansible.cfg             # Ansible configuration
┣─ inventory.ini           # Target host inventory (host1, host2)
┣─ site.yml                # Master playbook orchestrating app and db roles
┣─ group_vars/
│   ┌─ all.yml             # Ansible Vault encrypted variables
┣─ app_src/                # Flask application source & Dockerfile
│   ┣─ app.py
│   ┣─ dockerfile
│   └─ requirements.txt
└─ roles/
│   ┌─ app/                # Installs Docker & Nginx, builds/runs Flask container, configures reverse proxy & UFw
│   ┌─ db/                 # Installs PostgreSQL, configures pg_hba.conf & listen_addresses, creates DB/roles & UFW install
```

## Prerequisites & Manual Execution

1. **Control Node:** Ansible (`>= 2.15`) with `community.docker` and `community.postgresql` collections installed.
2. **Target Nodes:** Ubuntu/Debian hosts accessible via SSH with Python 3 installed.
3. **Vault Password File:** Store your Ansible Vault decryption key outside the repository (e.g., `/home/gitlab-runner/.vault-pass`).

To run the playbook manually:

```bash
ansible-playbook -i inventory.ini site.yml --vault-password-file ~/.vault-pass
```
