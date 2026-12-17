Part 1 of HTB Academy's **Information Gathering - Web Edition** \u2014 a new module, and a natural next step after Web Requests and Using Web Proxies. Those taught me how to *read and manipulate* traffic to a target. This module is about the step that comes **before** any of that: finding the target's attack surface in the first place. Section 1 is the Introduction, and it's all about one distinction \u2014 active vs passive recon.

## What web reconnaissance is

**Web reconnaissance** is the systematic collection of information about a target website or web application. It's the foundation of a real assessment \u2014 the preparatory phase before any deeper analysis or exploitation \u2014 and it's the first stage of the **Information Gathering** phase of the penetration testing process.

The primary goals:

- **Identifying assets** \u2014 all the publicly reachable pieces of the target: web pages, subdomains, IP addresses, technologies in use. The full picture of their online presence.
- **Discovering hidden information** \u2014 things accidentally exposed: backup files, config files, internal docs. Often the best entry points.
- **Analysing the attack surface** \u2014 assessing the technologies, configurations and possible entry points for exploitation.
- **Gathering intelligence** \u2014 info useful for later exploitation or social engineering: key personnel, email addresses, patterns of behaviour.

The nice framing from the module: *attackers* use this to tailor attacks and bypass defences; *defenders* use the exact same recon to find and patch things before attackers get there. Same skill, both sides of the fence.

## The big split: active vs passive

Everything in recon falls into one of two buckets, and the difference is simply **do you touch the target or not.**

![Active vs passive reconnaissance: active recon interacts directly with the target (port scanning, vuln scanning, banner grabbing, spidering) and carries a higher risk of detection; passive recon only uses third-party and public sources (search engines, WHOIS, DNS, archives, social media, code repos) and is very low risk.](/posts/img/active-vs-passive-recon.svg)

### Active reconnaissance \u2014 you interact with the target

The attacker directly engages the target system. More direct and comprehensive, but it leaves traces (IDS/firewall logs, alerts). The techniques from the module, with their detection risk:

- **Port scanning** (Nmap, Masscan, Unicornscan) \u2014 find open ports/services. *High risk.*
- **Vulnerability scanning** (Nessus, OpenVAS, Nikto) \u2014 probe for known flaws; these *send exploit payloads* security tools can spot. *High risk.*
- **Network mapping** (traceroute, Nmap) \u2014 map topology and hops. *Medium\u2013high.*
- **Banner grabbing** (Netcat, curl) \u2014 read service banners to identify software/version. *Low.*
- **OS fingerprinting** (Nmap `-O`, Xprobe2) \u2014 identify the operating system. *Low.*
- **Service enumeration** (Nmap `-sV`) \u2014 nail down exact service versions (e.g. Apache 2.4.50). *Low.*
- **Web spidering** (Burp/ZAP Spider, Scrapy) \u2014 crawl the site to map pages and hidden resources. *Low\u2013medium.* (This is exactly the Spider/Crawler I just met in Using Web Proxies.)

### Passive reconnaissance \u2014 you never touch the target

Here you gather info **without directly interacting** with the target \u2014 you query third-party and public sources instead. Almost no detection risk, because you're just doing normal internet activity. The techniques:

- **Search engine queries** (Google, DuckDuckGo, Shodan) \u2014 employees, social profiles, exposed assets. *Very low.*
- **WHOIS lookups** \u2014 domain registration details (that's section 2). *Very low.*
- **DNS** (dig, nslookup, dnsenum, fierce) \u2014 subdomains, mail servers, infrastructure. *Very low.*
- **Web archive analysis** (Wayback Machine) \u2014 historical snapshots of the site. *Very low.*
- **Social media analysis** (LinkedIn, etc.) \u2014 employees, roles, social-engineering targets. *Very low.*
- **Code repositories** (GitHub, GitLab) \u2014 exposed credentials or vulnerabilities in public code. *Very low.*

## The mental model I'm taking away

The rule of thumb: **passive first, active later.** Start with everything you can learn *without* sending a single packet to the target \u2014 it's free, silent, and often turns up more than you'd expect. Only once you've exhausted the public record do you start actively poking the target, where every probe is a chance to get logged or blocked. It's the recon version of the same lesson Web Proxies kept teaching: know exactly what you're sending, and why.

## Key takeaways

1. **Recon = find the attack surface before you attack it.** Four goals: identify assets, find hidden info, analyse the attack surface, gather intelligence.
2. **Active recon** interacts with the target directly (scanning, banner grabbing, spidering) \u2014 more thorough, **higher detection risk**.
3. **Passive recon** uses only public/third-party sources (search engines, WHOIS, DNS, archives) \u2014 almost **zero detection risk**.
4. **Do passive first.** Spend the silent budget before you make noise.
5. Same recon serves attackers (tailor attacks) and defenders (patch first).

**Next:** section 2 \u2014 WHOIS, the first passive technique.

\u2014 Tides
