Day 3, and **HTB Linux Fundamentals is done**: 30 sections, from `man` pages to iptables. This post is the map of everything I wrote along the way, plus what actually stuck.

## The walkthroughs, in order

1. [System Information](/post?slug=walkthrough-htb-linux-fundamentals-system-info): `man`, SSH, `whoami`/`id`/`uname`, and reading `ifconfig`.
2. [Navigating & Finding Files](/post?slug=walkthrough-htb-linux-fundamentals-files): `ls -la` column by column, dotfiles, inodes, `stat`, `which` and `find`.
3. [Pipes, Filters & Users](/post?slug=walkthrough-htb-linux-fundamentals-filtering): redirection, `grep`, `netstat`, `ps aux`, `curl`, user management.
4. [Services, Cron & File Systems](/post?slug=walkthrough-htb-linux-fundamentals-services): packages, `systemctl`, signals, cron, web services, `rsync`, mounts.
5. [Containers, Hardening & Firewalls](/post?slug=walkthrough-htb-linux-fundamentals-security): Docker vs VMs, access control models, RDP/VNC, hardening, iptables.
6. [Logs, Solaris & Shortcuts](/post?slug=walkthrough-htb-linux-fundamentals-logs): `auth.log`, Solaris equivalents, terminal shortcuts.

## The five things that actually stuck

- **Everything is a file, and permissions decide everything.** Most of the "security angles" in this module came back to who can read, write or run what, from `/etc/shadow` to the `docker` group.
- **Small commands chained together beat one big tool.** `find`, `grep`, `sort`, `wc` and pipes answered almost every lab question.
- **Read errors and case carefully.** My two biggest time-wasters were a missing dash in `uname` and searching for `Listen` instead of `LISTEN`. Both were in the output if I'd read it slowly.
- **Every admin convenience is an attacker's opportunity.** Cron jobs, `sudo` rules, the `docker` group, exposed services, old backups in `/var/backups`. Learning how to run a system is learning where to look when attacking one.
- **Logs tell stories, not facts.** One line means little. A login, a root shell and a netcat install in ten seconds means a lot.

## How the learning process went

Day 2 was about learning *how* to learn: active over passive, 1% a day. Writing a walkthrough for every chunk was the active part. I had to explain each command in my own words before moving on, and the parts I couldn't explain were the ones I went back to. It's slower than clicking through, but I'll remember far more of it.

## What's next

- Keep practising the shortcuts until I stop reaching for the mouse.
- Move on to the next HTB Academy module, with Linux as the base for everything after it.
- Keep the walkthrough habit: one post per chunk, no answers, all reasoning.

Three days in. The tide's still coming in.

— Tides
