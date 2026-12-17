The last three sections of HTB **Linux Fundamentals** (28–30): **system logs**, a detour into **Solaris**, and the **terminal shortcuts** that save you hundreds of keystrokes a day. No lab questions here either, so it's all notes.

## 1. System logs: the system's diary

Logs record what the system, its services and its users have been doing. That makes them useful to both sides:

- **Defenders** read them to catch unauthorized logins, attacks, cleartext credentials and odd file access.
- **Pentesters** read them *after* testing to see whether their activity set off alerts. That feedback makes the next test quieter and the report more useful.

Logs only help if they're set up properly: sensible **log levels**, **log rotation** so files don't grow forever, and permissions so an attacker can't read or wipe them.

| Log type | Where (Ubuntu/Debian) | What's in it |
|---|---|---|
| Kernel | `/var/log/kern.log` | Drivers, hardware, kernel errors |
| System | `/var/log/syslog` | Services starting and stopping, cron, general events |
| Authentication | `/var/log/auth.log` | Logins (success and failure), `sudo`, SSH |
| Application | e.g. `/var/log/apache2/access.log` | Each service's own activity |
| Security | Depends on the tool | fail2ban, ufw, auditd and so on |

On RHEL and CentOS the authentication log is `/var/log/secure` instead of `auth.log`. systemd also keeps its own binary journal in `/var/log/journal/`, which you read with `journalctl`.

### Reading an auth.log like an analyst

The module's sample `auth.log` is worth reading line by line, because it tells a small story:

1. `sshd: Accepted publickey for admin from 10.14.15.2`: someone logs in as `admin` with an SSH key.
2. `sudo: admin ... COMMAND=/bin/bash`: two seconds later they open a **root shell**.
3. `sudo: ... apt-get install netcat-traditional`: then they install **netcat-traditional**, the version of netcat that supports `-e`, which is used to hand a shell to someone over the network.
4. `kernel: firewall: unexpected traffic allowed on port 22`: the firewall flags something odd.

Each line could be innocent on its own. Together, a fast root shell followed by a reverse-shell tool is exactly what you'd escalate to the incident response team. **Reading logs is about the sequence, not single lines.**

```bash
sudo tail -f /var/log/auth.log                 # watch live
grep "Failed password" /var/log/auth.log       # brute-force attempts
grep "sudo:" /var/log/auth.log | grep COMMAND  # what ran as root
journalctl -u ssh --since "1 hour ago"         # systemd journal for one service
```

These reuse everything from earlier parts: `grep`, pipes, `tail` and `journalctl` from the services section.

## 2. Solaris: Unix's enterprise cousin

**Solaris** is a Unix OS from Sun Microsystems, now owned by Oracle. It's **proprietary** (closed source) and is found in finance, government and big data centres, where stability matters more than anything. You probably won't meet it often, but when you do, many Linux habits fail, so it helps to know the equivalents.

| Task | Linux | Solaris |
|---|---|---|
| System info | `uname -a` | `showrev -a` |
| Install a package | `apt install` | `pkgadd` (Solaris 10) / `pkg install` (11) |
| Manage services | `systemctl` | SMF: `svcs`, `svcadm` |
| Trace system calls | `strace` | `truss` |
| File system | ext4 / xfs | **ZFS** (built in) |
| Source code | Open | Closed |

`showrev -a` gives more than `uname`: OS version, hardware provider, kernel architecture (`sun4u` / SPARC) and patch level. The patch level is exactly what an attacker uses to look up known vulnerabilities.

**Honest note:** one paragraph in the module says *Linux distributions* commonly use ZFS while Solaris uses SMF. That's mixed up. ZFS was **created by Sun for Solaris** and is Solaris's native file system. Linux can run it (OpenZFS), but most distros default to ext4, xfs or btrfs. SMF is Solaris's service manager, its version of systemd.

## 3. Shortcuts: stop using the mouse

This is the most immediately useful section in the module. These work in bash and most other shells:

| Keys | What it does |
|---|---|
| `Tab` | Auto-complete commands, paths and options (press twice to list options) |
| `Ctrl + A` / `Ctrl + E` | Jump to the start / end of the line |
| `Alt + B` / `Alt + F` | Move back / forward one word |
| `Ctrl + U` / `Ctrl + K` | Cut from the cursor to the start / end of the line |
| `Ctrl + W` | Cut the word before the cursor |
| `Ctrl + Y` | Paste what you just cut |
| `Ctrl + R` | Search your command history (type part of a command) |
| `↑` / `↓` | Step through previous commands |
| `Ctrl + L` | Clear the screen |
| `Ctrl + C` | Kill the running command |
| `Ctrl + Z` | Suspend it (`fg` brings it back, `bg` runs it in the background) |
| `Ctrl + D` | End of input, which logs you out of a shell |

The three I'm making habits first: **Tab** (fewer typos in long paths), **Ctrl + R** (no more retyping long `find` and `grep` chains) and **Ctrl + U** (wipe a wrong line instantly).

A tip for later: `Ctrl + Z` and `fg` matter on a pentest. If you're in a reverse shell, pressing `Ctrl + C` kills the whole connection. Learning when *not* to press it saves shells.

## Cheat sheet

```bash
# Logs
sudo tail -f /var/log/auth.log
grep -i "failed\|invalid" /var/log/auth.log
journalctl -u <service> --since today
ls -la /var/log/                # what's logged here, and can I read it?

# Solaris
showrev -a ; svcs -a ; svcadm restart <svc> ; pkg install <pkg> ; truss <cmd>

# Shortcuts
Tab  Ctrl+A/E  Ctrl+U/K/W/Y  Ctrl+R  Ctrl+L  Ctrl+C/Z/D
```

*Linux Fundamentals: 100%.* The recap of all six parts is in [Day 3: Linux Fundamentals complete](/post?slug=day-3-linux-fundamentals-complete).

— Tides
