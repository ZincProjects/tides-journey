Part 4 of HTB Academy's **Using Web Proxies**. [Part 2](/post?slug=walkthrough-htb-using-web-proxies-pt2) and [Part 3](/post?slug=walkthrough-htb-using-web-proxies-pt3) edited one request or response at a time, by hand. Section 6 automates it: **Match and Replace** rules (ZAP calls it **Replacer**) that rewrite *every* matching message for you. Method and workflow only, no flags or payloads.

## 1. The idea: a rule instead of a click

Hand-editing is fine for one request. But if you want the *same* change on every request (or every response), clicking Forward and retyping it each time is painful. Match and Replace lets you set a rule once, and the proxy applies it automatically.

![A match-and-replace rule rewrites every matching message automatically: match a pattern, replace it, and the proxy applies it to each request or response without you clicking Forward.](/posts/img/match-and-replace.svg)

A rule has three parts:

- **Type** — where to look: request header, request body, response header, response body (and a few more).
- **Match** — the text (or regex) to find.
- **Replace** — what to swap it for.

## 2. Automatic request modification: changing the User-Agent

The module's clean example is replacing the **User-Agent** header on every request. Useful when a site filters or behaves differently based on which browser (or tool) it thinks you are.

### Burp — Match and Replace

**Proxy → Proxy settings → HTTP match and replace rules → Add**, with:

| Field | Value | Why |
|---|---|---|
| **Type** | `Request header` | The change is in a header, not the body |
| **Match** | `^User-Agent.*$` | Regex for the whole `User-Agent` line, whatever its current value |
| **Replace** | `User-Agent: HackTheBox Agent 1.0` | The new line |
| **Regex match** | ✓ | We don't know the exact current UA, so match by pattern |

The `^...$` anchors mean "the entire line starting with `User-Agent`", and `.*` covers whatever value is there now. Click OK and the rule is live: browse anywhere in the pre-configured browser, intercept a request, and the `User-Agent` is already rewritten — no manual editing.

### ZAP — Replacer

ZAP's version is **Replacer** (**Ctrl+R**, or the Options menu → Replacer → Add):

| Field | Value |
|---|---|
| **Description** | `HTB User-Agent` |
| **Match Type** | `Request Header (will add if not present)` |
| **Match String** | `User-Agent` |
| **Replacement String** | `HackTheBox Agent 1.0` |
| **Enable** | ✓ |

One nice difference: ZAP's **"Request Header (will add if not present)"** will *add* the header if it's missing, not just replace an existing one. ZAP also has a **"Request Header String"** type if you want to match with a regex pattern like in Burp. The **Initiators** tab controls where the rule applies; the default, **"Apply to all HTTP(S) messages"**, is usually what you want.

## 3. Automatic response modification: making an HTML edit stick

In [Part 3](/post?slug=walkthrough-htb-using-web-proxies-pt3), editing the response to unlock that "numbers only" field only lasted until the next refresh. Each reload fetched the original HTML again. A **Response body** rule fixes that: it reapplies the same HTML edit automatically on every page load.

In Burp, add another rule:

| Field | Value |
|---|---|
| **Type** | `Response body` |
| **Match** | `type="number"` |
| **Replace** | `type="text"` |
| **Regex match** | ✗ (we know the exact string, so a plain match is fine) |

Add a second rule for `maxlength="3"` → `maxlength="100"`, and now every time the page loads, the field comes through already unlocked. Burp even shows an **"Original response"** vs **"Auto-modified response"** side-by-side so you can confirm the rule did what you expected.

This is the automated version of the Part 3 trick: instead of intercepting each response by hand, the rule rewrites the HTML on the way to the browser, every time.

> **When to use regex vs plain match:** use a plain match when you know the *exact* string (`type="number"`). Use regex when the value varies and you only know the shape (the whole `User-Agent` line). Regex is more flexible but easier to get subtly wrong, so I reach for a plain match first.

> **Honest note on the exercises:** section 6 ends with two exercises. One just asks you to recreate the User-Agent rule in ZAP Replacer (the table above is exactly that). The other asks you to write a rule that **auto-injects a command into the ping request's body**, which ties back to the command-injection payload and flag from the earlier sections. As before, I'm **not** posting that payload or the flag. The transferable skill is the rule mechanics — Type, Match, Replace — not the specific injection string. If you're doing the box: it's a **Request body** rule, and you already know the payload from section 4; the module's answer tab has the rest.

## 4. Why this matters beyond the lab

Match and Replace is quietly one of the most useful proxy features for real testing:

- **Keep a header on every request** without thinking about it (a custom `User-Agent`, an auth token, a tracking header a scope requires).
- **Strip something annoying** that the app adds (a cache-buster, a CSRF field you're testing without).
- **Permanently unlock the UI** you're testing (disabled buttons, hidden fields, input limits) so you're not fighting the page on every reload.
- **Normalise responses** so a scanner or your own tooling sees a consistent page.

The through-line with the rest of the module: the proxy can rewrite anything flowing through it, and Match and Replace just makes that rewrite happen on its own, consistently, for as long as the rule is enabled.

## Key takeaways

1. **Match and Replace** (Burp) / **Replacer** (ZAP) applies an edit to **every** matching message automatically.
2. A rule is **Type + Match + Replace**; tick **Regex** when the value varies, leave it off when you know the exact string.
3. **Request-header rules** are great for swapping the `User-Agent` or keeping a header on every request. ZAP's "will add if not present" even inserts a missing header.
4. **Response-body rules** make a client-side HTML edit (like unlocking a field) **persist across refreshes**, instead of re-doing it each time.
5. It's the automated form of everything from Parts 2–3: the proxy rewrites what flows through it, now without the manual clicks.

**Next:** Repeater (replaying and tweaking one request over and over) and then the heavier automation — Intruder and ZAP's fuzzer.

— Tides
