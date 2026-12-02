# Alx d'mar Homelab

This homelab infrastructure was conceived as a passion project that sparked a career transition and countless hours of hands-on discovery. It serves as a continuously evolving testbed for systems engineering, networking, and DevSecOps practices—built with a strong focus on data sovereignty, service isolation, and Infrastructure as Code (IaC).

## Objectives
* **Data Sovereignty:**
    Have complete control over my own data.
* **Personal Service hosting:**
    Self-host critical services withour vendor lock-in.
* **Security and isolation:**
    Enfoce strict security rules.
* **Reproductibility:**
    Transition manual configuration to declarative through ansible.
* **Learning:**
    Aply my knowledge on a real workload, and explore automation tools.

## infraestructure
The infraestructure separetes compute, network control and storage, with the porpuse of reducing cost and to be able to enforce security rules.

## Repository Structure
1. ['docs/'](./docs)
    * ['Architecture.md'](./docs/Architecture.md)
        - Physical Nodes
        - Hardware and software
        - Workloads
        - Network topology
        - Security
        - Expected growth

    * ['Standards.md'](./docs/Standards.md)
        - naming conventions
        - vms, lxc and docker/podman rules.
        - backups policies

    * ['Runbooks.md'](./docs/Runbooks.md)
        - Operational rules
        - Maintenance
 
    * ['Nas_Architecture.md'](./docs/Nas_Architecture.md)
        - Storage philosophy
        - Backup tiers
        - Users

    * ['Datasets.md'](./docs/Datasets.md)
        - ZFS Layout
        - acces rules
        - Shares
        - Snapshots and replication Schedule
 
1. ['Ansible'](./ansible/) (Under construction)
    * Playbooks

1. ['services'](./services/)
    * Per-service documentation
        - service name
        - host node
        - Exposure method
        - Ip
        - ports
        - storage mounts
        - backups and restores

## Core software stack:
* **Operating systems**
    - Proxmox
    - Truenas
    - Fedora
    - Debian

* **Containers/VMS**
    - Podman
    - Docker
    - LXC

* **Storage**
    - ZFZ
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
    - Github

* **Observability**
    - Prometheous
    - Loki
    - Grafana
