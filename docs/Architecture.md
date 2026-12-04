# Architecture

## Physical Nodes

## Hardware and Software

|Node|CPU|Ram|Storage|OS|
|---|---|---|---|---|
|DNS|J3355|4gb|64gb|Debian|
|Nas|J3355|16gb|64gb+1tb(Mirror)|TrueNas|
|PVE|i5 10500T|32gb|512gb|Proxmox|

### Additional Hardware
* Unmanaged Switcher
* Workstation (control plane) 


## Workloads

### DNS 
* Services
    - Adguard (native)
    - Nftables 

### NAS
* Services
    - smb
    - nfs
    - backups


### PVE
* Virtual machines

|id|Name|Os|vC|Ram|Storage|Type|ON|
|---|---|---|---|---|---|---|---|
|1001|Docker|Debian|4|4gb|80gb|VM|always|
|1002|Vaultwarden|Alpine|1|512mb|10gb|VM|always|
|1003|WordPress|Debian|2|4gb|40gb|VM|always|
|1004|Docker-testing|Debian|4|4gb|40gb|VM|on-demand|
|2001|Gaming|Debian|2|4gb|20gb|LXC|always|
|2002|Jellyfin|Debian|4|1gb|15gb|LXC|always|
|2003|Downloads|Alpine|2|1gb|10gb|LXC|always|
|2008|Networking|Alpine|1|1gb|5gb|LXC|always|
|900?|ephemeral|X|X|X|X|X|on-demand|

* Services 

|Service|Host|Exposure|Details|
|---|---|---|---|
|Vaultwarden|1000|Wan (Cloudflared)|[Vaultwarden](../services/Vaultwarden.md)|
|Dashy|1001|Lan|[Dashy](../service/Dashy.md)|
|Readeck|1001|Lan|[Readeck](../services/Readeck.md)|
|Opengym|1001|Lan|[Opengym](../services/Opengym.md)|
|FileBrowser|1001|Lan|[FileBrowser](../services/FileBrowserQuantum.md)|
|Nginx|1001|Lan|[Nginx](../services/Nginx.md|
|Vaultwarden|1000|Wan (cloudflared)|[Vaultwarden](../services/Vaultwarden.md)|
|Vaultwarden|1000|Wan (cloudflared)|[Vaultwarden](../services/Vaultwarden.md)|
|Vaultwarden|1000|Wan (cloudflared)|[Vaultwarden](../services/Vaultwarden.md)|
|Minecraft|1003|Lan|[MinecraftBserver](../services/MinecraftBserver.md)|
|Jellyfin|1004|Lan|[Jellyfin](../services/Jellyfin.md)|
|Vaultwarde|1000|Lan|[Vaultwarden](../services/Vaultwarden.md)|
|Vaultwarde|1000|Lan|[Vaultwarden](../services/Vaultwarden.md)|
|Vaultwarde|1000|Lan|[Vaultwarden](../services/Vaultwarden.md)|
|WordPress|1006|Wan (Cloudflared)|[WordPress](../services/Wordpress.md)|
|Nginx|1006|Wan (cloudflared)|[Nginx](../services/Nginx.md|
|tailscale exit node|9999|VPN|[Tailscale](../services/Tailscale.md)|
|Adguard|1000|Lan|[Vaultwarden](../services/Vaultwarden.md)|
	* Grafana,Loki,prometeus

- Downloads
	* Youtube-dwl
	* Transmission
	* SoulSeek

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


