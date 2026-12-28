# Northvault Cloud Journey

![Phase](https://img.shields.io/badge/phase-0%20%C2%B7%20foundations-1f6bff)
![Progress](https://img.shields.io/badge/phase%200-day%208%20of%2031-22d3ee)
![Bandit](https://img.shields.io/badge/bandit-level%2010-5cc8e0)
![Updated](https://img.shields.io/badge/updated-2026--12--28-lightgrey)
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
| Completed | Lab server build · SSH key auth · SSH hardening · MIT Missing Semester lecture 1 (all 11 exercises) · OverTheWire Bandit 0 → 10 |
| In progress | Week 1 review: command recall from memory · Bandit 10 → 11 |
| Up next | Week 2: shell scripting, Vim, log analysis pipelines, Git |
| Next milestone | Phase 1, AWS Cloud Practitioner (CLF-C02), starting Feb 2027 |

### Phase 0 progress

| Week | Focus | Status |
|---|---|---|
| 1 | Lab server, SSH, shell basics, Bandit 0–10 | 🟢 Nearly done (review pending) |
| 2 | Shell scripting, Vim, data wrangling, Git | ⚪ Not started |
| 3 | Python, OSI and ports, subnetting | ⚪ Not started |
| 4 | DNS, TLS, HTTP, tcpdump, Phase 1 prep | ⚪ Not started |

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

## Shell fundamentals

Covered so far through [MIT's Missing Semester](https://missing.csail.mit.edu/2020/course-shell/) and [OverTheWire Bandit](https://overthewire.org/wargames/bandit/):

| Area | Practised |
|---|---|
| Navigation and files | `pwd`, `cd`, `ls -la`, `mkdir`, `touch`, `cp`, `mv`, `rm`, `file`, `find` (by type, size, owner, group) |
| Permissions | Reading `rwx` bits for user, group and others; `chmod u+x`; why `./script` needs execute but `sh script` only needs read |
| Scripts | Shebang lines (`#!/bin/sh`), quoting rules (single quotes stop `!` and `$` expansion) |
| Streams | stdout vs stderr; `>`, `>>`, `<`, `2>/dev/null`; `sudo` with `tee` for root-owned files |
| Pipelines | `grep`, `sort \| uniq -u`, `strings`, `tr`, `tail` chained with `\|` |
| System | `systemctl`, `sshd -t` / `-T`, `/sys` as a kernel interface |

Example from the lab, saving one HTTP header from a script's output:

```bash
/tmp/missing/semester | grep last-modified > ~/last-modified.txt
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
| Lab script missing after a reboot | It lived in `/tmp`, which is cleared at boot | Rebuilt it; real work never goes in `/tmp` |
| `./semester: Permission denied` after `chmod o+x` | `o` means others; Linux checks only the owner's permission set when you own the file | `chmod u+x` |
| Pipeline "worked" but wrote nothing | Ended with `\| cat file`, which ignores piped input | Replaced with `> file`; confirmed by the file's timestamp |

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
