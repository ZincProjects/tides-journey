Part 10 of HTB **Introduction to Web Applications**, section 16: **Public Vulnerabilities**. Part 9 was about finding bugs yourself. This part is about the bugs someone has **already found and published**, and why checking for those is the very first step on any web target. The lab answer is hidden.

## 1. Why public vulnerabilities come first

The most dangerous back-end bugs are the ones you can hit **from outside**, without any access to the server, that end with you **controlling it**. That's exactly what external penetration testing looks for.

Popular software, open-source or commercial, is tested by thousands of researchers. When someone finds a bug, it usually gets patched, published and given a **CVE** ID. Researchers often release a **proof-of-concept (PoC) exploit** too. So if a target runs a known app, the fastest win is: **find its version, then look for public exploits for that version.**

## 2. Step 1: find the version

You can't look up vulnerabilities without knowing exactly what's running. Places the version often hides:

| Where | What to look for |
|---|---|
| Page source | `<meta name="generator" content="WordPress 6.x">`, version numbers in CSS/JS file names (`?ver=5.2.1`) |
| Response headers | `Server:`, `X-Powered-By:` (Part 6) |
| Default files | `readme.html`, `CHANGELOG.txt`, `/license.txt` |
| Page footer | "Powered by ... v1.2" |
| Tools | Wappalyzer, WhatWeb |

## 3. Step 2: search for public exploits

| Source | What it's for |
|---|---|
| **Exploit-DB** (`searchsploit` in the terminal) | Archive of public exploits, searchable offline on the Pwnbox |
| **NVD** (nvd.nist.gov) | Official CVE details and severity scores |
| **Rapid7 / Metasploit** | Ready-made exploit modules |
| **GitHub** | PoCs published by researchers (Day 1's search skills) |

```bash
searchsploit wordpress 5.0        # search Exploit-DB from the terminal
searchsploit -m 12345             # copy exploit #12345 to the current folder
```

**Always read an exploit before running it.** Public PoCs can be broken, written for a slightly different version, or occasionally malicious.

## 4. CVSS: how severe is it?

The **Common Vulnerability Scoring System (CVSS)** is the industry standard for rating how bad a vulnerability is, from **0 to 10**. Organisations use it to decide what to patch first.

A score is built from three groups of metrics:

| Group | Measures | Who sets it |
|---|---|---|
| **Base** | The bug itself: how it's reached, how hard it is, what it affects | Published with the CVE |
| **Temporal** | Things that change over time: is there a working exploit? a patch? | Updated as things change |
| **Environmental** | How much it matters in **your** organisation | Your own team |

**NVD** publishes **Base** scores for almost every public CVE. Temporal and environmental adjustments are left to whoever is using the score.

### The rating bands

| Severity | CVSS v2.0 | CVSS v3.x |
|---|---|---|
| None | — | 0.0 |
| Low | 0.0–3.9 | 0.1–3.9 |
| Medium | 4.0–6.9 | 4.0–6.9 |
| High | 7.0–10.0 | 7.0–8.9 |
| Critical | — | 9.0–10.0 |

Notice that v2 has **no "Critical" band**. The same bug can be "High" under v2 and "Critical" under v3, so always say **which version** a score comes from.

### Reading a vector string

Every score comes with a **vector** that shows how it was calculated. Shellshock (CVE-2014-6271, from Parts 6 and 9) has this CVSS v2 vector:

```text
AV:N/AC:L/Au:N/C:C/I:C/A:C
```

| Part | Meaning | Shellshock |
|---|---|---|
| `AV` Access Vector | Where the attacker needs to be | `N` = over the network |
| `AC` Access Complexity | How hard it is to pull off | `L` = low |
| `Au` Authentication | Login needed? | `N` = none |
| `C` / `I` / `A` | Impact on Confidentiality / Integrity / Availability | `C` = complete, for all three |

Network-reachable, easy, no login, total impact: that's the worst possible combination, which is why Shellshock scores a perfect **10.0** under v2. Being able to read a vector tells you more than the number alone. A 9.x that needs local access is a very different problem from one that works over the internet.

## 5. Back-end server vulnerabilities

Public bugs aren't only in web apps. The **web server** and other back-end components have them too:

- **Web servers** are the most exposed, because they're reachable over the network by design. Shellshock is the module's example: Apache servers running CGI scripts could be taken over with a single HTTP request.
- **The OS and the database** usually aren't reachable from outside. Their bugs are used **after** getting a foothold (through an external bug, or during an internal pentest) to **escalate privileges** or **move to other servers** on the network.

Not being reachable from outside doesn't make them unimportant. They're what turns a small foothold into full control, so they still need patching.

### Honest notes

- **Shellshock wasn't an Apache bug.** It was a bug in **GNU Bash**. Apache was just one popular way to reach it, through `mod_cgi`, which passes HTTP headers to Bash scripts as environment variables. SSH, DHCP clients and other software were affected the same way.
- **The module says the current systems are CVSS v2 and v3.** That's out of date. **CVSS v4.0** was released in November 2023 (it renamed "Temporal" to "Threat" metrics), and **NVD stopped adding new v2 scores in 2022**. For older CVEs like the one in this lab, v2 scores are still on NVD, which is why the question asks for one.
- **CVSS measures severity, not risk.** A 9.8 on a server nobody can reach may matter less than a 6.5 on your login page. That's exactly what the environmental metrics are for, and why a pentest report explains impact instead of just quoting the number.

## 6. The lab question (no answer)

- **What is the CVSS v2.0 score of CVE-2017-0144?** Search the CVE on **NVD** and find the CVSS section. NVD lists several versions, so make sure you read the **v2.0** score and not the v3.x one, because they're different numbers.

Fun fact for context: CVE-2017-0144 is the SMBv1 bug behind **EternalBlue**, the exploit the **WannaCry** ransomware used in 2017. Look at its vector string too and see if you can explain why it scores so high.

## Cheat sheet

```text
Public vuln workflow: find version → search exploits → read PoC → test
Version clues: meta generator, ?ver= in file names, Server/X-Powered-By, readme/CHANGELOG, Wappalyzer
Exploit sources: searchsploit (Exploit-DB) · NVD · Rapid7/Metasploit · GitHub
CVSS 0–10: Base (the bug) · Temporal/Threat (exploit/patch status) · Environmental (your org)
v2: Low <4 · Medium 4–6.9 · High 7–10        v3: … High 7–8.9 · Critical 9–10
Vector: AV (where) · AC (how hard) · Au/PR (login?) · C/I/A (impact)
Shellshock = Bash bug reached via Apache mod_cgi · v2 10.0
External bugs = foothold · OS/DB bugs = privesc and pivoting
CVSS = severity, not risk
```

*Introduction to Web Applications: about 94% done. One section left: the Next Steps.*

— Tides
