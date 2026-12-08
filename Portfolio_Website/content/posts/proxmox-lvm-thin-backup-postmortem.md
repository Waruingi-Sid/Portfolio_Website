+++
title = "Postmortem: Preventing Backup Storage Exhaustion on a Single-Disk Proxmox Hypervisor"
date = "2026-12-08"
description = "How a scheduled vzdump snapshot filled a 94 GB Proxmox root volume—and the LVM-thin storage isolation and mountpoint guardrails engineered to prevent recurrence."
tags = ["proxmox", "linux", "storage", "lvm", "postmortem", "infrastructure"]
+++

## Background

When running a lightweight observability stack on a single-disk Proxmox VE hypervisor (`12 GiB RAM`, `1 TB` physical drive), storage layout decisions directly determine system resilience. Initially, scheduled `vzdump` LXC backups wrote to Proxmox's default `local` directory (`/var/lib/vz/dump`), sharing space with the `94 GB` root filesystem (`pve-root`).

## What Happened

During routine scheduled snapshot backups of four unprivileged LXC containers (`LibreNMS`, `Prometheus`, `SmokePing`, and a self-hosted `ZeroTier` controller), accumulated `.tar.zst` archives exhausted `/var/lib/vz/dump`, driving root filesystem usage to **100%**.

With zero free blocks on `/`:
- Proxmox cluster configuration writes (`/etc/pve`) stalled.
- Active `vzdump` jobs aborted mid-run, leaving stale container locks (`pct unlock`) and orphaned temporary LVM snapshot volumes.

## Why LVM-Thin Over ZFS?

On a single-disk host with `~11.4 GiB` of usable RAM, ZFS ARC caching consumes substantial memory by default without providing multi-disk RAID redundancy. Instead, keeping Proxmox's **LVM-thin** (`pve/data`) pool with weekly `fstrim.timer` discard leaves **>85% of host RAM** available for monitoring workloads while allowing clean logical volume isolation.

## Engineering Controls Implemented

1. **Dedicated Backup Thin Volume (`pve/backups`):** Carved out a dedicated `400 GB` LVM-thin logical volume formatted as `ext4` with `discard` enabled and mounted at `/mnt/backups`.
2. **Mountpoint Guardrail (`is_mountpoint yes`):** Configured `is_mountpoint yes` in `/etc/pve/storage.cfg`. If `/mnt/backups` is ever unmounted, Proxmox immediately aborts backup jobs rather than silently writing into the underlying root directory.
3. **Retention & Automated Alerting:** Enforced a daily `02:00` `zstd` snapshot schedule (`keep-last=3`, `keep-weekly=2`) paired with webhook notifications for immediate backup status visibility.

## Key Takeaway

Never allow backup targets to share a mountpoint with the hypervisor root filesystem—and always enforce `is_mountpoint yes` on dedicated backup volumes so a failed mount fails safely instead of taking down the host.
