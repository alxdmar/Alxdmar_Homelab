# Vaultwarden

purpuse, 

## Architecture
- Host Node: PVE-1
- Id:
- Type: VM
- Exposure: VM
- Expousure method: 
- Ip: NONE: except Cloudflared
- Ports: NONE: except Cloudflared
- Critical: YES

## Storage
- Storage:

## Backups
- What: The whole VM
- When: Every day
- How: Proxmox vzdump (encrypted??)
- Where: Nas

## SPECS
- OS: Alphine linux
- Cores: 1
- Ram: 512mb
- Storage: 10gb

## Network
Ip: 
Ports:
Vlan:
Rules:

## Notes
The main reason to isolate this in an isolated vm is to have more control over its network access and to reduce the blast radius in case of an atack.
This is the most critical service running in this server. Losing its data is a huge problem, therefore it is important to configure the backups.
