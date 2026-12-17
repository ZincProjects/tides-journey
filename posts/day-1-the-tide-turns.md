> Water has no shape of its own. It crashes, it pulls back, it takes the shape of whatever holds it — and given enough time, it wears down stone. That's the idea behind "Tides": stay disciplined, and you get where you're going.

## Why this log

This year I studied long hours and didn't get the results. So for 2027 I'm changing the system, not just trying harder, and I'm writing it down here so I stay honest.

## What I'm working on

- **Study:** NTU Computer Science, Year 1 Semester 2 — Data Structures & Algorithms, C/C++, Computer Architecture, Probability & Statistics, OOP and AI Foundation.
- **Cybersecurity → AI security:** getting back on the path, 30–60 minutes a day. TryHackMe and PortSwigger first, then LLM and AI security.
- **Training:** 30 minutes a day, Saturday off, longer session on Sunday morning.
- **Clean living:** better sleep, less scrolling, more control.
- **Earning:** making money while I study to support myself and my family.

## The system

1. Measure output, not hours.
2. Short focused blocks (50 min on, 10 off), phone out of the room.
3. A daily tracker with streaks — and if I slip, never miss twice.

## Today

### Offence: breaking into FakeBank

My first TryHackMe lab put me on the attacking side against **FakeBank**, a practice banking web app.

- I used **dirb** (a command-line cousin of DirBuster) to brute-force directory names on the site. It tries a wordlist of common paths and reports which ones exist.
- That turned up hidden pages the normal site never links to, including an admin page.
- From there I could transfer money into the account I controlled.

**Lesson:** "hidden" isn't the same as "protected". If a page exists and isn't locked behind proper authentication, someone with a wordlist will find it.

### Defence: working the SOC

Then I switched sides and played a SOC analyst investigating an ongoing attack on FakeBank.

- Reviewed the logs for **dave.saunders**, the user whose account had been compromised.
- **Contained** the attack by disabling his account.
- **Updated the threat intelligence platform** with what we'd learned about the attacker, so the indicators can be caught next time.
- **Filed an incident report** to close it out.

**Lesson:** attackers and defenders look at the same events from opposite ends. Seeing the attack first made the logs much easier to read.

### Side quest: how phishing really works

A side quest showed how much an attacker can learn about you without touching your phone, then use it against you.

- **Phones leak by default.** Just visiting a page shares your device type, browser, language, timezone and rough location.
- **Knowing you isn't proof.** A message that uses your name and device can still be fake. Check the sender's domain, not how much they know about you.
- **Urgency is bait.** "Act within 30 minutes" is there to stop you pausing to check. Real services don't threaten to suspend you over a link.

### Search skills: the researcher's toolkit

Half of security is knowing where to look.

- **Shodan** — a search engine for internet-connected devices. Instead of web pages, it indexes servers, cameras and routers, and which ports and software they expose.
- **VirusTotal** — upload a file, URL or file hash and it's checked by dozens of antivirus engines at once, to tell you whether it's likely malicious.
- **CVE** — the standard ID for a publicly known vulnerability (e.g. `CVE-2024-XXXXX`). Severity comes from its **CVSS score** (0–10), shown on databases like NVD.
- **GitHub** — researchers publish proof-of-concept code for CVEs here, which helps defenders test whether they're actually affected.
- **`man`** — the manual for Linux commands. `man dirb` shows every option a tool has, so you're not guessing flags.

### Rooms completed

- ✅ Offensive Security Intro
- ✅ Defensive Security Intro
- ✅ Phishing side quest
- ✅ Search Skills
- ✅ Linux Fundamentals Part 1 (in progress)
- ✅ HTB Academy: Intro to Academy

Day 1 done. See you tomorrow.

— Tides
