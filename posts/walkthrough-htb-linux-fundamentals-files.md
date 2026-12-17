Part 2 of my HTB **Linux Fundamentals** notes covers the workflow sections: **navigation**, **working with files and directories**, and **finding files**. These commands are what you use to explore a box once you're logged in. Answers are hidden as always.

## 1. Navigation: seeing *everything* with `ls -la`

Plain `ls` hides a lot. Add options:

| Command | Shows |
|---|---|
| `ls -l` | Long format: permissions, owner, group, size, date |
| `ls -a` | **Hidden files** too (names starting with `.`) |
| `ls -la` | Both. This is the one to use on a new box |
| `ls -i` | The **inode number** of each file |
| `ls -lt` | Sorted by **last modified**, newest first |

![ls -la in the home directory (answer hidden)](/posts/img/htb-linux-lsla.webp)

### How to read one line of `ls -l`

```
-rw-r--r-- 1 htb-student htb-student 3771 Apr 4 2018 .bashrc
│└┬┘└┬┘└┬┘ │ └────┬────┘ └────┬────┘ └┬─┘ └────┬───┘ └──┬──┘
│ │  │  │  │   owner        group    size  last modified  name
│ │  │  │  └ number of hard links
│ │  │  └ others' permissions (r--)
│ │  └ group's permissions (r--)
│ └ owner's permissions (rw-)
└ type: - file, d directory, l link
```

**Hidden dotfiles are a goldmine.** `.bashrc` and `.profile` set up the shell, and `.bash_history` holds the commands a user has typed before. In a real pentest, the history file sometimes contains passwords someone typed by mistake.

### Inodes

Every file has an **inode**: a number that points to where its data and metadata (owner, permissions, timestamps) are stored. The filename is basically a label attached to the inode. `ls -i` shows it.

## 2. Working with files: `stat`, `/var/backups`

`stat <file>` shows everything about a single file: size, inode, permissions (in both octal like `0600` and text like `-rw-------`), owner UID/GID, and three timestamps:

- **Access**: last time it was read
- **Modify**: last time its *contents* changed
- **Change**: last time its *metadata* changed (permissions, owner)

In the lab I ran it on `/var/backups/shadow.bak`, a backup of `/etc/shadow` (where password hashes are stored). It's `0600` and owned by root, so only root can read it. **Backups of sensitive files are a classic attack target.** If the permissions on one were too loose, you could read the hashes and try to crack them.

`ls -lt` in `/var/backups` sorts the files by time, so the newest backup is at the top.

## 3. Finding things: `which` and `find`

```bash
which xxd                 # where's this program? → shows its path
find / -name "*.conf" 2>/dev/null
find / -type f -name "*.conf" -newermt 2020-03-03 -size +25k -size -28k 2>/dev/null
```

- **`which`** searches your `$PATH` and tells you where a command lives.
- **`find`** searches the filesystem by name, type, size, owner, date and more.
  - `-type f`: files only (`d` for directories)
  - `-size +25k -size -28k`: between 25 and 28 KB
  - `-newermt 2020-03-03`: modified after that date
  - `2>/dev/null` throws away "Permission denied" errors so you only see results. `2>` redirects error output, which ties back to the `>` operator from the TryHackMe post.

## The lab questions (no answers)

- **Hidden "history" file:** `ls -la` in the home directory. It starts with a dot.
- **Inode of `sudoers` in `/etc`:** `ls -i /etc | grep sudoers`.
- **Last modified file in `/var/backups`:** `ls -lt /var/backups | head`.
- **Inode of `shadow.bak`:** `stat` it, or `ls -i`.
- **Path to `xxd`:** `which`.

## Cheat sheet

```bash
ls -la            # everything, including hidden files
ls -i             # inode numbers
ls -lt            # newest first
stat <file>       # full file details + timestamps
which <cmd>       # where a program lives
find / -name "x" 2>/dev/null   # search the filesystem quietly
```

*Linux Fundamentals: progressing. Next up: file descriptors, redirection and filtering (grep, sort, cut…).*

— Tides
