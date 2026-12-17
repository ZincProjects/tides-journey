A walkthrough of **Linux Fundamentals (Part 1)** on TryHackMe. Linux runs most servers, cloud machines and security tools, so being comfortable in its terminal is non-negotiable. As always, flags are hidden.

![Linux Fundamentals Part 1 — start the lab machine](/posts/img/linux-intro.webp)

## Setting up

Click **Start Lab Machine**. TryHackMe spins up an Ubuntu box and gives you a terminal in the browser. Everything below happens in that terminal.

## Moving around: `ls`, `cd`, `cat`

| Command | What it does | Example |
|---|---|---|
| `ls` | **list** what's in the current folder | `ls` |
| `cd` | **change directory** | `cd folder1` |
| `cat` | print a file's contents | `cat passwords.txt` |
| `pwd` | show where you are | `pwd` |

```bash
tryhackme@linux1:~$ ls
access.log  folder1  folder2  folder3  folder4
tryhackme@linux1:~$ cd folder
-bash: cd: folder: No such file or directory
tryhackme@linux1:~$ cd folder1
tryhackme@linux1:~/folder1$ ls
access.log  passwords.txt
```

Two things I learned from my own mistake above:

- **Names must match exactly.** `folder` doesn't exist, only `folder1` to `folder4`. Press **Tab** to autocomplete names and avoid typos.
- The `~` in the prompt means your **home folder** (`/home/tryhackme`). `cd ~` or `cd /home/tryhackme` takes you back there from anywhere.

## Searching inside files: `grep`

`access.log` is a web server log hundreds of lines long, far too much to read by eye. `grep` prints only the lines that contain a pattern:

```bash
cd /home/tryhackme
grep "THM" access.log
```

![grep finds the one matching line in a long log (flag hidden)](/posts/img/linux-grep.webp)

Only one line comes back, and it contains the flag. Every log line has the same format, so it's worth knowing what each part means:

`IP address · timestamp · request ("GET /path") · status code (404) · size · user agent (browser)`

This is exactly the skill a SOC analyst uses: search huge logs for one suspicious IP, path or keyword.

## Shell operators

![Shell operators: && and >> in action](/posts/img/linux-operators.webp)

| Operator | Meaning | Example |
|---|---|---|
| `&` | run a command **in the background** | `sleep 30 &` |
| `&&` | run the next command **only after the first one finishes successfully** | `cd folder1 && ls` |
| `>` | send output to a file, **overwriting** it | `echo "test" > thm` |
| `>>` | send output to a file, **appending** to the end | `echo "test" >> thm` |

You can see the difference between `>` and `>>` in my terminal:

```bash
echo "test" > thm    # creates/overwrites thm → 1 line
echo "test" >> thm   # appends → now 2 lines
cat thm
test
test
```

**Watch out:** `>` silently wipes whatever was in the file. When you're saving output you want to keep, like scan results, use `>>`.

---

## Cheat sheet

```bash
ls                     # list files
cd <dir>               # move into a folder
cd ~                   # back to home
cat <file>             # print a file
grep "word" <file>     # find lines containing "word"
cmd1 && cmd2           # run cmd2 only if cmd1 succeeds
cmd &                  # run in background
cmd > file             # save output (overwrite)
cmd >> file            # save output (append)
man <cmd>              # read the manual
```

*Next: Linux Fundamentals Part 2.*

— Tides
