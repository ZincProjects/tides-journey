Day 3, and the halfway point of HTB **Linux Fundamentals**. This chunk (sections 16–22) moves from "using a shell" to "running a system": **packages, services, scheduled tasks, network and web services, backups and file systems**. Each one is also an attack surface, so I've added the security angle to every section. Answers are hidden.

## 1. Package management

Packages are archives with a program's binaries, config files and a list of **dependencies** (other packages it needs). The package manager downloads them, resolves dependencies and keeps track of updates.

| Tool | Used on |
|---|---|
| `apt` / `dpkg` | Debian, Ubuntu, Parrot, Kali (`.deb`) |
| `dnf` / `rpm` | Red Hat, Fedora (`.rpm`) |
| `snap` | Self-contained cross-distro packages |
| `pip`, `npm`, `gem` | Language-specific (Python, Node, Ruby) |

```bash
sudo apt update             # refresh the package lists
sudo apt install <pkg>      # install (and its dependencies)
apt list --installed        # what's installed
apt-cache search <word>     # find a package
```

**Security angle:** an installed package version is something you can look up for CVEs. Outdated packages are one of the most common findings in a real assessment.

## 2. Services and processes: `systemctl`

**Services** (also called **daemons**) run in the background with no user interaction. Their names often end in `d`: `sshd`, `systemd`, `crond`. HTB's car analogy: system services are the **engine** the machine needs to run, and user-installed services are the **air-con and GPS**.

```bash
systemctl list-units --type=service          # all loaded services
systemctl status ssh                         # is it running?
sudo systemctl start|stop|restart ssh        # control it
sudo systemctl enable ssh                    # start it at boot
systemctl show <unit> -p Type                # one property of a unit
```

How I found the unit for the first question: search the service list by its **description** and let grep do the work.

```bash
systemctl list-units --type=service | grep "Load AppArmor profiles managed internally by snapd"
```

The first column of the matching line is the unit name. (If a unit isn't loaded, add `--all`, or use `systemctl list-unit-files`.)

Processes are managed with **signals**:

| Signal | Meaning |
|---|---|
| `kill -15 <PID>` (SIGTERM) | Ask the process to stop cleanly (the default) |
| `kill -9 <PID>` (SIGKILL) | Force it to stop immediately |
| `Ctrl+C` (SIGINT) | Interrupt the foreground process |
| `Ctrl+Z`, then `bg` / `fg` | Pause a job, then resume it in the background / foreground |

## 3. Task scheduling: cron and systemd timers

Scheduling is like setting a coffee machine to brew every morning: set it up once and it runs on its own.

**cron** uses five time fields:

```
# m  h  dom mon dow  command
  0  3   *   *   *   /home/user/backup.sh    # every day at 03:00
 */5 *   *   *   *   /opt/check.sh           # every 5 minutes
```

`crontab -l` lists your jobs, and `crontab -e` edits them. **systemd timers** do the same job with a `.timer` unit paired with a `.service` unit.

**Security angle (important):** HTB points out that scheduling is both an admin tool **and an attack vector**. Attackers add cron jobs to keep a **persistent backdoor**. In privilege escalation, a root cron job that runs a script *you can write to* is a classic way to root. Always check `/etc/crontab`, `/etc/cron.*` and `systemctl list-timers`.

## 4. Network services

The key point from this section: **unencrypted protocols leak credentials.** If a user logs in over **FTP** or **Telnet**, anyone watching the network traffic sees the username and password in plain text.

| Plaintext ❌ | Encrypted ✅ |
|---|---|
| FTP (21) | SFTP / FTPS |
| Telnet (23) | SSH (22) |
| HTTP (80) | HTTPS (443) |

The section also covers **SSH** (remote shell), **NFS** (shared folders over the network) and **VPNs** (encrypted tunnels, which is how HTB connects you to its labs).

## 5. Web services

**Apache** is one of the most widely used web servers. It's modular: `mod_ssl` adds HTTPS, `mod_proxy` routes traffic, and `mod_rewrite` / `mod_headers` change URLs and headers. **Nginx** and **IIS** are the main alternatives.

Spinning up a quick web server is a skill you'll use constantly in pentesting (for example, to serve a file to a target):

```bash
python3 -m http.server 8080     # Python's built-in server
```

The lab asks you to do the same with **npm** and **php**. Hints:

- **npm:** there's a package literally called `http-server`. Check its `--help` for the short flag that sets the port.
- **php:** PHP has a built-in server option. `php --help` lists a flag that takes `address:port`.

**Security angle:** web servers are the most common entry point. Running modules and their versions both show up in your scans.

## 6. Backup and restore

| Tool | What it adds |
|---|---|
| **rsync** | Fast: only copies the **parts that changed**. Works locally or over SSH |
| **Duplicity** | rsync's approach + **encryption** for backups stored remotely |
| **Deja Dup** | A simple graphical interface for backups |

```bash
rsync -av /home/user/ /backup/user/                       # local backup
rsync -avz -e ssh /data/ user@backup-server:/backups/     # over SSH, compressed
```

**Security angle:** backups often hold the most sensitive data, like the `shadow.bak` from Part 2. Unencrypted backups on a shared server are a gift to an attacker.

## 7. File system management

| FS | Notes |
|---|---|
| **ext4** | Default on most Linux; **journaling** helps it recover from crashes |
| **ext2** | Old, no journaling; still used on small drives like USBs |
| **XFS** | Fast with large files and heavy I/O |
| **Btrfs** | Snapshots + built-in integrity checks |
| **NTFS** | Windows; useful for dual-boot or shared drives |

```bash
lsblk                 # disks and partitions as a tree
sudo fdisk -l         # partition table details
df -h                 # disk usage of mounted file systems
mount / umount        # attach / detach a file system
cat /etc/fstab        # what mounts at boot
```

The partition question is about **your Pwnbox**, not the target, so run these commands there.

## The lab questions (no answers)

- **Unit for "Load AppArmor profiles…":** `systemctl list-units --type=service | grep "<description>"`, then read the first column.
- **Type of `dconf.service`:** `systemctl show dconf.service -p Type`, or `systemctl cat` it and read the `Type=` line.
- **npm / php web servers:** `http-server --help` and `php --help`.
- **Partitions on the Pwnbox:** `lsblk` or `sudo fdisk -l`, and count carefully.

## Cheat sheet

```bash
apt list --installed              # installed packages
systemctl list-units --type=service
systemctl status|start|stop|enable <svc>
kill -15 / -9 <PID>               # stop nicely / force stop
crontab -l ; systemctl list-timers  # scheduled tasks (check these on every box)
python3 -m http.server 8080       # instant web server
rsync -av src/ dst/               # backup
lsblk ; df -h                     # disks and usage
```

*Linux Fundamentals: 70% done. Next: containerization, network config and remote desktop.*

— Tides
