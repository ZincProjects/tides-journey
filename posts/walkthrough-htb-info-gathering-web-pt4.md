Part 4 of HTB Academy's **Information Gathering - Web Edition**, section 4 — **DNS**. [Part 3](/post?slug=walkthrough-htb-info-gathering-web-pt3) was WHOIS (who owns a domain); this is the next passive technique and, honestly, the richest one yet — because DNS doesn't just tell you *who* owns a target, it starts to map *what the target is made of*.

## What DNS actually is

**DNS (the Domain Name System)** is the internet's GPS. Humans remember names (`www.example.com`); computers route to numbers (`192.0.2.1`). DNS is the translation layer between the two. Without it you'd have to memorise an IP address for every site you visit — navigating by raw coordinates instead of street names.

That translation is the whole job: you type a name, DNS hands your computer back the IP, and your computer connects to that IP.

## How a lookup actually resolves

The clever part is *how* that name→IP answer gets found. It's a relay down a hierarchy, and no single server knows everything — each one just knows who to ask next.

![How a DNS lookup resolves a name to an IP: your computer checks its own cache, then asks a recursive DNS resolver (your ISP, or something like 8.8.8.8); the resolver walks the hierarchy — a root name server points it to the correct TLD (.com) server, which points it to the domain's authoritative name server, which holds the real A record; the IP travels back and gets cached at every hop, so the next lookup skips the whole journey until the record's TTL expires.](/posts/img/dns-resolution.svg)

Walking the chain for `www.example.com`:

1. **Your computer asks (the DNS query).** First it checks its **own cache** — if it looked this name up recently, it already has the answer. If not, it hands the question to a **DNS resolver** (usually run by your ISP, or a public one like Google's `8.8.8.8`).
2. **The resolver checks its map (recursive lookup).** The resolver has its own cache too. On a miss, it starts the journey by asking a **root name server** — the "librarian" at the top of the tree.
3. **Root points the way.** The root server doesn't know `example.com`'s IP, but it knows who runs the **`.com` TLD** (top-level domain) and points the resolver there.
4. **The TLD server narrows it down.** The `.com` name server doesn't hold the IP either, but it knows the **authoritative name server** responsible for `example.com` and sends the resolver on.
5. **The authoritative server delivers.** This is the final stop — it actually holds `example.com`'s records and returns the real IP.
6. **The resolver returns the answer** to your computer — and **caches** it along the way, so the next lookup is instant.
7. **Your computer connects** straight to the IP and loads the site.

The thing worth internalising: **caching is the shortcut.** Every hop stores the answer for a while (governed by the record's **TTL**, time-to-live), so the full root → TLD → authoritative walk only happens on a cold miss. It's why the web feels instant even though there's a multi-server scavenger hunt behind every name.

## The hosts file — DNS's manual override

Before DNS does anything, your OS checks one local file: the **hosts file**. It's a plain text file that maps hostnames to IPs by hand, **bypassing DNS entirely** for anything listed in it.

- **Windows:** `C:\Windows\System32\drivers\etc\hosts`
- **Linux / macOS:** `/etc/hosts`

Each line is just:

```
<IP address>    <hostname>    [alias...]
```

For example:

```
127.0.0.1       localhost
192.168.1.10    devserver.local
```

You edit it with admin/root privileges, and changes take effect immediately — no restart. Common uses: pointing a domain at a **local dev server**, **troubleshooting** (test a server before DNS is updated), or **blocking** a site by sending it to `127.0.0.1`.

> **Honest note — the hosts file cuts both ways.** The same "manual override that beats DNS" is a classic malware trick: redirect `yourbank.com` to an attacker's IP by writing one line into the victim's hosts file, and no amount of correct DNS saves them. From a recon/defence angle, the hosts file is one of the first places to check on a suspicious machine.

## Zones, and the zone file

A **DNS zone** is a distinct slice of the domain namespace that one entity administers — a container for a set of names. `example.com` and its subdomains (`mail.example.com`, `blog.example.com`) typically live in one zone.

That zone is defined by a **zone file** on the DNS server — a text file listing the zone's **resource records**. A simplified `example.com` zone file looks like:

```
$TTL 3600          ; default time-to-live (1 hour)
@   IN SOA ns1.example.com. admin.example.com. (
            2024060401 ; serial (YYYYMMDDNN)
            3600       ; refresh
            900        ; retry
            604800     ; expire
            86400 )    ; minimum TTL
@       IN NS    ns1.example.com.
@       IN NS    ns2.example.com.
@       IN MX 10 mail.example.com.
www     IN A     192.0.2.1
mail    IN A     198.51.100.1
ftp     IN CNAME www.example.com.
```

That one file declares the authoritative name servers (`NS`), the mail server (`MX`), and the IPs for individual hosts (`A`). Read it and you've basically got a blueprint of the domain's public infrastructure.

## The record types worth knowing

A zone is made of **resource records**, each a different kind of fact about the domain. The ones that come up constantly:

| Record | Name | What it does | Example |
|---|---|---|---|
| **A** | Address | Maps a hostname → IPv4 | `www.example.com → 192.0.2.1` |
| **AAAA** | IPv6 Address | Maps a hostname → IPv6 | `www.example.com → 2001:db8::1` |
| **CNAME** | Canonical Name | Alias one name to another | `blog.example.com → webserver.example.net` |
| **MX** | Mail Exchange | The domain's mail server(s) | `example.com → mail.example.com` |
| **NS** | Name Server | Delegates the zone to its authoritative servers | `example.com → ns1.example.com` |
| **TXT** | Text | Arbitrary text — SPF, domain verification, etc. | `"v=spf1 mx -all"` |
| **SOA** | Start of Authority | Admin info for the zone (primary NS, contact, timers) | one per zone |
| **SRV** | Service | Host + port for a specific service | `_sip._udp.example.com → sipserver:5060` |
| **PTR** | Pointer | Reverse lookup: IP → hostname | `1.2.0.192.in-addr.arpa → www.example.com` |

One extra detail that confuses people: the **`IN`** you see on every line stands for **"Internet"** — it's the record's *class*, denoting the standard internet protocol family. You'll basically always see `IN`. Other classes exist (`CH` Chaosnet, `HS` Hesiod) but they're historical curiosities you'll almost never meet.

## Why DNS matters for web recon

This is where it stops being networking trivia and becomes an attacker's (or defender's) map. DNS is **public by design** and querying it is **passive** — you're asking the DNS system, not poking the target — so it's low-risk intel with high payoff. Three angles the module highlights:

- **Uncovering assets.** DNS records expose subdomains, mail servers and name servers. A `CNAME` pointing at an **outdated or forgotten server** (`dev.example.com → oldserver.example.net`) is a classic lead to a soft target.
- **Mapping network infrastructure.** `NS` records reveal the **hosting provider**; an `A` record for `loadbalancer.example.com` or `vpn.example.com` pinpoints specific infrastructure. Piece the records together and you've got a diagram of how the target is wired — and where the choke points are.
- **Monitoring for changes.** Records change over time. A **new subdomain** suddenly appearing (`vpn.example.com`) can signal a new entry point; and a **`TXT` record** can be a dead giveaway of the tooling a company uses — e.g. a value like `_1password=...` strongly implies they run 1Password, which is gold for a targeted phishing or social-engineering pretext.

> **Honest note — this section is the map, not the territory (yet).** Section 4 is all concepts: what DNS is and what its records mean. There's **no flag here** and nothing to exploit — it's the vocabulary you need before the *interesting* part, which is the next sections: actually **enumerating** a target's DNS with tools (`dig`, `nslookup`, `dnsenum`) and hunting **subdomains**. So treat this as loading the mental model: once you can read an `A`/`CNAME`/`TXT` record fluently, subdomain enumeration stops being noise and starts being a floor plan. (And as always with recon: DNS is public, but only enumerate domains you're **authorised** to assess.)

## Key takeaways

1. **DNS = the internet's GPS** — it translates names (`www.example.com`) into IPs (`192.0.2.1`) so you don't have to memorise numbers.
2. A lookup is a **hierarchical relay**: your cache → resolver → root → TLD → authoritative, and the answer is **cached at every hop** (governed by TTL).
3. The **hosts file** (`/etc/hosts`, or `...\drivers\etc\hosts`) is a manual override that beats DNS — handy for dev, and a known malware redirect trick.
4. A **zone** is an administered slice of the namespace; its **zone file** lists resource records — effectively a blueprint of the domain's public infrastructure.
5. Learn the records: **A/AAAA** (IPs), **CNAME** (alias), **MX** (mail), **NS** (name servers), **TXT** (SPF/verification/tooling tells), **SOA**, **SRV**, **PTR** (reverse). `IN` just means "Internet".
6. For recon, DNS is **passive, public, high-value**: it uncovers assets, maps infrastructure, and leaks change + tooling signals (the `_1password` TXT tell).

**Next:** putting it to work — querying DNS and enumerating subdomains.

— Tides
