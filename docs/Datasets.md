# Dataset

My nas is divided in 5 datases, everysingle one them has its own rules and use case.

1. personal (smb)
1. media (smb)
    - downloads (child-smb)
1. audio (smb)
1. archive (smb)
1. proxmox (nfs)

## personal

### structure
- archive
    personal certificates, school work and other documents. 
- media
    pictures, personal photos and videos as well as some wallpapers. 

- notes
    personal annotations and things to remember.

Everything here is personal information, none of this is relevant for anyone else but me.

### backups
* Daily snapshot
* weekly replication
* weekly Cloud backup
* monthly backup to hdd

### configuration
+ atime=off
+ rclone/restic (encrypted to cloud)

## media

### structure
- books
    pdf's, epub's and other documentation.
- movies
    film collection.
- music
    lossless audio collection.
- noise
    white noise mp3's.
- pics
    pictures i like to see.
- portable_music
    Audio collection in mp3 for devices with low storage.
- downloads (child dataset)
    where every piece of content is stored before being sorted in to its respective place.

This data set is supposed to be read-only for all devices with access to it. This dataset should be mounted on the Jellyfin VM as well as on my workstation   
The only devices allowed to make changes are the workstation with root privileges and the downloads server but only to the downloads folder.

### backups
* weekly snapshot
* montly replication
* monthly backup to hdd
* downloads NO snapshots, No replication, No backups

### configuration
+ recordsize=1M

## audio
### structure

* NO Mounts
* rsync + cron from my workstation.
* if this is never used is preferable.

This is a mere backup of my music works, projects and samples, as well as some png's, and photos related to my music career.

### backups
* daily snapshot
* weekly replication
* monthly backup to hdd

### configuration
+ rsync ssh with a dedicated user.

## archive
### structure
- audio plugins (windows)
- documentation (devices i no longer own)
- gamesaves
- Minecraft backups (worlds i no longer play)
- iso (bios images from librebooting devices)
- Notes (notes no longer relevant)
- Os (config files i no longer use)

* NO Mounts

archive is focused on non-crtical data, this is not importat for anything i have, closer to a trashcan, losing this is not relevant and if i lose it nothing in my life is impacted

### backups
* NO Mounts
* monthly snapshot
* No replication
* No backup to hdd

### configuration
+ zstd compression.

## Proxmox
### structure
NFS share mounted on PVE to automatize backups and restores, store iso's as well as images and templates.

### backups
* No snapshots
* weekly replication
* monthly backup to hdd


