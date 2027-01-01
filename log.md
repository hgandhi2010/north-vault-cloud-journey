## 2026-12-15 · Phase 0 Day 1

- Installed Ubuntu Server 26.04.1 LTS in VirtualBox (4 GB RAM, 2 CPU, 25 GB disk)
- LVM default: / got 11.5 GB, 11.5 GB left free → grow it later with lvextend
- Problem: "soft lockup" warnings during install → likely Hyper-V mode on Windows
- Hostname: northvault-labs · SSH via NAT port forward 127.0.0.1:2222 → 22
- ssh.service is socket-activated (TriggeredBy: ssh.socket)
- Fixed: "Connection refused" = nothing listening on host port → rule wasn't saved
- Bandit: reached level 7

## 2026-12-16 · Phase 0 Day 2

- ed25519 key login working (passphrase protected)
- Disabled password + root login via sshd_config.d/00-hardening.conf
- Lesson: 50-cloud-init.conf said "yes"; first value wins, so 00- beats 50-
- Lesson: sshd -t before restart; a typo would have stopped sshd

  ## 2026-12-19 · Phase 0 Day 3

- Watched MIT Missing Semester lecture 1 (the shell) and did exercises 1–9
- Built /tmp/missing/semester: a 2-line script (#!/bin/sh + curl --head) written with echo > then >>
- Lesson: ./semester needs the execute bit; sh semester only needs read, because sh is the program running
- Lesson: the shebang (#!/bin/sh) tells the kernel which interpreter to run the file with; extensions mean nothing
- Lesson: chmod u = user/owner, o = OTHERS. o+x let everyone except me run it, because Linux checks only the owner's set when you own the file
- Lesson: single quotes stop bash expanding ! in '#!/bin/sh'
- Lesson: file names are case-sensitive (Semester ≠ semester)
- Pipes: ./semester | grep last-modified > ~/last-modified.txt
- Saw a CDN in the curl headers: x-served-by cache-yyz = Fastly cache in Toronto, x-cache: HIT

## 2026-12-27 · Phase 0 Day 4: Lecture 1 exercises 10–11

- Wrote a command reference for Days 1–3 (command anatomy, getting help, pre-Enter checklist, errors)
- Found /tmp/missing gone after a reboot (/tmp is wiped on boot) and rebuilt the script from memory
- Lesson: echo prints the text you give it; cat reads a file (and waits for typing if given none)
- Lesson: | connects program → program; > and >> write program → file
- Lesson: commands in a pipeline start at the same time, so ordered steps go on separate lines
- Lesson: a bare name like semester means "in the current folder", so I ran a stray copy in ~ by mistake
- Lesson: cat FILE ignores what comes through the pipe; | cat at the end silently threw my output away
- Verified with evidence: the file's timestamp proved whether the command actually wrote it
- Exercise 10: /tmp/missing/semester | grep last-modified > ~/last-modified.txt
- Exercise 11: read the MAC address from /sys/class/net/enp0s3/address (matches VirtualBox)
- Recall test: 4/12 commands fully correct from memory, so retake pending

## Phase 0 Day 5: Bandit 0 → 3 (completed early, 2026-12-15)

- Logged in with ssh -p 2220; each level's password unlocks the next username
- Lesson: read the error, because "username does not match the bandit game" told me bandit ≠ bandit0
- Lesson: a file named - is read as standard input, so use ./- to make it a path
- Lesson: names with spaces need quotes; names starting with -- need -- (end of options) or ./
- Lesson: hidden files start with a dot, so use ls -a
- Lesson: don't run PowerShell as Administrator unless needed (least privilege)

## Phase 0 Day 6: SSH hardening (completed early, 2026-12-16)

- Created /etc/ssh/sshd_config.d/00-hardening.conf: PasswordAuthentication no, KbdInteractiveAuthentication no, PermitRootLogin no
- Lesson: 50-cloud-init.conf said PasswordAuthentication yes; drop-ins are read alphabetically and the first value wins, so 00- beats 50-
- Lesson: editing only sshd_config would NOT have disabled passwords
- Lesson: sshd -t before every restart; my PasswordAuthenticatetion typo would have stopped sshd from starting
- Lesson: sshd -T shows the effective config, so prove it, don't assume
- Lesson: restarting sshd doesn't drop existing sessions, so keep one open as a safety net
- Verified: ssh -o PubkeyAuthentication=no → Permission denied (publickey); key login still works

## Phase 0 Day 7: Bandit 4 → 7 (completed early, 2026-12-15)

- Lesson: file shows what a file really is, instead of guessing from the name
- Lesson: find tests: -type f, -size 1033c (c = bytes; without it, 512-byte blocks), ! -executable
- Lesson: find / -user X -group Y 2>/dev/null searches everything and hides Permission denied noise
- Lesson: compare names character by character ("the" vs "this") or use Tab completion

## 2026-12-28 · Phase 0 Day 8: Bandit 7 → 10

- 7 → 8: grep a word in a 4 MB file instead of reading it; check the size before opening anything
- 8 → 9: uniq only compares neighbouring lines, so sort first; sort | uniq -u finds the line that appears once
- 9 → 10: strings pulls readable text out of a binary file; filter it with grep instead of scanning by eye
- Lesson: a text file is data, not a program; you read it, you don't run it
- Lesson: Bandit home folders are read-only; only /tmp is writable
- Lesson: ssh options can go before or after the destination, but options first is the safe habit

## Day 12 · 2026-12-30 · Navigating the Linux filesystem

**Learned**
- The Linux Command Line ch. 1–4: shell basics, absolute vs relative paths, ls -l fields, wildcards
- Upskill Challenge lessons 2 and 5: navigation, tab completion, history, less/more, dot files
- Filesystem tour: /etc config, /var/log logs, /home users, /usr/bin programs,
  /proc live process and kernel info (size 0, generated on read), /sys kernel's view of hardware
- Explain-back score: 33/40 (weak spot: going past the definition to a real example)

**Incident: sandbox hostname reverted after reboot**
- Symptom: sandbox booted as northvault-labs after being renamed on Day 11
- First theory: cloud-init. Disproved: /etc/cloud/cloud-init.disabled exists, so cloud-init doesn't run
- Root cause: /etc/hostname still had the old name. auth.log showed Day 11's rename used
  `hostname -b`, which changes only the running system.
- Fix: set the name persistently with systemd's hostname tool, updated /etc/hosts,


## Day 13 (finished) · 2027-01-01 · sudo and installing software

**Done**
- Found my mc install in auth.log: `sudo: hemin2010 : ... COMMAND=/usr/bin/apt install mc`
- `apt show mc`: 1,653 kB installed vs 578 kB download (packages are compressed)
- `sudo apt remove mc`, then `sudo apt autoremove`: 8 packages removed, 8,539 kB freed
- Proved it's gone: `mc` → "command not found"

**Learned**
- sudo vs root: least privilege, accountability (the log names the person, not just "root"),
  and admin power for one command at a time, so a typo can't do as much damage
- Read-only commands (`apt list`, `apt show`) don't need sudo
- `apt remove` keeps config files; `apt purge` deletes them too (not your dot files)
- autoremove clears *every* orphaned package, not just yours. It also removed unzip,
  which I'll need for archives: install it by name so it's marked manual
- `./mc` and `sh mc` look in the current folder; a bare `mc` searches the PATH

## Day 14 · 2027-01-01 · Vim

**Done**
- Upskill Challenge lesson 6, vimtutor lessons 1–4, edited a copy of /etc/services
- Saved, reopened to check; changed again, quit with :q!, reopened to confirm it was gone

**Learned**
- Modes: normal (commands), insert (typing), command line (:). Check the bottom line
  for -- INSERT --. Esc Esc always gets you back to normal mode
- Grammar: [count] [operator] [motion], e.g. 33dd, dw, 3dw, d$, cw
- Move with h j k l, gg and G; search with / and n; undo with u
- :w saves, :wq saves and quits, :q! quits without saving
- The bottom-right corner shows a command as you type it, and clears when it runs

**Mistakes**
- Typed 33dd in insert mode, so it went into the file as text
- Typed vimulator instead of vimtutor: check spelling first, use Tab completion

**Next**
- Practise d$ and r (skipped in vimtutor)
- Vim only, no nano, from now on
- Day 10 review is still open
