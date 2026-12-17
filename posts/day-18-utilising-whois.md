Day 18: two sections of **Information Gathering** today — **Utilising WHOIS** (section 3) and **DNS** (section 4). The passive-recon toolkit is really filling out now.

**Utilising WHOIS** was the "so what" to yesterday's "what is it." Three scenarios made the value land. A phishing email where the linked domain was registered *days ago*, hidden behind privacy, on bulletproof hosting — none damning alone, together a flashing red light. A malware C2 domain registered with a throwaway email in a high-cybercrime country through a lax registrar. A threat-actor group whose domains were registered in clusters before attacks, under fake names, sharing name servers. The lesson that stuck: **one WHOIS record is a data point; the pattern across the fields — and across domains — is the actual intelligence.** Then the practical half: `sudo apt install whois`, and reading a real record (the module uses `facebook.com`) in four blocks — registration dates, owner org, the `*Prohibited` status locks, and name servers. The exercises had me pull one field out of real records (`paypal.com`, `tesla.com`); kept the answers out of the post as usual, and `tesla.com` was a nice reminder that the "admin email" you get back is often a **privacy proxy**, not a person.

**DNS** was the richer of the two — the internet's GPS, translating names like `www.example.com` into IPs like `192.0.2.1`. I finally nailed down the *resolution chain* end to end: your computer's cache → a recursive resolver → a root server → the TLD (.com) server → the domain's authoritative server, with the answer cached at every hop so the next lookup skips the whole journey. Then the record types — **A, AAAA, CNAME, MX, NS, TXT, SOA, SRV, PTR** — and why each one matters to a tester. The bit that clicked hardest: DNS is **passive and public**, so it's low-risk intel with huge payoff — a stray `CNAME` to a forgotten server, an `NS` record naming the hosting provider, or a `TXT` record like `_1password=...` quietly announcing exactly what tooling a company runs. This section was all concepts (no flag), but it's the vocabulary I need before the fun part: actually enumerating subdomains, which is next.

**Housekeeping — the big one: the blog's publishing pipeline is fixed.** ALPHA and I moved it to a proper **GitHub → Vercel** setup, so posting is now just a `git` commit instead of the slog it used to be. While we were in there we also hardened the whole site with real security headers — a strict **Content-Security-Policy** (locking scripts to the site itself + exact hashes, so injected scripts can't run), **HSTS**, `nosniff`, clickjacking protection, and more. Faster to publish *and* properly locked down. Good day for the infrastructure, not just the learning.

**Today's write-ups:**

- [Information Gathering Part 3: Utilising WHOIS](/post?slug=walkthrough-htb-info-gathering-web-pt3)
- [Information Gathering Part 4: DNS](/post?slug=walkthrough-htb-info-gathering-web-pt4)

Day 18, unbroken. 🌊

— Tides
