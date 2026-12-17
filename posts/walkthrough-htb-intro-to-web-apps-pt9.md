Part 9 of HTB **Introduction to Web Applications**, section 15: **Common Web Vulnerabilities**. Everything from the last eight parts comes together here: four bug classes that show up on real pentests again and again, all from the **OWASP Top 10**. The lab answer is hidden.

## Why manual testing still matters

Public exploits only exist for public software. If the app was **built in-house**, or nobody has published an exploit for it, you have to find the bugs yourself. And even a well-known app can be vulnerable through a **misconfiguration** the developers made when setting it up. That's why these four categories are worth knowing by heart.

## 1. Broken authentication and broken access control

Two related but different failures:

| | Broken authentication | Broken access control |
|---|---|---|
| Question it fails | *Who are you?* | *What are you allowed to do?* |
| Example | Logging in without valid credentials | A normal user opening the admin panel |

This is the authentication vs authorization split from the Networking module, now as actual bugs. IDOR (Part 8's lab) and the `roleid` trick (Part 1) are both **broken access control**.

### The module's example: an auth bypass

College Management System 1.2 let anyone log in by typing this into the **email** field, with any password:

```text
' or 0=0 #
```

Here's why it works. Suppose the login check looks something like:

```sql
SELECT * FROM users WHERE email = '<input>' AND password = '<input>';
```

With that payload as the email, it becomes:

```sql
SELECT * FROM users WHERE email = '' or 0=0 #' AND password = 'anything';
```

1. `'` closes the email string early.
2. `or 0=0` is always true, so every row matches.
3. `#` starts a **comment** in MySQL, so the password check is thrown away.

The database returns users, the app sees a match, and you're in, usually as the **first user in the table**, which is often the admin.

**Honest note:** the module files this under broken authentication, but the *technique* is **SQL injection** (Part 7). The result is an authentication bypass. Real bugs often belong to more than one category, so it helps to describe both: what went wrong (unsanitised input in a query) and what it lets you do (log in as anyone).

## 2. Malicious file upload

If an app lets you upload files and doesn't check them properly, you can upload a **script** instead of a picture. On a PHP server, a `.php` file uploaded into a folder the web server serves will **run** when you visit it. That gives you command execution on the server, often called a **web shell**.

Developers often try to block this with weak checks that can be bypassed:

| Weak check | Bypass idea |
|---|---|
| Only checks the extension ends in `.jpg` | Double extension like `shell.php.jpg`, or other extensions PHP runs (`.phtml`, `.php5`) |
| Only checks the `Content-Type` header | Change `Content-Type: application/x-php` to `image/jpeg` in Burp |
| Only checks the file in JavaScript | Skip the browser and send the request directly (Part 2: front-end checks don't count) |

**Prevention:** check the file type on the server using an **allowlist**, check the actual file contents, rename uploads, and store them somewhere the web server **won't execute** them.

## 3. Command injection

Some apps run **operating system commands** behind the scenes, for example a "ping this IP" feature that runs `ping <your input>`. If your input goes straight into the command, you can add **your own command** after it:

```text
8.8.8.8 | whoami
8.8.8.8 ; cat /etc/passwd
```

The shell operators from Linux Fundamentals are the tools here:

| Operator | Effect |
|---|---|
| `;` | Run the next command after the first |
| `&&` | Run it if the first succeeds |
| `\|\|` | Run it if the first fails |
| `\|` | Pipe the first command's output into the second |
| `` `cmd` `` / `$(cmd)` | Run `cmd` first and insert its output |

The module's real-world example is the WordPress plugin **Plainview Activity Monitor 20161228**, which took an `ip` value and ran it in a command. Adding `| COMMAND` after the IP ran any command you liked.

This bug is common because developers either don't sanitise input or use **weak filters** (like blocking `;` but forgetting `|`). **Prevention:** avoid calling the shell at all (use the language's built-in functions), or strictly validate the input against an allowlist (an IP address should only ever contain digits and dots).

## 4. SQL injection (SQLi)

The same idea, aimed at the **database** instead of the operating system. When the app builds a SQL query by pasting in user input (the search box from Part 7), you can change the query itself. The auth bypass above is one example. Others include dumping whole tables or, on some setups, reading files from the server.

**Prevention:** prepared statements, as shown in Part 7.

## The pattern behind all four

Three of the four (auth bypass by SQLi, command injection, SQL injection) are the **same mistake** as XSS from Part 4:

> **User input treated as code.** HTML and JavaScript for XSS, SQL for SQLi, shell commands for command injection.

File upload is a close cousin: user-supplied **files** treated as code. And broken access control is the other big lesson of the module: **the server trusts what the client says** about who it is or what it's allowed to see.

### Where these sit in OWASP

In the **OWASP Top 10 (2021)**, **Broken Access Control** is **#1**, and **Injection** (SQLi, command injection and XSS together) is #3. "Broken Authentication" was renamed **Identification and Authentication Failures** (#7). The names shift between editions, so it's worth checking the current list rather than memorising numbers.

## The lab question (no answer)

- **Which of the four categories does CVE-2014-6271 belong to?** Look the CVE up on **NVD** (or any CVE database) and read the description. Ask yourself: what does the attacker end up being able to do on the server, and through what? Then match it to one of the four categories above.

This question is good practice for a real skill: **reading a CVE and classifying it** quickly. On a pentest you'll find versions, look up their CVEs, and need to know in seconds whether a bug gives you data, access or code execution.

## Cheat sheet

```text
Broken authentication = who are you? (log in without valid creds)
Broken access control = what can you do? (user → admin panel, IDOR) · OWASP #1
Auth bypass via SQLi: ' or 0=0 #   (close string, always true, comment out the rest)
File upload: .php web shell · bypass ext/Content-Type/JS checks · fix: allowlist, no-exec folder
Command injection: ; && || | `cmd` $(cmd) · fix: no shell, strict allowlist
SQL injection: input pasted into queries · fix: prepared statements
All injection = input treated as code
CVE → NVD description → what can the attacker do? → category
```

*Introduction to Web Applications: about 88% done. Next: public vulnerabilities, then the module's final section.*

— Tides
