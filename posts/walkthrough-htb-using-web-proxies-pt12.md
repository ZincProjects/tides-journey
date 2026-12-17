Part 12 of HTB Academy's **Using Web Proxies** — the last two sections, **Extensions** (14) and **Closing Thoughts** (15). This is the module wrap-up, so it's half "one more feature" and half "zoom out and see what we built." No flags here — the final exercise was ZAP Scanner in [Part 11](/post?slug=walkthrough-htb-using-web-proxies-pt11).

## 1. Extensions — the tools are extensible too

Both proxies can be extended by the community, so the tool grows beyond what ships in the box:

- **Burp** → the **Extensions** tab + the **BApp Store**. Sort by **Popularity** to see what people actually rely on; an *Installed* column shows what you already have.
- **ZAP** → the **Marketplace**, reached via **Manage Add-ons → Marketplace**.

> **Note:** some Burp extensions are **Pro-only**, but most are free to everyone. ZAP's are all free.

The famous ones are worth knowing by name, because several solve problems I hit earlier in this very module:

- **Turbo Intruder** (James Kettle / PortSwigger) — a *much* faster fuzzer than the built-in Intruder. This is the direct answer to the **~1 req/sec Community throttle** I complained about back in [Part 8](/post?slug=walkthrough-htb-using-web-proxies-pt8): Turbo Intruder pushes huge request volumes even on free Burp.
- **Param Miner** (also Kettle) — brute-forces **hidden, unlinked parameters** (up to 65,536 names a request), great for finding web cache poisoning and masked inputs.
- **Autorize** — automates **authorization testing** (replays a request as a lower-privileged user to catch broken access control).
- **JWT Editor** — decode, edit and re-sign **JSON Web Tokens** inline (ties straight back to the Base64/JWT lesson from Web Requests).
- **Active Scan++** — extends the active scanner's checks.
- **Retire.js** — flags known-**vulnerable JavaScript libraries**.
- Plus a long tail: J2EEScan, Backslash Powered Scanner, Java Deserialization Scanner, CMS Scanner, Headers Analyzer, HTML5 Auditor, CSRF Scanner, Software Vulnerability Scanner, and more.

The pattern that clicked: the proxy is a *platform*, not just a tool. If a workflow feels repetitive or a free-tier limit is in the way, there's usually an extension that fixes it — Turbo Intruder being the perfect example of the community routing around a paywall.

## 2. Closing thoughts — the module in one breath

And that's the module. Across fifteen sections it built up the whole web-proxy toolkit, and the throughline was always **Burp vs ZAP, free vs Pro**: what each gives you, where the paywall sits, and what the free stand-in is. The proxies are essential for web-app pentesting, but they're just as useful for **blue teams and developers** — anyone who needs to see and shape what really crosses the wire.

The module's own sign-off is advice I'm taking: work the examples, then go apply it on **real HTB boxes** and the other web-security modules. Burp and ZAP sit in the toolbox right next to **Nmap, Hashcat, Wireshark, tcpdump, sqlmap, ffuf and Gobuster** — must-haves, not nice-to-haves.

## What this module actually taught me

Looking back, the skills stack cleanly:

![The Using Web Proxies module as a stack of eight skills, each building on the last: Proxy and intercept, Repeater, Match and Replace, Encoding/Decoding, Intruder/ZAP Fuzzer, proxying command-line tools, Scanner, and Extensions — all taught across both Burp and ZAP, free versus Pro throughout.](/posts/img/web-proxies-module-map.svg)

1. **Proxy + Intercept** — see and pause the traffic; client-side validation isn't security.
2. **Repeater** — the manual request loop for probing one endpoint.
3. **Match & Replace** — automatic, rule-based rewriting of every request/response.
4. **Encoding/Decoding** — URL, Base64, and why Base64 is not encryption.
5. **Intruder / ZAP Fuzzer** — automated fuzzing with payload processors.
6. **Proxying tools** — route curl, proxychains and Metasploit through the proxy.
7. **Scanner** — crawl → passive → active → report (Burp Pro, or ZAP for free).
8. **Extensions** — grow the tool to fit the job.

The meta-lesson threaded through all of it: **automation finds the door; you still have to walk through it.** Scanners and fuzzers narrow things down, but the judgement — scope, verification, and turning a finding into an actual exploit — stays human.

**Using Web Proxies: complete.** ✅ Six days (Day 11 → Day 16), twelve write-ups. Onto the next one.

— Tides
