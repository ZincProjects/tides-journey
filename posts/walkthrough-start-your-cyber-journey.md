A walkthrough of the first module in TryHackMe's **Cyber Security 101** path: *Start Your Cyber Security Journey*. I'm writing up what each room teaches and the commands and tools behind it. I've left out flags and answers so you can still earn them yourself.

## 1. Offensive Security Intro

![Offensive Security Intro room, 100% complete](/posts/img/offensive.webp)

**What it is:** offensive security means testing systems the way an attacker would, so the holes are found by you and not by a criminal. The target is **FakeBank**, a deliberately vulnerable practice bank.

**How it works:**

1. **Think like a hacker.** Websites often have pages that exist but aren't linked from anywhere.
2. **Start the lab.** You get a browser-based attack machine and the FakeBank site.
3. **Find hidden pages** with `dirb`, a directory brute-forcer:

   ```bash
   dirb http://<target-url>
   ```

   dirb takes a wordlist of common names (`admin`, `login`, `backup`…) and requests each one. Anything that doesn't return "not found" gets reported.
4. **Attack the admin page.** One of the discovered pages is an admin panel that isn't properly protected, and it lets you move money between accounts.

**Takeaway:** security through obscurity fails. If a page is only "protected" by being hard to find, a wordlist will find it.

## 2. Defensive Security Intro

![Defensive Security Intro room, 100% complete](/posts/img/defensive.webp)

**What it is:** the other side, working in a **SOC** (Security Operations Centre) while FakeBank is under attack.

**How it works (the incident response flow):**

1. **Detect:** alerts show suspicious activity on a user account.
2. **Investigate:** review the logs for the affected user to see what the attacker did and from where.
3. **Contain:** disable the compromised account so the attacker can't keep using it.
4. **Share intelligence:** add the attacker's indicators (IPs, domains and so on) to the **threat intelligence platform**, so other defences can block them.
5. **Report:** file an incident report with the details of what happened.

**Takeaway:** offence and defence are two views of the same events. Knowing how the attack worked makes the logs readable.

## 3. Side quest: how phishing works

![Side quest complete: 5/5 signals found, 3/3 red flags spotted](/posts/img/sidequest.webp)

A short interactive quest on how attackers collect data about you and turn it into a convincing phishing message.

- **Phones leak by default.** Simply visiting a page reveals your device type, browser, language, timezone and approximate location.
- **Knowing you isn't proof.** A message that uses your name and device details can still be fake. **Check the sender's domain**, not how much the message knows about you.
- **Urgency is bait.** "Act within 30 minutes" is designed to stop you thinking. Legitimate services don't threaten suspension over a link.

## 4. Search Skills

![Search Skills room, 100% complete](/posts/img/search.webp)

Knowing *where* to look is a core security skill. The tools covered:

| Tool | What it's for |
|---|---|
| **Shodan** | Search engine for internet-connected devices: servers, cameras, routers, and the ports and software they expose |
| **VirusTotal** | Scan a file, URL or file hash with dozens of antivirus engines to see whether it's malicious |
| **CVE** | Standard IDs for publicly known vulnerabilities, e.g. `CVE-2024-XXXXX`. Severity is rated by the **CVSS** score (0–10) |
| **GitHub** | Researchers publish proof-of-concept code for CVEs here, useful for checking whether a system is really affected |
| **`man` pages** | The built-in manual for Linux commands: `man dirb`, `man grep`… |

**Takeaway:** don't memorise every flag of every tool. Know how to look it up quickly and accurately.

---

*Next: Linux Fundamentals.*

— Tides
