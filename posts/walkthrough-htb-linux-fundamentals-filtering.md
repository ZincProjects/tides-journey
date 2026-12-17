Part 3 of my HTB **Linux Fundamentals** notes. This chunk is where Linux starts to feel powerful: **pipes and filters** for turning huge outputs into one number, **netstat and ps** for checking what a box is running, and **user management**. All the screenshots this time showed answers, so this one's text only.

## 1. Pipes: chain small tools together

The pipe `|` sends the output of one command into the next. Each tool does one small job:

```bash
find / -type f -name "*.log" 2>/dev/null | wc -l
```

Read it left to right:

1. `find / -type f -name "*.log"`: list every `.log` file on the system
2. `2>/dev/null`: throw away the "Permission denied" errors
3. `| wc -l`: **count the lines**, which gives the number of files

The filters I used most:

| Tool | Does |
|---|---|
| `grep "x"` | Keep lines containing x |
| `grep -v "x"` | Keep lines **not** containing x |
| `grep -c "x"` | **Count** matching lines |
| `wc -l` | Count lines |
| `sort` / `uniq` | Sort, then remove duplicates |
| `cut -d" " -f1` | Take one column |
| `tr` | Replace characters |

Example: count installed packages.

```bash
apt list --installed | grep -c "installed"
```

## 2. My mistake: grep is case-sensitive

```bash
netstat -ln4 | grep "Listen" | wc -l    # → 0   ❌
netstat -ln4 | grep LISTEN | wc -l      # → >0  ✅
```

netstat prints `LISTEN` in capitals, so `"Listen"` matched nothing. **grep is case-sensitive by default.** Use `grep -i` to ignore case. Two lessons from this:

- A result of **0 doesn't always mean "nothing there"**. It can mean your filter is wrong.
- Check the raw output first (`netstat -ln4` on its own), *then* add filters.

## 3. What's listening? `netstat`

```bash
netstat -ln4 | grep LISTEN | grep -v 127 | wc -l
```

- `-l` listening sockets, `-n` numbers instead of names, `-4` IPv4 only
- `grep -v 127` removes services bound to **localhost** (127.0.0.1), which can only be reached from the machine itself

Services listening on **all interfaces** (`0.0.0.0`) are reachable from the network. **They're the attack surface.** This is the same information an attacker gets from scanning with nmap, except here you're looking from the inside. (`ss -ltn4` is the modern replacement for netstat.)

## 4. What's running, and as whom? `ps aux`

```bash
ps aux | grep "proftpd"
```

`ps aux` lists every process. The **first column is the user** the process runs as. That matters because if a service is compromised, the attacker gets *that user's* permissions. A service running as root is the worst case.

Small detail: `grep` shows up in its own results (the `grep --color=auto proftpd` line). Ignore it, or use `ps aux | grep "[p]roftpd"` so the grep process doesn't match itself.

## 5. Pulling data from websites: `curl` + filters

One question asks you to use `curl` on the Pwnbox to download a site's source code and count the unique paths in it. The method:

```bash
curl -s https://www.inlanefreight.com | grep -o 'https://www.inlanefreight.com/[^"]*' | sort -u | wc -l
```

- `grep -o`: print **only** the matching part, not the whole line
- `sort -u`: sort and remove duplicates

You'll probably need to tweak the pattern to match the question exactly. Pipe it into `less` before counting so you can see what you're matching.

## 6. User management

| Command | Does |
|---|---|
| `sudo` | Run a command as another user (usually root) |
| `su` | Switch to another user (default: root) |
| `useradd` / `userdel` / `usermod` | Create / delete / modify user accounts |
| `addgroup` / `delgroup` | Create / remove groups |
| `passwd` | Change a password |

**Security angle:** `sudo -l` shows what the current user is allowed to run as root. On a real box, it's one of the first things to check, because a misconfigured sudo rule is one of the most common privilege-escalation routes.

## The lab questions (no answers)

- **Count `.log` files / installed packages:** a pipe into `wc -l` or `grep -c`.
- **Services listening on all interfaces:** netstat, then filter out localhost. Watch the capitals!
- **User ProFTPd runs as:** the first column of `ps aux`.
- **Unique paths on the site:** `curl`, `grep -o`, `sort -u`, `wc -l`.
- **useradd / usermod / su options:** they're all in `man useradd`, `man usermod` and `man su`. Search inside a man page with `/` (for example `/home` or `/lock`).

## Cheat sheet

```bash
cmd | grep -i "x"        # case-insensitive filter
cmd | grep -v "x"        # exclude lines
cmd | wc -l              # count lines
cmd | sort -u            # unique lines
netstat -ln4 / ss -ltn4  # what's listening
ps aux | grep "[n]ame"   # find a process (and its user)
curl -s <url>            # fetch a page's source
sudo -l                  # what can I run as root?
```

*Linux Fundamentals: still going. Next: service management, web services and permissions.*

— Tides
