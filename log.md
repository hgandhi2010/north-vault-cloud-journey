## 2026-12-15 · Phase 0 Day 1

- Installed Ubuntu Server 26.04.1 LTS in VirtualBox (4 GB RAM, 2 CPU, 25 GB disk)
- LVM default: / got 11.5 GB, 11.5 GB left free → grow it later with lvextend
- Problem: "soft lockup" warnings during install → likely Hyper-V mode on Windows
- Hostname: northvault-labs · SSH via NAT port forward 127.0.0.1:2222 → 22
- ssh.service is socket-activated (TriggeredBy: ssh.socket)
- Fixed: "Connection refused" = nothing listening on host port → rule wasn't saved
- Bandit: reached level 7
