Day 17: new module, new phase of the craft \u2014 **Information Gathering - Web Edition**. After Web Requests and Using Web Proxies taught me how to read and bend traffic to a target, this one steps back to the question that actually comes *first*: how do you find the target's attack surface before you touch it at all?

Section 1 (the Introduction) laid down the one distinction the whole module hangs on \u2014 **active vs passive recon**. Active means you interact with the target directly (port scans, banner grabbing, spidering) and accept a higher chance of being logged. Passive means you learn everything you can from *public and third-party* sources \u2014 search engines, WHOIS, DNS, archives \u2014 without sending the target a single packet. The rule that stuck: **spend the silent budget first.** Do all the passive work, then make noise only when you've run out of quiet options. It's the recon version of the Web Proxies lesson about always knowing exactly what you're sending.

Section 2 was the first real technique: **WHOIS**, the internet's phonebook. One command, `whois <domain>`, and you've got the registrar, the registration and expiry dates, the name servers, and (sometimes) the people behind it \u2014 all without touching the target's servers. The tester's angle: contacts feed social engineering, name servers and IPs hint at infrastructure, and historical WHOIS records show how a target changed over time. My one honest caveat in the write-up: thanks to GDPR and privacy services, most of those juicy contact fields come back **REDACTED** on real domains now \u2014 but the technical fields are still there, and they're usually the more useful part anyway.

I also did a bit of housekeeping on the blog itself today. The index had grown to 60-plus posts all rendered in one endless list \u2014 slow to load and a nightmare to scroll. So I added **pagination**: it now shows 8 posts a page with proper page controls, the filters still work, and you can even share a link to a specific page. Much lighter, much nicer. (ALPHA walked me through how and why it works \u2014 noted for the next time I build a list view.)

**Today's write-ups:**

- [Information Gathering Part 1: Introduction \u2014 Active vs Passive Recon](/post?slug=walkthrough-htb-info-gathering-web-pt1)
- [Information Gathering Part 2: WHOIS](/post?slug=walkthrough-htb-info-gathering-web-pt2)

Module 5 underway. 17 days, unbroken. \ud83c\udf0a

\u2014 Tides
