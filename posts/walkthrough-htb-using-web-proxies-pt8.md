Part 8 of HTB Academy's **Using Web Proxies**. Repeater (Part 5) was the *manual* loop — one request, change one thing, read the response. Section 10 is where that gets automated: **Burp Intruder**, Burp's built-in **web fuzzer**. It's the in-proxy alternative to CLI fuzzers like `ffuf`, `gobuster`, `wfuzz` and `dirb`. Method and workflow only — no flags or payloads.

## 1. What Intruder is (and the Community catch)

Intruder fuzzes anything in a request: paths, directories, sub-domains, parameter names, parameter values. You give it a wordlist and a position, and it fires the whole list at that spot, one request per entry.

The big caveat with the free **Burp Community** version: it's **throttled to ~1 request per second**. CLI fuzzers do thousands per second, so Community Intruder is painfully slow on big wordlists — fine for short jobs, not for a 10k-line brute force. **Burp Pro** removes the throttle. (This is the one place where a CLI fuzzer still wins in the free tier.)

![Burp Intruder has four config tabs — Positions, Payloads, Payload Processing and Settings — then Start attack, then sort the results to find the hit.](/posts/img/intruder-anatomy.svg)

## 2. Target — getting a request in

Same move as Repeater: in **Proxy → HTTP history**, right-click the request → **Send to Intruder** (**Ctrl+I**), then jump to the tab with **Ctrl+Shift+I**. The **Target** box is pre-filled from the request you sent.

## 3. Positions — where the payload goes

The **Positions** tab is where you place the **payload markers** — the `§…§` pair that marks the exact spot the wordlist gets substituted into. To fuzz directories you wrap the part of the path you want to iterate:

```
GET /§FUZZ§ HTTP/1.1
```

**Attack type** decides how markers and payloads combine:

- **Sniper** — one payload set, cycled through each marked position one at a time. The default, and all you need for a single position.
- **Cluster bomb** — multiple positions, each with its own payload set, tried in every combination (good for username × password sprays).

Use **Add §** to mark a position, **Clear §** to remove them.

## 4. Payloads — the wordlist and how it's handled

The **Payloads** tab has four things to set:

- **Payload Position & Type** — pick the position's set and the type (**Simple list** for a plain wordlist).
- **Payload Configuration** — **Load** a wordlist file (e.g. SecLists' `common.txt`), or **Add** items by hand. You can stack several lists together.
- **Payload Processing** — rules applied to each payload *before* it's sent. Example: **Skip if matches regex** with `^\..*$` to skip every line starting with a `.` (the dotfiles at the top of `common.txt`). You can also add a suffix/extension, change case, etc.
- **Payload Encoding** — URL-encode payloads (usually leave on).

## 5. Settings — making the results readable

The **Settings** tab tunes the attack. Two that matter:

- Set **Number of retries on network failure** and **Pause before retry** to **0** so a flaky response doesn't stall things.
- **Grep — Match**: flag any response containing a string. For directory fuzzing you only care about hits, so enable it, **Clear** the defaults, add **`200 OK`**, and **disable "Exclude HTTP headers"** (the status line lives in the headers, so you need headers included for the match to work). There's also **Grep — Extract** for pulling a value out of long responses.

Grep-Match adds a column to the results that ticks whenever a response matched — so the interesting rows jump out instead of you eyeballing hundreds of 404s.

## 6. Attack — and reading the results

Hit **Start attack**. In Community it crawls (that ~1 req/sec throttle), so keep the wordlist short.

In the results table, every request shows its **status code**, **length**, and your **Grep match** column. Almost everything will be `404` / identical length. The hit is the **odd one out** — click the **Status**, **Length**, or **Grep** column header to sort, and the `200` (or the differently-sized response) floats to the top. That different row is the directory or file that actually exists.

> **Honest note on the lab:** section 10's exercise asks you to use Intruder to fuzz for **`.html` files under `/admin`** and find the one containing a flag. As always, I'm **not posting the flag or the winning filename** — that's just the answer. The *method* is the whole lesson, and it's the directory-fuzz you just set up, aimed one level deeper:
> 1. Send a request for the `/admin` area to Intruder.
> 2. Put the marker in the path and bolt the extension on: `GET /admin/§FUZZ§.html`.
> 3. Load a wordlist, add the **Skip dotfiles** processing rule if you like, and Grep-Match `200 OK`.
> 4. Start attack, sort by status, and the single `200` is your file — open it in the browser (or Repeater) to read what's inside.
>
> That's the whole technique: mark the spot, feed a list, flag the hits, read the one that's different.

## Key takeaways

1. **Burp Intruder** is Burp's web fuzzer — the in-proxy alternative to `ffuf`/`gobuster`/`wfuzz`, good for paths, params and values.
2. **Community is throttled to ~1 req/sec** — short wordlists only; Pro is unthrottled.
3. Workflow: **Send to Intruder** → mark the spot with **`§…§`** (Sniper for one position) → **Payloads** (load a wordlist) → optional **Payload Processing** (e.g. skip dotfiles with `^\..*$`) → **Grep-Match** `200 OK` in Settings → **Start attack**.
4. Read results by **sorting** on status / length / the Grep column — the hit is the row that doesn't look like all the 404s.
5. It's the automated form of Repeater: same request, but the proxy iterates the wordlist for you.

**Next:** the module wrap-up — ZAP's fuzzer equivalent and the final review of everything the proxy can do.

— Tides
