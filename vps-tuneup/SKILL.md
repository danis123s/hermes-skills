---
name: vps-tuneup
description: "Trim a VPS: free RAM, cut idle services, add swap."
version: 0.1.0
platforms: [linux]
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [vps, linux, systemd, memory, swap, performance]
    category: devops
---

# VPS Tune-Up

## When to Use

Use when a small VPS is slow, out of memory, or the user asks to "free RAM". Also use when idle services are wasting memory on a headless box. The goal is measured: real memory returned, nothing the user depends on broken, and a swap safety net so the kernel stops killing processes.

## Procedure

1. **Record the baseline before touching anything.** Run `free -m`, `ps -eo rss,comm --sort=-rss | head -15`, `systemctl list-units --type=service --state=running`, `ss -tlnp`, `df -h /`, `swapon --show`. Write the numbers down; the final report is worthless without a before/after.
2. **Name what is off-limits before stopping anything.** Typically: `ssh`/`sshd`, the network stack (`systemd-networkd`, `NetworkManager`), `fail2ban`, cron, and the agent's own gateway (check `systemctl --user is-active <gateway-unit>` — it is a user unit, not a system one). Never stop the unit you are running inside.
3. **Disable hardware services a VM does not have.** Printing (`cups`, `cups-browsed`), LAN discovery (`avahi-daemon`), cellular (`ModemManager`), storage multipath (`multipathd`), Bluetooth, firmware updates (`fwupd`). Ask first if a desktop or RDP session is in use — CUPS is needed to print from it.
4. **Disable the socket, not just the service.** `systemctl disable --now cups` reports success while `cups.socket` or `cups.path` keeps activating it again. Do the same for `avahi-daemon.socket` and `multipathd.socket`. Timer-triggered units like `fwupd` need `systemctl mask fwupd.service fwupd-refresh.timer`.
5. **Verify the stop actually happened.** `systemctl is-active` can still say `active` for a socket-activated unit; check `systemctl list-units --all | grep <name>` and `pgrep -a <process>`.
6. **Add swap if the box has none.** `fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile`, then persist `/swapfile none swap sw 0 0` in `/etc/fstab` and set `vm.swappiness=10` and `vm.vfs_cache_pressure=50` in `/etc/sysctl.d/99-swap.conf`. Size: roughly 1x RAM on a 2–4 GB VM; larger only hides a shortage.
7. **Verify the system still boots and still serves.** `mount -a` must exit 0, `swapon --show` must list the file, `systemctl --failed` must show no *new* failures, and the gateway plus `sshd` must still be active.
8. **Report honestly: split real savings from cosmetic ones.** Disabled services free real memory. `echo 3 > /proc/sys/vm/drop_caches` only moves page cache and the kernel refills it; say so instead of presenting the drop as headroom gained.

## Pitfalls

- **Dropping caches is not a fix.** Page cache is reusable memory; a large `free` after `drop_caches` mostly tells the user a reassuring lie.
- **`systemctl disable --now` lies for socket-activated units.** The socket re-triggers the daemon seconds later; disable the socket and the path with it.
- **Masking is sticky.** `systemctl mask` writes `/dev/null` symlinks that survive reboots; note it in the report and hand over `systemctl unmask` in the rollback file.
- **Never `swapoff -a` on a machine whose swap is in use** — it forces the kernel to pull every page back into RAM and can trigger the OOM you were preventing.
- **Do not chase `used` alone.** On a 3 GB VM with FTS5 databases the agent's own processes are often the top consumers; killing the gateway to win 400 MB costs the user their bot.
- **A `--failed` unit is not automatically your fault.** Check the timestamp with `systemctl status <unit>` before blaming your change, and report pre-existing failures as pre-existing.

## References

- `references/rollback.md` — exact commands to undo every change in this skill.
