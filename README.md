# Northvault Cloud Journey

![Phase](https://img.shields.io/badge/phase-0%20%C2%B7%20foundations-1f6bff)
![Progress](https://img.shields.io/badge/phase%200-day%202%20of%2031-22d3ee)
![Platform](https://img.shields.io/badge/ubuntu-26.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

Hands-on lab work toward **Site Reliability and Platform Engineering**, organised as infrastructure for **Northvault**, a fictional Toronto fintech. Each lab is documented with its design, the decisions behind it, how it was verified, and what failed along the way.

> **Author:** service desk technician moving into Cloud, DevOps and SRE · Greater Toronto Area
> **Log:** [`log.md`](log.md), daily notes on what was built, what broke and how it was fixed

---

## Current status

| Area | State |
|---|---|
| Phase | 0: Foundations (Linux, shell, Git, Python, networking) |
| Completed | Lab server build · SSH key auth · SSH hardening |
| In progress | Shell fundamentals (MIT Missing Semester) · OverTheWire Bandit (level 7) |
| Next milestone | Phase 1, AWS Cloud Practitioner (CLF-C02) |

---

## Lab architecture

```mermaid
flowchart LR
  subgraph Host["Windows 11 host"]
    PS["PowerShell<br/>OpenSSH client<br/>ed25519 key"]
  end
  subgraph VBox["VirtualBox · NAT network"]
    VM["northvault-labs<br/>Ubuntu Server 26.04 LTS<br/>sshd :22"]
  end
  PS -- "127.0.0.1:2222 → 10.0.2.15:22<br/>key-only SSH" --> VM
```

| Component | Spec |
|---|---|
| Hypervisor | Oracle VirtualBox (type 2) |
| Guest OS | Ubuntu Server 26.04.1 LTS, minimal install, no GUI |
| Resources | 2 vCPU · 4 GB RAM · 25 GB VDI (dynamically allocated) |
| Storage | LVM: `/boot` 2 GB, `/` 11.5 GB, ~11.5 GB unallocated in `ubuntu-vg` for growth |
| Network | NAT with a host-only bound port forward (`127.0.0.1:2222 → 22`) |
| Access | SSH public-key authentication only |

---

## Security baseline

Hardening is applied through a drop-in file rather than by editing the vendor config, so it survives package upgrades:

```text
/etc/ssh/sshd_config.d/00-hardening.conf
  PasswordAuthentication no
  KbdInteractiveAuthentication no
  PermitRootLogin no
```

**Verification**

```bash
sudo sshd -t                                    # config syntax check before restart
sudo sshd -T | grep -Ei 'passwordauthentication|kbdinteractive|permitrootlogin'
ssh -o PubkeyAuthentication=no -p 2222 user@127.0.0.1
# → Permission denied (publickey).
```

---

## Engineering decisions

| Decision | Reason |
|---|---|
| `00-` prefix on the hardening drop-in | sshd uses the first value it reads, and the installer's `50-cloud-init.conf` set `PasswordAuthentication yes` |
| Port forward bound to `127.0.0.1` | Only the host can reach the VM, not other devices on the LAN |
| ed25519 keys with a passphrase | Modern default; protects the key if the file is copied |
| Server clock kept on UTC | Logs line up across systems and regions |
| Unallocated LVM space left in place | Practice growing `/` online with `lvextend` and `resize2fs` |

---

## Incidents and fixes

| Symptom | Root cause | Fix |
|---|---|---|
| `Connection refused` on port 2222 | NAT rule not saved (cell still in edit mode) | Re-created the rule; confirmed with `netstat -ano` |
| `Connection reset` during key copy | `LoginGraceTime` expired at the password prompt | Re-ran within the grace window |
| Kernel `soft lockup` warnings during install | VirtualBox running on the Hyper-V backend | Install completed; performance tuning pending |
| Near miss: `PasswordAuthenticatetion` typo | Would have stopped sshd from starting | Caught before restart; `sshd -t` is now mandatory |

---

## Roadmap

| Phase | Focus | Certification | Exit gate |
|---|---|---|---|
| 0 · Jan 2027 | Linux, shell, Git, Python, networking | — | Phase 1 readiness |
| 1 · Feb–Sep 2027 | Cloud and Linux operations | AWS CLF-C02, SAA-C03 | Cloud Support / NOC interview loop |
| 2 · Oct 2027–May 2028 | CI/CD, IaC, containers | Terraform Associate, CKA | Junior DevOps / Cloud Engineer loop |
| 3 · Jun 2028–Jan 2029 | Supply-chain security, platform engineering | CKS | DevSecOps / Platform loop |
| 4 · Feb–Sep 2029 | SLOs, multi-region, AI infrastructure | AWS DevOps Engineer Pro | SRE / Production Engineering loops |

---

## Repository layout

```text
.
├── README.md
├── LICENSE
├── log.md            # daily engineering log
├── design-drills/    # architecture diagrams (Phase 0 week 2)
└── scripts/          # Bash and Python ops tooling (Phase 0 week 3)
```

## Conventions

- Commits follow [Conventional Commits](https://www.conventionalcommits.org/)
- No credentials, keys or challenge answers are stored in this repository
- Every failure is recorded with its symptom, root cause and fix
