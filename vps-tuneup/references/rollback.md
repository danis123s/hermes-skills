# Rollback for vps-tuneup

Every change this skill makes is reversible. Undo only what you applied.

## Re-enable services

```bash
systemctl enable --now cups cups.socket cups.path
systemctl enable --now cups-browsed
systemctl enable --now avahi-daemon avahi-daemon.socket
systemctl enable --now ModemManager
systemctl enable --now multipathd multipathd.socket
systemctl enable --now bluetooth
```

## Unmask firmware updater

```bash
systemctl unmask fwupd.service fwupd-refresh.timer
systemctl enable --now fwupd-refresh.timer
```

## Remove swap

```bash
swapoff /swapfile
sed -i '\|^/swapfile|d' /etc/fstab
rm -f /swapfile
rm -f /etc/sysctl.d/99-swap.conf
sysctl -w vm.swappiness=60
```

Only run `swapoff` when `free -m` shows swap barely used; otherwise the drain back into RAM can OOM the box.

## Restore default swappiness without removing swap

```bash
echo 'vm.swappiness=60' > /etc/sysctl.d/99-swap.conf && sysctl -p /etc/sysctl.d/99-swap.conf
```
