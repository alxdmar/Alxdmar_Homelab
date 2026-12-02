# NAS – Storage Architecture & Usage Guide

This document is meant to describe the architecture, organization and design criteria to use my personal NAS. Its objective is to maintain the data organiced, predictible and sustainable for a long time, making backups easier and to control its growth.

---

## Objectives

- Centralized data storage.
- Easy backups.
- Long time archival.
- Reliable backups for music production.

---

## General architecture.

A single mirror pool with data sets for every usecase.

see ./datasets.md

---

## Backups

there are 4 levels of backups for this architecture in oreder to adhere the backup policy to the 3-2-1 standard.

- Snapshots
    Snapshot of each data set.
- Replication Backups
    Replication to another truenas server in another location.
- External Hdd Backup
    Use of an external HDD for offline backups.
- Encrypted cloud backup
    For the most essential data using a free acount in google drive.

Every dataset has its own backup schedule: see ./datasets.md

## Users

There are 6 users each withs its own rules

root
admin
alx
hela
liza
sync


