Part 11 of HTB Academy's **Using Web Proxies**, section 13 — **ZAP Scanner**. [Part 10](/post?slug=walkthrough-htb-using-web-proxies-pt10) covered Burp Scanner and ended on its big catch: it's **Pro-only**. This section is the happy answer to that — ZAP bundles a web scanner that does the *same job for free*. Same pipeline, same three stages (crawl → passive → active → report), zero licence. Method and workflow only — there's a flag in this one and I'm not posting it.

> **The throughline:** everything Burp Scanner does behind the Pro paywall, ZAP Scanner does in the free Community tool. If you're learning on a budget, ZAP is where you actually *run* this stuff.

![Burp Scanner and ZAP Scanner run the identical pipeline — Crawler/Spider, passive scan, active scan, report — but Burp Scanner is Pro-only while ZAP Scanner is free; and either way the scan only finds the vulnerability, exploiting it is still on you.](/posts/img/burp-vs-zap-scanner.svg)

## 1. Spider — ZAP's crawler

**ZAP Spider** is the equivalent of Burp's Crawler: it maps the site before anything gets scanned. Two ways to launch:

- Find a request in the **History** tab → right-click → **Attack → Spider**.
- Or use the **HUD** (Heads-Up Display) in ZAP's pre-configured browser: visit the page, then click the **Spider Start** button on the right pane.

The HUD is the thing that makes ZAP feel different — it overlays the controls *onto the page itself*, so you drive scans from the browser instead of the main UI. The spider walks links and forms and builds the **Sites tree**.

## 2. Passive Scanner — automatic, as it crawls

This is the nice part: the **Passive Scanner runs automatically** while the Spider is making requests. Every response gets analysed for potential issues (missing security headers, DOM-based XSS, cookie flags) with no extra step. So even *before* you run an active scan, the alert counters start filling up.

The HUD shows two sets of flag counters:

- **Left pane** — alerts for the **current page** you're on.
- **Right pane** — the **overall** alerts across the whole web application (including pages found elsewhere).

The flags are colour-coded by risk — red / orange / yellow / blue for **High / Medium / Low / Informational** — so you can eyeball severity at a glance. The main ZAP UI's **Alerts** tab lists everything; click an alert to see its detail and which pages it was found on. As with Burp, passive scanning is safe — it only reads responses it already has.

## 3. Active Scanner — the attacks

Click **Active Scan** on the HUD's right pane to attack all identified pages. If you haven't spidered yet, ZAP runs the spider first to build a target tree. The active scanner throws **various attack types at every page and HTTP parameter** — so it takes a while, and the alert counters climb as it uncovers real, verified issues. You can watch the requests it's firing in the main UI. Same rule as always: **active scanning is intrusive — only in scope, only with authorisation.**

## 4. Reporting

**Report → Generate HTML Report** from the top bar prompts for a save location; you can also export **XML** or **Markdown**. The report opens in any browser. It leads with a **Summary of Alerts by Risk Level** (High / Medium / Low / Informational / False Positives) and then an **Alerts** table — each finding with its name, risk level, and number of instances. A typical run against a vulnerable WordPress target surfaces the heavy hitters right at the top: Remote OS Command Injection and SQL Injection as **High**, then a stack of Mediums (CSP missing, directory browsing, anti-clickjacking) and Lows (cookie flags, server version leakage).

> **Honest note on the exercise:** section 13's question is *"run ZAP Scanner, find the high-level vulnerability, and use it to read the flag at `/flag.txt`."* So this isn't just "run a scan and read a number off the report" — the scan is step one, and you have to **exploit** the High finding to actually read a file off disk. I'm **not posting the flag**, just the shape of it:
> 1. **Spider** the target so ZAP builds the site tree.
> 2. Run the **Active Scan** and let it finish — watch for the **High-risk** alert at the top of the report (the report screenshot makes the category obvious: it's the injection-class finding).
> 3. Open that alert → it tells you the **vulnerable page and parameter**.
> 4. The vuln lets you run commands / read files on the server — so you point it at **`/flag.txt`** (e.g. a `cat`-style payload through the injectable parameter) and read what comes back.
>
> The lesson is the handoff: *a scanner finds the door; you still have to walk through it.* ZAP points at the high-risk injection; turning that into file read is the manual exploitation step, and that's the actual skill the question is testing.

## Key takeaways

1. **ZAP Scanner = the free Burp Scanner.** Same crawl → passive → active → report pipeline, no Pro licence.
2. **Spider** builds the Sites tree (Attack → Spider, or the **HUD**'s Spider Start button).
3. **Passive scanner runs automatically** as the spider crawls — alerts fill in before you actively scan. HUD flags: left = current page, right = whole app; colours = risk level.
4. **Active Scan** attacks every page and parameter — intrusive, authorisation only.
5. **Reporting** → HTML / XML / Markdown, with a risk-level summary and per-alert instance counts.
6. The exercise is a two-parter: **scan to find** the High injection vuln, then **exploit it** to read `/flag.txt`. Finding ≠ exploiting.

**Next:** the final section — the module wrap-up.

— Tides
