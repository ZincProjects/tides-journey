Part 10 of HTB Academy's **Using Web Proxies**, section 12 — **Burp Scanner**. After a whole module of manual tools (Repeater, Intruder, Match & Replace), this is the one that automates the *whole* assessment: crawl the site, find vulnerabilities, and spit out a report. It's powerful — and it's the one big catch of the module.

> **Honest note up front — this is Pro-only.** Burp Scanner is **not in the free Community edition**. Everything below needs Burp Suite Professional. The module is upfront about this ("given the wide scope… it is expected to be a paid feature"), but after nine sections of free tooling it's worth flagging: if you're on Community, this section is read-only knowledge, and the free alternative is to chain the manual tools yourself (crawl by browsing + spider mentally, then Repeater/Intruder) or reach for OWASP ZAP, whose active scanner *is* free.

Scanner has two halves: a **Crawler** that walks the site to build its structure, and a **Scanner** that does **passive** and **active** vulnerability checks on what the crawler found.

![Burp Scanner pipeline: set scope first (the guardrail), then crawl to build the site map, then a safe read-only passive scan, then the intrusive active scan that fires real XSS/SQLi/command-injection payloads, then a report — which is raw material for your own write-up, never the deliverable itself.](/posts/img/burp-scanner-pipeline.svg)

## 1. Target Scope — do this first

Before scanning anything, you define **scope** — the set of hosts/paths Burp is allowed to touch. This isn't bureaucracy; it's the single most important safety step in the whole tool.

- **Target → Site map** lists every directory and file Burp has seen pass through the proxy.
- Right-click a host → **Add to scope**. The first time you do this, Burp offers to **restrict its features to in-scope items only** — say yes, so out-of-scope traffic stops cluttering everything.
- Right-click → **Remove from scope** to exclude things. **Exclude anything dangerous** — a logout function especially, or the scanner will cheerfully log itself out mid-scan. **Target → Scope** shows the full include/exclude rules.

The reason scope matters so much: an active scan *sends attack payloads*. Pointing it at something you're not authorised to test, or at a destructive endpoint, is how you break a client's site (or the law). Scope is the guardrail.

## 2. Crawler — building the map

With scope set, go to **Dashboard → New Scan**. The URLs auto-populate from your in-scope items. Two scan types:

- **Crawl** — just map the site (navigate links, submit forms, record requests) to build a complete picture of everything reachable.
- **Crawl and Audit** — crawl *and* run the vulnerability scans. (More on that below.)

Under **Scan configuration → Select from library** there are handy built-in presets instead of hand-tuning:

- **Crawl limit — 10 / 30 / 60 minutes** (cap the time)
- **Crawl strategy — faster / fastest / more complete / most complete** (speed vs thoroughness trade-off)
- **Never stop crawl due to application errors**

The **Application login** tab is the quietly powerful one: give Burp a set of credentials, or *record* a manual login in its pre-configured browser, and it can crawl as an **authenticated user** — reaching all the pages an anonymous crawler never sees. For a real test that's often where the interesting bugs live.

## 3. Passive Scanner — read-only analysis

A **Passive Scan** sends **no new requests**. It only analyses the source of pages already visited, looking for tells: missing security headers, cookies without flags, potential DOM-based XSS, clickjacking-friendly responses. Because it never tests anything, it can only report *potential* issues — so each finding comes with a **Confidence** level (Certain / Firm / Tentative) alongside **Severity** (High / Medium / Low / Information).

Right-click a target → **Do passive scan** (or *Passively scan this target*). Results show in **Dashboard → Issue activity**, or via **View Details** on the task. The instinct is to jump on **High severity + Certain confidence** first — but low-confidence findings are still leads worth a manual look.

Passive scanning is genuinely safe and non-intrusive, which makes it the right first pass on anything.

## 4. Active Scanner — the heavy artillery

This is the most powerful (and most intrusive) part. An **Active Scan** actually *attacks* the target. The pipeline:

1. **Crawl + web-fuzz** (dirbuster/ffuf-style) to find every possible page.
2. **Passive scan** on everything found.
3. **Verify** each potential issue from the passive pass by *sending requests*.
4. **JavaScript analysis** for further potential issues.
5. **Fuzz** every insertion point and parameter for the classics — **XSS, Command Injection, SQL Injection**, and more.

Start it the same way: right-click → **Do active scan**, or **New Scan → Crawl and Audit**. The **Audit configuration** lets you choose *which* vulnerability classes to test and where payloads go. Burp's active scanner is one of the best in the field and is kept current by the Burp research team — but remember point 5: it's firing live payloads at the app. **Only ever run it in scope, with authorisation.**

## 5. Reporting

Once scans finish: **Target → Site map**, right-click the target → **Issue → Report issues for this host**. You pick the export format and what to include, and get an HTML report you can open in any browser. The summary is a clean **Severity × Confidence matrix**, and each issue carries a proof-of-concept and remediation advice.

> **Honest note on reporting:** the report is *excellent raw material* — but the module makes a point I agree with hard: **never just hand a client the raw Burp export as your deliverable.** A real pentest report is written by you — verifying each finding (automated scanners produce false positives), cutting the noise, and explaining business impact. The Burp report is a supplement and a reference, not the final product. Treat it as the scanner's notes, not your conclusions.

## Key takeaways

1. **Scope first, always.** Add to scope, exclude dangerous endpoints (logout!). An active scan sends real payloads — scope is the guardrail.
2. **Crawl** builds the site map; **Crawl and Audit** also scans. Use **Application login** to crawl authenticated areas.
3. **Passive scan** = read-only, no new requests, *potential* issues with a **Confidence** rating. Safe first pass.
4. **Active scan** = the full pipeline (crawl → passive → verify → JS analysis → fuzz for XSS/SQLi/cmd-injection). Powerful, intrusive, **authorisation only**.
5. **Reporting** gives a severity/confidence matrix with PoC + remediation — but it's raw material for *your* report, never a replacement for it.
6. The whole section is **Pro-only** — on Community, this is knowledge for later, and ZAP's active scanner is the free stand-in.

**Next:** the final section and the module wrap-up.

— Tides
