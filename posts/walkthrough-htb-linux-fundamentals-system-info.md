I'm doing **Linux Fundamentals** on HTB Academy right after TryHackMe's version. The HTB module is much bigger: 30 sections, 21 interactive exercises, about 6 hours, and it's free on the student plan. This post covers the first chunk: getting help, logging in over SSH, and pulling **system information** from a box. As usual, answers are hidden.

## 1. Getting help: `man`

Every command has options, and you don't need to memorise them. You need to know how to look them up:

```bash
man <tool>      # full manual page, q to quit
<tool> --help   # quick summary of options
```

For example, `man ls` shows everything `ls` can do (`-l` long format, `-a` hidden files, and so on). This is the same lesson as TryHackMe's Search Skills room: **look it up instead of guessing.**

## 2. Logging in via SSH

**SSH (Secure Shell)** lets you run commands on a remote machine. It's the standard way admins manage Linux servers because it's text-only, lightweight and encrypted. HTB's labs use it for almost every exercise:

```bash
ssh htb-student@<target-ip>
```

Then type the password the exercise gives you. Your prompt changes to `htb-student@nixfund:~$`, which means you're on the target now and not on your Pwnbox.

## 3. Who am I, and where am I?

When you land on any box (in a lab or a real pentest), these answer the first questions:

| Command | Answers | Example output |
|---|---|---|
| `whoami` | Which user am I? | `htb-student` |
| `id` | My user ID and **groups** (groups decide what I can access) | `uid=…(htb-student) gid=… groups=…` |
| `hostname` | What's this machine called? | `nixfund` |
| `pwd` | Which directory am I in? | `/home/…` |
| `echo $SHELL` | Which shell am I using? | `/bin/bash` |
| `env` | All environment variables (`$HOME`, `$MAIL`, `$PATH` …) | |

## 4. What system is this? `uname`

`uname` prints information about the system and its kernel. It **needs a dash before its options**, and I learned that the hard way:

![uname r fails, uname -r works](/posts/img/htb-linux-uname.webp)

```bash
uname r     # ❌ "extra operand 'r'": without the dash it's treated as an argument
uname -r    # ✅ kernel release, e.g. 4.15.0-123-generic
uname -a    # ✅ everything at once
```

**Why the kernel version matters:** in pentesting, an old kernel can have known vulnerabilities. Look the version up in a CVE database (see Day 1's search skills) and you might find a privilege-escalation route. A 2020 Ubuntu kernel is a good find.

`man uname` lists the options for each piece of information on its own: kernel name, release, **machine hardware name**, OS and more.

## 5. Network info: `ifconfig` / `ip`

![ifconfig output on the lab box](/posts/img/htb-linux-ifconfig.webp)

`ifconfig` shows the machine's network interfaces. Reading it:

- **`ens192`**: the interface name (a network card).
- **`inet`**: the IPv4 address. **`netmask 255.255.0.0`** means a /16 network, so everything starting with `10.129.` is on the same network.
- **`inet6`**: the IPv6 address. **`ether`** is the MAC address (the hardware address).
- **RX/TX packets**: data received and sent.

On newer systems, `ifconfig` is being replaced by `ip a`, which shows the same information.

## 6. The lab questions (no answers)

The exercise asks you to SSH in and find three things. Here's how to think about each one without giving away the answer:

1. **Machine hardware name:** read `man uname` and find the right option.
2. **Path to htb-student's home directory:** where does `cd ~` take you? Then `pwd`. Or `echo $HOME`.
3. **Path to htb-student's mail:** it's stored in an environment variable. Try `env`, or guess the variable's name and `echo` it.

## Cheat sheet

```bash
man <cmd> / <cmd> --help   # how to use a command
ssh user@ip                # remote login
whoami ; id ; hostname     # who and where
pwd ; echo $HOME           # current and home directory
echo $SHELL ; env          # shell and environment variables
uname -a / -r              # system / kernel info (dash needed!)
ifconfig / ip a            # network interfaces
```

*Linux Fundamentals: 16.67% done. Next: the workflow sections (navigation, files and directories, editing files).*

— Tides
