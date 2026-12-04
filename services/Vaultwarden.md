# Vaultwarden (1000)

## Architecture
- Node: PVE
- Type: VM
- Ports: NONE: except Cloudflared
- Critical: YES
- ACCESS: Cloudflared tunnel

## Data
- Storage:
- Type: sensible?

## Backups
- What: The whole VM
- When: Every day
- How: Proxmox vzdump (encrypted??)
- Where: Nas

## VM SPECS
- OS: Alphine linux
- Cores: 1
- Ram: 512mb
- Storage: 10gb

## Network
* isolated Vlan
* firwall block all (except cloudflared)
* NO ssh

## Notes
The main reason to isolate this in an isolated vm is to have more control over its network access and to reduce the blast radius in case of an atack.
This is the most critical service running in this server. Losing its data is a huge problem, therefore it is important to configure the backups.
