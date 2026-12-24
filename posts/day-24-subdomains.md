Day 24. Things have slowed down here — I've started a **computer vision project** that's eating most of my focus, so the daily cadence is officially on pause. But I'm still chipping at HTB when I get a clear hour, and today was section 6 of **Information Gathering**: **Subdomains**. Logging it so the chain doesn't vanish entirely.

This was the section that reframed how I think about a target. Everything up to now — WHOIS, DNS records, `dig` — has been about the main domain. But the actual **attack surface** mostly isn't the main domain. It's the subdomains: the `dev` and `staging` boxes with the guardrails off, the admin portals nobody meant to leave reachable, the legacy app still running three CVEs behind. The line I wrote down: *the main site is the front door everyone hardened; the subdomains are the side windows nobody remembers to lock.*

Then the two ways to find them, which map neatly onto the active/passive split I met back in section 1. **Active** means talking to the target's DNS — a zone transfer (AXFR), which dumps the whole zone in one go if a server's misconfigured but is locked down almost everywhere now, and brute-forcing with a wordlist (`dnsenum`, `ffuf`, `gobuster`). **Passive** means never touching the target: the big one is **Certificate Transparency logs** — every TLS cert is public and lists its hostnames in the SAN field, so `crt.sh` is basically a free directory of a company's subdomains. Plus `site:` searches and DNS aggregators.

The takeaway that stuck is the *ordering*: go passive first. It's silent, instant, and often hands you most of the surface before the target knows you exist — then you brute-force to dig out the internal-only names that never showed up in a cert or a search index. Free and quiet before loud and thorough.

**Today's write-up:**

- [Information Gathering Part 6: Subdomains](/post?slug=walkthrough-htb-info-gathering-web-pt6)

Slower season, but not a stopped one. Back to the CV project. 🌊

— Tides
