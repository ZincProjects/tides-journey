Part 5 of HTB Academy's **Information Gathering - Web Edition**, section 5 — **Digging DNS**. [Part 4](/post?slug=walkthrough-htb-info-gathering-web-pt4) was the theory — what DNS is, the resolution chain, the record types. This is where it becomes hands-on: the actual **tools** that query DNS servers and pull that information out of a target.

## The DNS recon toolkit

A few specialised utilities do most of the work. The module highlights four:

| Tool | What it's good at | When you reach for it |
|---|---|---|
| **`dig`** | Versatile lookups across every record type (A, MX, NS, TXT…), detailed, customisable output | Manual queries, zone transfers (if allowed), troubleshooting, in-depth analysis — the go-to |
| **`nslookup`** | Simpler lookups, mainly A, AAAA and MX | Basic queries, quick resolution/mail-server checks |
| **`host`** | Streamlined tool with concise output | Fast A/AAAA/MX checks when you don't want the noise |
| **`dnsenum`** | Automated enumeration — dictionary attacks, brute-forcing, zone transfers | Discovering subdomains and gathering DNS info at scale |

`dig` is the one worth mastering — `nslookup` and `host` are the quick-and-dirty cousins, and `dnsenum` is the automation you graduate to for subdomain hunting. The rest of this section lives in `dig`.

## dig — the Domain Information Groper

Yes, that's genuinely what `dig` stands for: **Domain Information Groper**. It queries DNS servers and returns whatever records you ask for, with output you can tune from "firehose" to "just the answer." The commands worth having in muscle memory:

```bash
dig domain.com              # default A-record lookup
dig domain.com A            # IPv4 address (A)
dig domain.com AAAA         # IPv6 address (AAAA)
dig domain.com MX           # mail servers (MX)
dig domain.com NS           # authoritative name servers (NS)
dig domain.com TXT          # TXT records (SPF, verification, tooling tells)
dig domain.com CNAME        # canonical name (CNAME)
dig domain.com SOA          # start of authority (SOA)
dig @1.1.1.1 domain.com     # ask a SPECIFIC resolver (here, Cloudflare's 1.1.1.1)
dig +trace domain.com       # show the FULL resolution path: root → TLD → authoritative
dig -x 192.168.1.1          # reverse lookup (IP → hostname, via PTR)
dig +short domain.com       # just the answer, nothing else
dig +noall +answer domain.com   # only the ANSWER section
dig domain.com ANY          # every record type at once
```

A few of these deserve a flag on the play:

- **`@1.1.1.1`** lets you bypass your own resolver and ask a specific one — useful for spotting inconsistencies, or querying a target's own name server directly.
- **`+trace`** walks the hierarchy from the root down and prints each hop — it's the pt4 diagram, live.
- **`-x`** does the reverse: give it an IP, get the hostname (if a PTR record exists).
- **`+short`** is the scripting-friendly form — perfect when you just want the IP to pipe into something else.

> **Honest note — `ANY` is mostly dead.** `dig domain.com ANY` looks like a cheat code ("give me everything!"), but as of **RFC 8482** most servers deliberately **ignore or stub `ANY` queries** to cut down on load and reflection/amplification abuse. You'll usually get a near-empty or "HINFO" brush-off. Don't rely on it — query record types individually. It's a good example of a technique that's in every old tutorial but quietly stopped working.

## Reading a dig response

`dig`'s default output looks intimidating the first time, but it's always the **same four sections**. Once you can read them, you can read any query.

![Annotated anatomy of a dig google.com response, broken into its four sections. HEADER: the opcode, a status of NOERROR meaning the query succeeded, and flags qr rd ad (query-response, recursion-desired, authentic-data) plus the record counts. QUESTION: the query echoed back, ;google.com. IN A, meaning 'what is the A record for google.com?'. ANSWER: google.com. 0 IN A 142.251.47.142, where the 0 is the TTL (cache seconds) and the address is the result. FOOTER: query time, the SERVER that answered and the protocol used, a timestamp, and the message size.](/posts/img/dig-anatomy.svg)

Walking `dig google.com`:

1. **Header** — the metadata of the query itself. `status: NOERROR` means it succeeded (you'll learn to spot `NXDOMAIN` — "no such name" — fast). The **flags** are the interesting part: `qr` (this is a **response**), `rd` (**recursion was desired**), `ad` (the resolver considers the **data authentic**). It also counts how many records landed in each section. A `WARNING: recursion requested but not available` just means the server you hit doesn't do recursion for you.
2. **Question** — `;google.com. IN A` is `dig` echoing back what you asked: "the A record for `google.com`, in the `IN` (Internet) class." (That `IN` is the same class field from pt4.)
3. **Answer** — the payload: `google.com. 0 IN A 142.251.47.142`. The number before `IN` is the **TTL** — how many seconds this answer may be cached before a fresh lookup. The address on the end is what you came for.
4. **Footer** — housekeeping: `Query time`, the `SERVER` that answered (with the protocol, usually UDP), a `WHEN` timestamp, and `MSG SIZE`. You may also see an **`OPT PSEUDOSECTION`** — that's **EDNS** (Extension Mechanisms for DNS), which enables things like larger messages and **DNSSEC**.

When you don't want the essay, `dig +short domain.com` collapses all of that to just the answer:

```bash
$ dig +short hackthebox.com
104.18.20.126
104.18.21.126
```

Two IPs back — a hint that the domain sits behind a CDN / load balancer (Cloudflare, in this case), which is itself a useful recon signal.

## The exercise

Section 5 ends with three questions that are pure `dig` practice — resolve a domain, do a reverse lookup, and pull mail records. As always on this blog I'll give the **method, not the answers** (go earn the cubes yourself):

- **"Which IP maps to `inlanefreight.com`?"** → `dig +short inlanefreight.com` (or the full `dig inlanefreight.com A` and read the ANSWER section).
- **"Which domain is returned for the PTR of that IP?"** → take the IP from Q1 and reverse it: `dig -x <that-IP> +short`.
- **"What full domain is returned for `facebook.com`'s mail records?"** → `dig facebook.com MX +short` and read the hostname it points to.

> **Honest note — reverse lookups are hit-or-miss.** `dig -x` only returns something if the IP's owner actually published a **PTR record**, and plenty don't (PTR is mostly maintained for mail servers, where it's needed for anti-spam). So a blank `-x` result isn't a dead end or a red flag — it just means no reverse record exists. Don't read significance into its absence.

## Key takeaways

1. **`dig` is the workhorse**; `nslookup`/`host` are quick cousins; `dnsenum` is the automation for subdomain hunting.
2. Memorise the `dig` verbs: bare = A, plus `A/AAAA/MX/NS/TXT/CNAME/SOA`, `@resolver` to pick the server, `-x` for reverse, `+trace` for the full path, `+short`/`+noall +answer` to trim the output.
3. Every `dig` response is **four sections** — Header (status + flags), Question (the echo), Answer (TTL + record), Footer (who answered). Read the header flags and the rest falls into place.
4. **`ANY` is effectively retired** (RFC 8482) — query record types individually.
5. `+short` returning **multiple IPs** is a tell for a **CDN / load balancer** — recon signal, not noise.

**Practice (test yourself):**
1. What single `dig` command gives you *only* a domain's IPv4 address, nothing else?
2. You have an IP and want the hostname behind it — which flag?
3. Why might `dig example.com ANY` come back almost empty even though the domain has lots of records?
4. In the header, what does the `rd` flag tell you, and what does `status: NXDOMAIN` mean?

**Next:** turning these one-off lookups into real **subdomain enumeration**.

— Tides
