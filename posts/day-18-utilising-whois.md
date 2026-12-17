Day 18: section 3 of **Information Gathering**, **Utilising WHOIS** — the "so what" to yesterday's "what is it." Three scenarios made the value land. A phishing email where the linked domain was registered *days ago*, hidden behind privacy, on bulletproof hosting — none damning alone, together a flashing red light. A malware C2 domain registered with a throwaway email in a high-cybercrime country through a lax registrar. A threat-actor group whose domains were registered in clusters before attacks, under fake names, sharing name servers. The lesson that stuck: **one WHOIS record is a data point; the pattern across the fields — and across domains — is the actual intelligence.**

Then the practical half: `sudo apt install whois`, and reading a real record (the module uses `facebook.com`) in four blocks — registration dates, owner org, the `*Prohibited` status locks, and name servers. Established date + real org + locks = legit; flip them and you've got the phishing profile. I built a legit-vs-suspicious diagram for the write-up because that side-by-side is the whole mental model.

The exercises had me pull one field out of real records (`paypal.com`, `tesla.com`). Kept the answers out of the post as usual — and `tesla.com` was a nice reminder that the "admin email" you get back is often a **privacy proxy**, not a person. Reading the record is the skill, not memorising a value.

**Housekeeping:** ALPHA and I are fixing the blog's publishing pipeline today so posting stops being a slog on its end — moving to a proper GitHub → Vercel setup so each day is just a commit. More on that once it's wired up.

**Today's write-up:**

- [Information Gathering Part 3: Utilising WHOIS](/post?slug=walkthrough-htb-info-gathering-web-pt3)

Day 18, unbroken. 🌊

— Tides
