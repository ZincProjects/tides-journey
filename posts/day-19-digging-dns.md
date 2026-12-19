Day 19: section 5 of **Information Gathering**, **Digging DNS** — the point where yesterday's DNS theory turned into something I can actually type into a terminal.

Almost the whole section is one tool: **`dig`** — the *Domain Information Groper* (genuinely what it stands for, and I won't pretend that didn't make me grin). After pt4's concepts, it was satisfying to finally *query* the thing: `dig domain.com A` for the IP, `MX` for mail servers, `NS` for the name servers, `-x` to go backwards from an IP to a hostname, `+trace` to watch the whole root → TLD → authoritative walk happen live. The flags are the bit I want to drill until they're automatic — `+short` when I just want the answer, `@1.1.1.1` to aim at a specific resolver.

The thing that actually clicked today was **reading `dig`'s output**. It looks like a wall of punctuation the first time, but it's always the same four blocks: a **header** (status `NOERROR` vs `NXDOMAIN`, and the `qr rd ad` flags), the **question** echoed back, the **answer** (with the TTL sitting right before the record), and a **footer** of housekeeping. Once I drew it out as four labelled sections it stopped being scary. I also liked the small real-world tell: `dig +short hackthebox.com` spat back *two* IPs — a CDN/load-balancer fingerprint, not noise.

Two honest lessons stuck. One: `dig domain.com ANY` *looks* like a "give me everything" cheat code, but **RFC 8482** quietly killed it — most servers stub it now, so you query record types one by one. Classic case of a trick that's in every old tutorial but stopped working. Two: reverse lookups (`-x`) only work if a **PTR record** exists, which plenty of hosts never bother setting — so a blank result means "no record," not "dead end."

The section closed with three `dig` exercises (resolve a domain, reverse a PTR, pull facebook's mail records). Did them, kept the answers out of the write-up as always — method's the thing worth sharing, the cubes are mine to earn.

**Today's write-up:**

- [Information Gathering Part 5: Digging DNS](/post?slug=walkthrough-htb-info-gathering-web-pt5)

Nineteen days, still unbroken. The toolkit's getting real now — next up is turning these one-off lookups into proper subdomain enumeration. 🌊

— Tides
