# Northvault Cloud Journey

![Phase](https://img.shields.io/badge/phase-0%20%C2%B7%20foundations-1f6bff)
![Progress](https://img.shields.io/badge/phase%200-day%2014%20of%2043-22d3ee)
![Bandit](https://img.shields.io/badge/bandit-level%2010-5cc8e0)
![Updated](https://img.shields.io/badge/updated-2027--01--01-lightgrey)
![Platform](https://img.shields.io/badge/ubuntu-26.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

Hands-on lab work toward **Site Reliability and Platform Engineering**, organised as infrastructure for **Northvault**, a fictional Toronto fintech. Each lab is documented with its design, the decisions behind it, how it was verified, and what failed along the way.

> **Author:** service desk technician moving into Cloud, DevOps and SRE · Greater Toronto Area
> **Log:** [`log.md`](log.md), daily notes on what was built, what broke and how it was fixed

---

## The journey at a glance

```mermaid
flowchart LR
  P0["<b>Phase 0</b><br/>Foundations<br/>Dec 2026 – Jan 2027"]:::now --> P1["<b>Phase 1</b><br/>Cloud + Linux Ops<br/>AWS CLF · SAA"]
  P1 --> P2["<b>Phase 2</b><br/>DevOps + Automation<br/>Terraform · CKA"]
  P2 --> P3["<b>Phase 3</b><br/>DevSecOps + Platform<br/>CKS"]
  P3 --> P4["<b>Phase 4</b><br/>SRE + AI Infra<br/>AWS DevOps Pro"]
  P4 --> G(["🎯 Senior SRE /<br/>Platform Engineer"]):::goal
  classDef now fill:#1f6bff,stroke:#0b3ea8,color:#fff
  classDef goal fill:#22d3ee,stroke:#0e7490,color:#04122f
```

---

## Current status

| Area | State |
|---|---|
| Phase | 0: Linux foundations (Linux system administration, shell, Git, networking) |
| Completed | Lab server build · SSH key auth · SSH hardening · MIT Missing Semester lecture 1 (all 11 exercises) · OverTheWire Bandit 0 → 10 · Safe practice lab (snapshots, sandbox clone, lockout-and-rollback drill) · The Linux Command Line ch. 1–4 · Linux Upskill Challenge lessons 2–5 · Day 12 filesystem tour · Sandbox hostname root-caused and fixed · Week 1 review · sudo and apt (install, inspect, remove, autoremove) · Vim (lesson 6, vimtutor 1–4) |
| In progress | Week 2: Vim practice (Vim only from now on) · Bandit 10 → 11 |
| Up next | Rest of Week 2: archives, users, groups and permissions |
| Next milestone | Phase 1, AWS Cloud Practitioner (CLF-C02), starting Feb 2027 |

### Phase 0 progress

| Week | Dates | Focus | Status |
|---|---|---|---|
| 1 | Dec 15 – 29 | Lab server, SSH keys and hardening, shell basics, Bandit 0–10 | 🟢 Done |
| 2 | Dec 30 – Jan 5 | Safe lab, filesystem, sudo and apt, Vim, archives, users and permissions | 🟡 In progress (safe lab, filesystem, sudo/apt, Vim done) |
| 3 | Jan 6 – 12 | Processes, systemd, logs, cron, repositories, break-fix drill | ⚪ Not started |
| 4 | Jan 13 – 19 | Disks and LVM, links and inodes, networking, firewalls, subnetting, DNS and HTTP | ⚪ Not started |
| 5 | Jan 20 – 26 | Bash scripting, log analysis, a health-check script, Git | ⚪ Not started |
| 6 | Jan 27 – 31 | Mock troubleshooting interview, Phase 1 prep, exit test | ⚪ Not started |

```mermaid
pie showData
  title Phase 0 tasks (as of 2027-01-01)
  "Done" : 43
  "Remaining" : 102
```

```mermaid
gantt
  title Phase 0 · Linux foundations (Day 1 = Dec 15, Phase 1 starts Feb 1)
  dateFormat YYYY-MM-DD
  axisFormat %b %d
  section Week 1
  Lab server + SSH            :done,   w1a, 2026-12-15, 2d
  Shell lecture 1 + exercises :done,   w1b, 2026-12-17, 4d
  Bandit 0 → 10               :done,   w1c, 2026-12-21, 7d
  Week 1 review               :done,   w1d, 2026-12-29, 1d
  section Week 2
  Safe lab + filesystem (Day 12) :done,   w2a, 2026-12-30, 1d
  sudo, apt, Vim (Days 13–14)  :done,   w2b, 2026-12-31, 2d
  Archives, users, permissions :active, w2c, 2027-01-02, 4d
  section Week 3
  Processes · systemd · logs  :        w3,  2027-01-06, 7d
  section Week 4
  Storage · networking        :        w4,  2027-01-13, 7d
  section Week 5
  Bash · text tools · Git     :        w5,  2027-01-20, 7d
  section Week 6
  Exit test · Phase 1 prep    :        w6,  2027-01-27, 5d
```

| Track | Progress |
|---|---|
| Phase 0 tasks | `██████░░░░░░░░░░░░░░` 43 / 145 |
| Study days completed | `██████░░░░░░░░░░░░░░` 13 / 41 |
| Lecture 1 exercises | `████████████████████` 11 / 11 |
| Bandit levels | `██████████` level 10 reached |

---

## Lab architecture

```mermaid
flowchart LR
  subgraph Host["Windows 11 host"]
    PS["PowerShell<br/>OpenSSH client<br/>ed25519 key"]
  end
  subgraph VBox["VirtualBox · NAT network"]
    VM["northvault-lab (main)<br/>Ubuntu Server 26.04 LTS<br/>sshd :22 · snapshot clean-baseline"]
    SB["northvault-sandbox (full clone)<br/>new MAC addresses<br/>sshd :22 · snapshot sandbox-baseline-v2"]
  end
  PS -- "127.0.0.1:2222 → :22<br/>key-only SSH" --> VM
  PS -- "127.0.0.1:2223 → :22<br/>break-fix practice" --> SB
```

| Component | Spec |
|---|---|
| Hypervisor | Oracle VirtualBox (type 2) |
| Guest OS | Ubuntu Server 26.04.1 LTS, minimal install, no GUI |
| Resources | 2 vCPU · 4 GB RAM · 25 GB VDI (dynamically allocated) |
| Storage | LVM: `/boot` 2 GB, `/` 11.5 GB, ~11.5 GB unallocated in `ubuntu-vg` for growth |
| Network | NAT with host-only bound port forwards: main `127.0.0.1:2222 → 22`, sandbox `127.0.0.1:2223 → 22` |
| Recovery | Snapshots before every risky change; the sandbox is a full clone for break-fix drills |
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

How sshd resolves the setting, and why the `00-` prefix matters:

```mermaid
flowchart TD
  A["sshd starts"] --> B["Reads sshd_config.d/*.conf<br/>in alphabetical order"]
  B --> C["00-hardening.conf<br/>PasswordAuthentication <b>no</b>"]:::win
  C --> D["50-cloud-init.conf<br/>PasswordAuthentication yes"]:::lose
  D --> E["Main sshd_config"]
  C -. "first value wins" .-> F(["Effective: passwords OFF ✅"]):::win
  classDef win fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef lose fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

And how key authentication works on every login:

```mermaid
sequenceDiagram
  participant W as Windows (private key)
  participant S as northvault-labs (authorized_keys)
  W->>S: Connect on 127.0.0.1:2222 and offer public key
  S->>S: Is this key in authorized_keys? (700 / 600 perms)
  S-->>W: Challenge for this session
  W->>W: Sign the challenge with the private key (unlocked by passphrase)
  W->>S: Signature
  S->>S: Verify with the stored public key
  S-->>W: Access granted. The private key never leaves Windows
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

```mermaid
mindmap
  root((Phase 0<br/>skills))
    Linux server
      VirtualBox VM
      LVM storage
      systemd services
    SSH
      ed25519 keys
      authorized_keys 600
      Hardening drop-ins
    Shell
      Paths and navigation
      Permissions rwx
      Shebang scripts
      Quoting
    Streams
      stdout and stderr
      Redirection
      Pipelines
    Troubleshooting
      Read the error
      Prove with evidence
      Test before restart
```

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
| Separate sandbox VM (full clone, new MACs, own port) | Break things freely without touching the main server; mirrors a staging → production rollout |
| Snapshot before every risky lab | One-click rollback, the same idea as rolling back a bad deploy |
| Admin work through `sudo`, never a root login | Every command is logged under my own name, and root power lasts for one command only |
| Vim as the only editor | vi is on nearly every Linux server; an incident is the wrong time to learn it |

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
| Drill: locked out of the sandbox, `Permission denied (publickey)` | `authorized_keys` renamed on purpose; sshd reads only that exact file and passwords are off | Hard power-off, restored `sandbox-baseline`, key login back in minutes |
| Sandbox hostname reverted after reboot | Not cloud-init (`/etc/cloud/cloud-init.disabled` exists). `auth.log` showed the rename was done with `hostname -b`, which changes only the running system, so `/etc/hostname` kept the old name | `hostnamectl set-hostname`, updated `/etc/hosts`, passed a reboot test, took snapshot `sandbox-baseline-v2` |
| `F10` did nothing in Midnight Commander | The terminal captured the key before mc saw it | `Esc` then `0` sends F10 |
| `apt autoremove` also removed `unzip` and firmware-tool libraries | autoremove deletes *every* automatically installed package nothing depends on, not just the one you removed | Read the list before answering Y; install tools you rely on by name so they are marked manual |
| `33dd` typed into the file as text in Vim | Still in insert mode | `Esc Esc` to normal mode, `u` to undo; check the bottom line for `-- INSERT --` |

---

## Roadmap

| Phase | Focus | Certification | Exit gate |
|---|---|---|---|
| 0 · Dec 2026 – Jan 2027 | Linux system administration, shell, Git, networking | — | Phase 1 readiness |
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
