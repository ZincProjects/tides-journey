Day 16: section 12 of **Using Web Proxies**, **Burp Scanner** — and after a week of learning to do everything by hand, this is the section that does it all automatically. Which is exactly why it comes with an asterisk.

The whole thing is one pipeline: set your scope, let the **Crawler** map the site, run a **Passive Scan** (reads the responses you've already seen, sends nothing new, flags *potential* issues with a confidence rating), then unleash the **Active Scan** — the heavy one that actually fires XSS / SQLi / command-injection payloads at every parameter and verifies what it finds. At the end it generates a tidy report with a severity-by-confidence matrix, proof-of-concept, and remediation notes.

Two things stuck with me today, and they're both about restraint rather than features:

**Scope is the whole game.** The active scanner sends *real attacks*. So the first move — before any scanning — is defining scope and **excluding dangerous endpoints**, the logout function especially (or the scanner logs itself out mid-run). Point that firepower somewhere you're not authorised and you've crossed a line that has nothing to do with Burp. The tool is one click; the judgement is everything.

**The report is not the deliverable.** The module says it plainly and I agree: never just export Burp's report and hand it to a client. Automated scanners throw false positives. The report is *raw material* — you verify every finding yourself, cut the noise, explain the business impact, and write the actual report. The scanner gives you notes; the conclusions are yours.

And the honest catch I had to flag in the write-up: **Burp Scanner is Pro-only.** After nine sections of free tooling, this one's locked behind the paid tier. On Community it's knowledge-for-later — and the free stand-in for an active scanner is OWASP ZAP.

Which is exactly where section 13 went — **ZAP Scanner**, the free answer to the thing I'd just been told I couldn't use. Same pipeline (Spider → passive → active → report), and this time I can actually run it. The nice touches: the **passive scanner runs automatically** as the Spider crawls, so alerts show up before you even start attacking; and the **HUD** overlays the controls right onto the page in ZAP's browser, which feels very different to Burp's panels.

But section 13's exercise is where it got real. The question doesn't just want a scan — it wants you to *run ZAP Scanner, find the high-level vulnerability, and use it to read the flag at `/flag.txt`.* So the scan is step one; you then have to **exploit** the High injection finding to actually read the file. Finding ≠ exploiting. I'm keeping the flag out of the write-up as always — just the method, which is the real lesson: a scanner finds the door, but you still have to walk through it. That's the handoff from automated tooling back to manual skill, and it's a good note to be sitting on as this module winds down.

And then I just... finished the module. Sections 14 and 15 came quickly — **Extensions** and **Closing Thoughts** — so Day 16 ended up being the whole back third of Using Web Proxies in one sitting.

**Extensions** was the satisfying one. Both Burp (BApp Store) and ZAP (Marketplace) let the community bolt on new capabilities, and the headline extension — **Turbo Intruder** — is the *direct fix* for the ~1 req/sec throttle I was grumbling about back in Part 8. So the free-tier limit I'd written off? There's a community extension that routes straight around it. The proxy isn't a tool, it's a platform. Param Miner, Autorize, JWT Editor, Retire.js, Active Scan++ — a whole ecosystem.

And then the module was done. Six days, Day 11 to Day 16, from "what even is a web proxy" to running full vulnerability scans and knowing when the tool stops and the tester starts. The closing-thoughts line that stuck: these sit in the toolbox next to Nmap, Wireshark, sqlmap, ffuf and Gobuster — not optional. The meta-lesson I'm carrying out of it: **automation finds the door; you still have to walk through it.**

And then the **Skills Assessment** — the module's final boss, and the part that actually proved I'd learned something. Four questions, and not one of them is a single trick: a "disabled" button you re-enable by killing the client-side attribute, a cookie encoded in *layers* you peel one at a time, then — the mean one — fuzzing the last character of a half-an-md5 cookie while **re-encoding every single payload** through those same layers, and finally proxying **Metasploit** through Burp to capture a request a module was firing so I could read a directory out of its traversal path. That third one fused Intruder and encoding into one attack and really made it click: these tools aren't separate party tricks, they're one workflow. Intercept, decode, fuzz, proxy — and a real target needs all of it at once. (Flags all withheld in the write-up, obviously. Go earn your own.)

**Today's write-ups:**

- [Using Web Proxies Part 10: Burp Scanner (Crawl, Passive, Active & Reporting)](/post?slug=walkthrough-htb-using-web-proxies-pt10)
- [Using Web Proxies Part 11: ZAP Scanner (the free Burp Scanner)](/post?slug=walkthrough-htb-using-web-proxies-pt11)
- [Using Web Proxies Part 12: Extensions & Module Wrap-Up](/post?slug=walkthrough-htb-using-web-proxies-pt12)
- [Using Web Proxies Part 13: Skills Assessment](/post?slug=walkthrough-htb-using-web-proxies-pt13)

**Using Web Proxies: complete — skills assessment and all.** ✅ One module down, straight into the next. 🌊

— Tides
