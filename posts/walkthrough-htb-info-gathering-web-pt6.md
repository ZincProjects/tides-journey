Part 6 of HTB Academy's **Information Gathering - Web Edition**, section 6 — **Subdomains**. [Part 5](/post?slug=walkthrough-htb-info-gathering-web-pt5) was about querying a domain's DNS with `dig`. This section is where recon gets genuinely exciting: most of a target's *attack surface* isn't the main domain at all — it's hiding in the subdomains.

## What subdomains are, and why I care

So far everything's been about the main domain (`example.com`) and its records. But underneath sits a whole network of **subdomains** — extensions a company spins up to separate parts of its operation: `blog.example.com`, `shop.example.com`, `mail.example.com`, and so on.

The reason they matter for a pentester: subdomains routinely host things **that aren't linked from the main website** — stuff the owner half-forgot was even exposed. The module's four categories are exactly the ones that keep showing up in real breaches:

- **Development & staging environments.** Companies test new features on a subdomain before it goes live. Because it's "just a test box," the security is often relaxed — so these carry bugs and leak sensitive data the production site wouldn't.
- **Hidden login portals.** Admin panels and internal logins that were never meant to be found from the outside. If you can reach the door, you can start knocking.
- **Legacy applications.** Old, forgotten apps left running on a subdomain — frequently unpatched, with *known* CVEs waiting to be looked up (which ties straight back to the CVSS/searchsploit work from the earlier module).
- **Sensitive information.** Subdomains that inadvertently expose confidential documents, internal data, or config.

The mental model that clicked for me: **the main site is the front door everyone's hardened; the subdomains are the side windows nobody remembers to lock.**

## Subdomain enumeration

**Subdomain enumeration** is the process of systematically finding and listing those hosts. From DNS's point of view a subdomain is usually just an **`A`** record (or **`AAAA`** for IPv6) mapping the name to an IP — and sometimes a **`CNAME`** aliasing it to somewhere else (which, as pt4 noted, is where dangling-CNAME takeovers live). There are two ways to go hunting.

![Two approaches to subdomain enumeration side by side. ACTIVE (you talk straight to the target's DNS): a DNS zone transfer / AXFR, where one misconfigured server dumps every record — a jackpot but locked down almost everywhere now; and brute-force, throwing a wordlist of guesses at the domain with tools like dnsenum, ffuf and gobuster plus SecLists, keeping the names that resolve — more thorough but noisy, since every query lands in the target's logs. PASSIVE (you never touch the target): Certificate Transparency logs, where every public TLS cert lists its hostnames in the SAN field, readable at crt.sh; search engines using the site: operator; and DNS aggregators like VirusTotal — stealthy with zero footprint, but it only finds what is already public. Run passive first for the free, silent wins, then brute-force to fill the gaps.](/posts/img/subdomain-enum.svg)

### 1. Active enumeration — talk to the target's DNS

Active means you interact **directly** with the target's DNS servers.

- **DNS zone transfer (AXFR).** A zone transfer is meant to sync records between name servers. If one is **misconfigured** to allow anyone to ask, it hands over the *entire* zone — every subdomain in one shot. It's the jackpot outcome… and it's **rarely successful** today because it's such an obvious misconfiguration that almost everyone has locked it down. Still worth a 5-second try (`dig axfr @ns1.example.com example.com`) precisely *because* when it works, you're done.
- **Brute-force enumeration.** The workhorse. You take a **wordlist** of likely subdomain names (`dev`, `staging`, `vpn`, `admin`, `mail`…) and systematically test each against the target, keeping the ones that resolve. Tools like **`dnsenum`**, **`ffuf`** and **`gobuster`** automate it, chewing through common-name wordlists or custom lists built on patterns you've spotted.

### 2. Passive enumeration — never touch the target

Passive means you find subdomains from **external sources**, without sending a single packet to the target's DNS.

- **Certificate Transparency (CT) logs.** This is the big one. Every SSL/TLS certificate issued is logged to **public** CT logs, and certs list all the hostnames they cover in the **Subject Alternative Name (SAN)** field. So the logs are effectively a public ledger of subdomains people have requested certs for — a genuine treasure trove. (In practice: `crt.sh`.)
- **Search engines.** Google or DuckDuckGo with the **`site:`** operator (`site:example.com`) filters results down to one domain's indexed hosts.
- **DNS aggregators.** Various online databases pull DNS data from many sources, so you can search for a target's subdomains without ever querying it yourself.

## Active vs passive — and why you want both

The two approaches trade off the same way the whole recon module keeps framing it:

- **Active** gives you more **control** and more **complete** discovery (brute-force can surface a `dev` box that never got a public cert and was never indexed) — but it's **detectable**: every lookup is a line in the target's logs.
- **Passive** is **stealthy** and effectively free — but it can only find what's **already public**, so it'll miss anything that never hit a CT log or a search index.

> **Honest note — the playbook this implies.** Do **passive first**: pull crt.sh and the aggregators, because it's silent, instant, and often hands you 80% of the surface before the target even knows you exist. *Then* bring out active brute-forcing to fill the gaps — the internal-only `dev`/`staging`/`admin` names that were never certificated. The module says to combine both for a "thorough and effective strategy," and the ordering is the practical part: **free and quiet before loud and thorough.** And the usual caveat still stands — only enumerate domains you're **authorised** to test; brute-forcing someone else's DNS is both noisy *and* potentially unlawful.

## Key takeaways

1. The real attack surface lives in **subdomains**, not the main domain — dev/staging boxes, hidden logins, legacy apps, leaked data.
2. A subdomain is just an **`A`/`AAAA`** record (sometimes a **`CNAME`**) — enumeration is the act of finding them all.
3. **Active** = talk to the target: **zone transfer** (jackpot, rarely works) and **brute-force** (`dnsenum`/`ffuf`/`gobuster` + wordlists). Thorough but logged.
4. **Passive** = external sources: **CT logs** (`crt.sh`, the SAN field), **`site:`** search, DNS aggregators. Stealthy but only sees what's public.
5. **Passive first, then active** — quiet wins before noisy ones — and always within scope.

**Practice (test yourself):**
1. You want to find subdomains *without* sending any traffic to the target. Name two sources.
2. What field in a TLS certificate lists the hostnames it covers, and why is that useful?
3. Why is a DNS zone transfer "the jackpot" — and why does it almost never pay out?
4. Which approach would find an internal-only `dev.example.com` that has no public certificate — active or passive, and why?

**Next:** going deeper on the tools that automate all of this.

— Tides
