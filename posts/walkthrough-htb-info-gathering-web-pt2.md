Part 2 of HTB Academy's **Information Gathering - Web Edition**, section 2 \u2014 **WHOIS**. This is the first concrete *passive* recon technique, and it's a lovely place to start: one command, zero packets sent to the actual target, and you already know who owns the domain, when they registered it, and what name servers it runs on.

## What WHOIS is

**WHOIS** is a query/response protocol for looking up **registered internet resources**. It's best known for domain names, but it also covers IP address blocks and autonomous systems (ASNs). The module's framing is perfect: think of it as a **giant phonebook for the internet** \u2014 you look up who owns, or is responsible for, an online asset.

You query it with the `whois` command:

```
whois inlanefreight.com
[...]
Domain Name: inlanefreight.com
Registry Domain ID: 2420436757_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.registrar.amazon
Registrar URL: https://registrar.amazon.com
Updated Date: 2023-07-03T...
Creation Date: 2019-08-05T...
[...]
```

A typical WHOIS record carries:

- **Domain Name** \u2014 the domain itself.
- **Registrar** \u2014 the company it was registered through (GoDaddy, Namecheap, Amazon\u2026).
- **Registrant Contact** \u2014 the person/org that registered it.
- **Administrative Contact** \u2014 who manages the domain.
- **Technical Contact** \u2014 who handles its technical side.
- **Creation & Expiration Dates** \u2014 when it was registered and when it lapses.
- **Name Servers** \u2014 the servers that resolve the domain to an IP.

## A little history

Nice bit of internet trivia from the module: WHOIS traces back to **Elizabeth Feinler**, a computer scientist who shaped the early internet. In the **1970s**, Feinler and her team at the **Stanford Research Institute's Network Information Center (NIC)** needed a way to track the growing number of resources on the **ARPANET** (the internet's precursor). Their answer was the **WHOIS directory** \u2014 a rudimentary but groundbreaking database of network users, hostnames and domains. The protocol I'm typing in 2026 is a direct descendant of a 50-year-old system.

## Why WHOIS matters for recon

This is a goldmine for the reconnaissance phase. Three angles the module highlights:

- **Identifying key personnel** \u2014 records often expose names, emails and phone numbers of the people managing the domain. That's raw fuel for **social engineering** and **phishing** target selection.
- **Discovering network infrastructure** \u2014 name servers and IP addresses hint at the target's infrastructure, which can point to **entry points or misconfigurations**.
- **Historical data analysis** \u2014 services like **WhoisFreaks** keep *historical* WHOIS records, so you can see how ownership, contacts or technical details changed over time, and track the evolution of a target's digital footprint.

Everything here is **passive**, with **very low detection risk** \u2014 you're querying a registrar's database, not the target's servers. Classic "spend the silent budget first" (from [Part 1](/post?slug=walkthrough-htb-info-gathering-web-pt1)).

![What a WHOIS lookup reveals and why a tester cares: registrant / admin / technical contacts feed social engineering and phishing; name servers and IPs expose network infrastructure and entry points; creation / expiration dates and historical records track how the target changed over time \u2014 all passive, very low detection.](/posts/img/whois-anatomy.svg)

> **Honest note \u2014 privacy redaction is the modern reality.** The module's clean, fully-populated example is increasingly the exception. Since GDPR (2018) and the rise of **WHOIS privacy / domain-privacy services**, most registrant/admin/technical contact fields on `.com`-style domains now come back as **REDACTED FOR PRIVACY** or point to a proxy service. So don't expect a neat list of names on a real target \u2014 the *technical* fields (name servers, dates, registrar) are still almost always there and are usually the more useful bits for infrastructure mapping anyway. WHOIS is still worth running first; just calibrate your expectations.

## Key takeaways

1. **WHOIS** = the internet's phonebook \u2014 `whois <domain>` returns registration info for domains (and IPs / ASNs).
2. A record gives you **registrar, contacts (registrant/admin/technical), creation & expiration dates, and name servers**.
3. For recon it reveals **key personnel** (social-engineering fuel), **network infrastructure** (name servers/IPs \u2192 entry points), and **historical changes** (via services like WhoisFreaks).
4. It's **passive and very low risk** \u2014 you query a registrar DB, not the target.
5. **Reality check:** GDPR/privacy redaction hides most contact fields on real domains now; the technical fields still come through.

**Next:** continuing through the passive techniques \u2014 DNS is where it gets really fun.

\u2014 Tides
