# Alx D'mar Homelab

This homelab infrastructure was conceived as a passion project that sparked a career transition and countless hours of hands-on discovery. It serves as a continuously evolving sandbox for systems engineering, networking, and DevSecOps practices—built with a strong focus on data sovereignty, service isolation, and Infrastructure as Code (IaC).

## Objectives
* **Data Sovereignty:**
    Have complete control over my own data.
* **Personal Service hosting:**
    Self-host critical services without vendor lock-in.
* **Security and isolation:**
    Enforce strict security rules.
* **Reproducibility:**
    Transition manual configuration to declarative through ansible.
* **Learning:**
    Apply my knowledge on a real workload, and explore automation tools.

## Infrastructure
The infrastructure separates compute, network control and storage, with the purpose of reducing cost and to be able to enforce security rules.

## Repository Structure
1. [docs/](./docs)
    * [Architecture.md](./docs/Architecture.md)
        - Physical Nodes
        - Hardware and software
        - Workloads
        - Network topology
        - Security
        - Expected growth

    * [Standards.md](./docs/Standards.md)
        - naming conventions
        - VMS, LXC and docker/podman rules.
        - backups policies

    * [Runbooks.md](./docs/Runbooks.md)
        - Operational rules
        - Maintenance
 
    * [Nas_Architecture.md](./docs/Nas_Architecture.md)
        - Storage philosophy
        - Backups
        - Users

    * [Datasets.md](./docs/Datasets.md)
        - ZFS Layout
        - access rules
        - Shares
        - Snapshots and replication Schedule
 
1. [Ansible](./ansible/) (Under construction)
    * Playbooks

1. [services](./services/)
    * Per-service documentation
        - service name
        - host node
        - Exposure method
        - IP
        - ports
        - storage mounts
        - backups and restores

## Core Software Stack
* **Operating systems**
    - Proxmox
    - TrueNAS
    - Fedora
    - Debian

* **Containers/VMS**
    - Podman
    - Docker
    - LXC

* **Storage**
    - ZFS
    - NFS
    - SMB

* **Backups**
    - rsync
    - restic

* **Networking**
    - Adguard
    - tailscale
    - Cloudflared
    - Nginx/Caddy
    - nftables
    - OPNsense

* **Automation**
    - Ansible
    - GitHub

* **Observability**
    - Prometheus
    - Loki
    - Grafana
