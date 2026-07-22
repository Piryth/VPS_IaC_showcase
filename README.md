
# 🚀 VPS Infrastructure as Code (Showcase)

> 💡 Portfolio Note : This repository is a showcase of my production VPS infrastructure. For security reasons, the actual production repository containing proprietary application codes and real DNS configurations remains private. This README serves as a comprehensive architectural overview.

An Ansible-based Infrastructure-as-Code (IaC) project for provisioning and managing a self-hosted VPS. It covers the full stack from OS hardening to application deployment, focusing on **security**, **network isolation**, and **observability**.

## 🎯 Key Engineering Principles

+ **Security First**: Strict SSH hardening, root login disabled, Ed25519 keys, and Docker daemon restricted (no-new-privileges, custom bridge networks).
+ **Zero Trust & Private Access**: Internal services (Observability stack) are never exposed to the public internet. They are only accessible through a Tailscale VPN mesh network.
+ Environment Isolation: Segregated Docker networks for Production, Staging, and Internal stacks.
+ **Infrastructure as Code**: Fully automated and idempotent provisioning using **Ansible** and **Jinja2** templating. Secrets are managed securely via `ansible-vault`.

## 🏗️ Network Architecture
```mermaid
graph TB
    Internet(["🌐 Internet"])
    Tailscale(["🔒 Tailscale VPN"])

    subgraph VPS ["VPS Host"]
        subgraph prod_env ["Production (ports 80 / 443)"]
            CaddyProd["Caddy Prod"]
            prod_proxy["prod_proxy (bridge)"]
            prod_internal["prod_internal (bridge, isolated)"]
            CaddyProd --> prod_proxy
            prod_proxy --> prod_internal
        end

        subgraph staging_env ["Staging (ports 8080 / 8443)"]
            CaddyStaging["Caddy Staging"]
            staging_proxy["staging_proxy (bridge)"]
            staging_internal["staging_internal (bridge, isolated)"]
            CaddyStaging --> staging_proxy
            staging_proxy --> staging_internal
        end

        subgraph internal_env ["Internal — Tailscale only (ports 8880 / 8843)"]
            CaddyInternal["Caddy Internal"]
            internal_proxy["internal_proxy (bridge)"]
            internal_net["internal (bridge, isolated)"]
            CaddyInternal --> internal_proxy

            subgraph obs ["Observability Stack"]
                Grafana["Grafana :3000"]
                Prometheus["Prometheus :9090"]
                Loki["Loki :3100"]
                Tempo["Tempo :3200"]
                Alloy["Alloy (collector)"]
            end

            internal_proxy --> Grafana
            internal_proxy --> Prometheus
            internal_proxy --> Loki
            internal_proxy --> Tempo
            Alloy --> Loki
            Alloy --> Tempo
            Alloy --> Prometheus
            internal_proxy --> internal_net
        end

    end

    Internet -->|"HTTPS :443 / :80"| CaddyProd
    Tailscale -->|"HTTPS :8443 / :8080"| CaddyStaging
    Tailscale -->|"HTTPS :8843 / :8880"| CaddyInternal
```

## ⚙️ Ansible Roles

### 1️⃣ `ssh_hardening`

Secures a fresh server and sets up a dedicated admin user, preventing brute-force attacks and unauthorized access.

+ Core actions: Updates system packages, creates a dedicated admin with passwordless `sudo`, deploys Ed25519 SSH keys.
+ Hardening: Custom SSH port, public key auth only, root login disabled, no password auth.

### 2️⃣ `docker`

Installs and hardens the Docker Engine with a security-focused daemon configuration.

+ Daemon tuning: Hardened `/etc/docker/daemon.json` (json-file rotation, `no-new-privileges: true, icc: false `).
+ Network isolation: Creates dedicated, isolated bridge networks (`internal`, `staging` and `production)

### 3️⃣ `docker_apps`

Deploys the reverse proxy and application stacks using Caddy as the entry point. Each environment is independently toggled with a feature flag.

+ Dynamic Reverse Proxying: Caddy is built from a custom Dockerfile.j2 and configured via Jinja2 Caddyfile templates, supporting Cloudflare DNS challenges for automatic TLS provisioning.
+ Observability (Internal Only): A complete monitoring stack (Grafana, Prometheus, Loki, Tempo, Alloy) deployed on the internal_proxy network, accessible only via the Tailscale IP.

## 📂 Project Structure

```text
ansible/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml               # VPS host + environment groups
│   └── group_vars/
│       ├── all/                # Global vars & Vault secrets
│       ├── staging/
│       ├── internal/
│       └── prod/
├── playbooks/
│   ├── docker_setup.yml        # Installs and hardens Docker
│   └── docker_apps_setup.yml   # Deploys Caddy + application stacks
└── roles/
    ├── ssh_hardening/
    ├── docker/
    └── docker_apps/
```

## 🔒 Secrets Management

All sensitive data (API tokens, passwords, IPs) are encrypted using ansible-vault and injected dynamically at runtime. 
Examples: `vault_ssh_port`, `vault_tailscale_ip`, `vault_cloudflare_token`, `vault_grafana_admin_password`.

## 🚀 Usage

Commands used for provisioning the actual infrastructure.

### 1. Initial OS Hardening (run as root on first provision):

ansible-playbook ansible/playbooks/docker_setup.yml --ask-vault-pass -u root

### 2. Deploy Docker & Networks:

ansible-playbook ansible/playbooks/docker_setup.yml --ask-vault-pass

### 3. Deploy Proxy & Apps (Targeted environments):

# Internal (observability) only
ansible-playbook ansible/playbooks/docker_apps_setup.yml --tags caddy_internal --ask-vault-pass

# Staging only
ansible-playbook ansible/playbooks/docker_apps_setup.yml --tags caddy_staging --ask-vault-pass

## License

This project was made for showcasing a real infrastructure for a profesional VPS, and is therefore available for portfolio/educational purposes. Feel free to use it !
