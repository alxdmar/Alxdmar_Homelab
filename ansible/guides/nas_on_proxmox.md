1. Montas el SMB en Proxmox (host)

    apt install -y cifs-utils

    mkdir -p /mnt/nas/media

    mount -t cifs //IP_DEL_NAS/recurso /mnt/nas/media -o username=alx,password=yugmag123,iocharset=utf8,vers=3.1.1
    
        (Lo ideal luego es pasarlo a /etc/fstab).

2. Lo montas dentro del LXC como bind mount

vim /etc/pve/lxc/ID.conf

Agrega:

mp0: /mnt/nas/media,mp=/mnt/media

Reiniciar contenedor

pct restart ID
