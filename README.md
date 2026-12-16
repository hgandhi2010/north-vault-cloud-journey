# Northvault Cloud Journey

From **service desk technician** to **Site Reliability / Platform Engineer**, learning in public.

This repo is my lab notebook: every lab, script, diagram and lesson from a 3-year roadmap toward Cloud, DevOps, DevSecOps and SRE roles. Projects are built for **Northvault**, a fictional Toronto fintech, so each one solves a realistic business problem.

## Status

| | |
|---|---|
| **Current phase** | Phase 0: Foundations (Linux, shell, Git, Python, networking) |
| **Progress** | Day 2 of 31 · Days 1, 2, 5, 6, 7 complete |
| **Bandit** | Level 7 |
| **Last updated** | 2026-12-16 |

## Lab environment

- **Server:** Ubuntu Server 26.04.1 LTS on VirtualBox (2 vCPU, 4 GB RAM, 25 GB LVM disk)
- **Access:** SSH via NAT port forward, **ed25519 key only**
- **Hardening:** password and root login disabled with a `sshd_config.d/00-hardening.conf` drop-in, verified with `sshd -T`

## What I've learned so far

- Installing and running a Linux server; LVM disk layout
- SSH: key pairs, `authorized_keys` permissions (700/600), config drop-in order, `sshd -t` before restart
- systemd: services, socket activation, `systemctl status`
- Troubleshooting from error messages: `Connection refused`, `Permission denied (publickey)`, `Bad configuration option`
- Shell basics: paths, quoting, special file names, `find`

## Roadmap

| Phase | Focus | Certificate | Target roles |
|---|---|---|---|
| 0 · Jan 2027 | Linux, shell, Git, Python, networking | — | — |
| 1 · Feb–Sep 2027 | Cloud and Linux operations | AWS CLF-C02, SAA-C03 | Cloud Support, NOC |
| 2 · Oct 2027–May 2028 | DevOps and automation | Terraform Associate, CKA | Junior DevOps, Cloud Engineer |
| 3 · Jun 2028–Jan 2029 | DevSecOps and platform engineering | CKS | DevSecOps, Platform Engineer |
| 4 · Feb–Sep 2029 | SRE and AI infrastructure | AWS DevOps Engineer Pro | SRE, Production Engineer |

Every phase ends with a certificate, a capstone project and a mock interview loop.

## Repo layout

| Path | What's in it |
|---|---|
| [`log.md`](log.md) | Daily learning log: what I did, what broke, how I fixed it |
| `design-drills/` | Architecture diagrams *(coming in Phase 0, week 2)* |
| `scripts/` | Bash and Python ops scripts *(coming in Phase 0, week 3)* |

## Rules I follow

- Commits use [Conventional Commits](https://www.conventionalcommits.org/) (`docs:`, `feat:`, `fix:`)
- No secrets, keys or passwords in this repo
- Every problem gets written down with its cause and fix
