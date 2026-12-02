# Architecture

## Physical Nodes

## Hardware and Software

### Aditional hardware
* Unmanaged Switcher
* Workstation (control plane) 


## Workloads

### DNS 
* Hardware
   cpu = j3355
   ram = 4GB
   storage = 64gb ssd

* Software
    Os = Debian

* Services
    - Adguard (native)
    - Nftables 

### PVE
* Hardware
   cpu= 10500T
   ram= 32gb
   storage= 512gb Nvme
   aditional= Nas for aditional Storage

* Software
    Os = Proxmox
    aditional = vms, lxc y docker

* Virtual machines

|id|Name|Os|vC|Ram|Storage|Type|
|---|---|---|---|---|---|---|
|1000|Vaultwarden|Alphine|1|512mb|10gb|VM|
|1001|Podman|Fedora|4|8gb|80gb|VM|
|1002|Docker|Debian|4|4gb|40gb|VM|
|1003|Gaming|Debian|2|4gb|20gb|LXC|
|1004|Jellyfin|Alphine|4|2gb|15gb|LXC|
|1005|Downloads|Alphine|2|1gb|10gb|VM|
|1006|Wordpress|Debian|2|2gb|20gb|VM|
|9999|VPN|Debian|1|512mb|5gb|LXC|
|500?|Efimeras|X|X|X|X|X|

* Services 
- Vaultwarden
	* Vaultwarden
    * Cloudflared

- Podman
	* Dashy
	* Readeck
	* OpenGym
	* File browser quantum
    * (caddy o Nginix Proxy Manager)
	* Grafana,Loki,prometeus

- Docker
	* Jenkins
	* Github runner

- Gaming
	* Minecraft
	* Terraria

- Jellyfin 
	* Jellyfin

- Downloads
	* Youtube-dwl
	* Transmission
	* SoulSeek

- Wordpress
	* Webpages
    * Nginix
    * Cloudflared

- VPN
	* Tailscale(uninstall when firewall is avilable)


### NAS
* Hardware
   cpu= j3355
   ram= 16gb
   storage= 64gb
   aditional= 1Tb Mirror

* Software
    Os = Truenas

* Services
    - smb
    - nfs
    - backups

## Network Topology

## Security


## Expected growth

1. MAC
- ollama
- compile code

1. Firewall
Os = OpnSense
- pf
- Suricata
- Tailscale

1. No-break


