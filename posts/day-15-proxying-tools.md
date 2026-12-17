Day 15: section 9 of **Using Web Proxies**, **proxying tools**. This is the one where the proxy stops being "a thing for my browser" and becomes a thing for *everything*.

Up to now every request I'd watched came from Firefox. But a real test is full of other programs that talk HTTP — scanners, scripts, exploit frameworks, standalone apps — and if I can't see what they send, I'm debugging blind. The whole section is one move: tell the tool to use `http://127.0.0.1:8080` as its proxy, and suddenly its traffic shows up in Burp's HTTP history like anything else.

Three ways that stuck:

- **curl** has it built in: `curl -x http://127.0.0.1:8080 …`.
- **proxychains** is the universal hammer — comment the last line of `/etc/proxychains.conf`, add `http 127.0.0.1 8080`, then run `proxychains <anything>`. Works even for tools with no proxy option of their own.
- **Metasploit** has `set PROXIES HTTP:127.0.0.1:8080`, so I can watch exactly what a module fires at a target and debug it.

And the payoff: once a tool's request is in HTTP history, *every* skill from the last week applies to it — inspect it, send it to Repeater, rewrite it with Match & Replace. The one catch is that proxying slows a tool down, so it's an investigate-then-turn-it-off thing, not an always-on.

Then I pushed on into section 10, **Burp Intruder** — the proxy's built-in **web fuzzer**, the in-Burp answer to `ffuf`/`gobuster`/`wfuzz`. This is where Repeater's manual loop finally gets automated: mark a spot in the request with `§…§`, hand it a wordlist, and it fires the whole list at that position. The flow has four parts — Positions, Payloads (load a wordlist, and I added a *Skip if matches regex* `^\..*$` rule to skip dotfiles), Payload Processing, and Settings, where Grep-Match on `200 OK` flags the hits so I'm not eyeballing a wall of 404s. The honest catch: free **Community Intruder is throttled to ~1 request/second**, so for anything big a CLI fuzzer still wins — but for a focused directory fuzz it's lovely to have it right there in the proxy.

And one more — section 11, **ZAP Fuzzer**, doing the exact same fuzz in ZAP for an apples-to-apples comparison. The layout maps straight across: Fuzz Locations ↔ positions, Payloads ↔ payloads, Processors ↔ processing, Options ↔ settings. Two things make ZAP the nicer *free* fuzzer though: it has **no speed throttle**, and it ships **built-in wordlists** (File Fuzzers) so I don't have to supply my own. The detail I'll remember is the **Processors** — you can MD5-hash or encode every payload before it's sent, so if a server stores a value in some transformed form, you transform your wordlist the same way and fuzz it. Neat.

**Today's write-ups:**

- [Using Web Proxies Part 7: Proxying Command-Line Tools](/post?slug=walkthrough-htb-using-web-proxies-pt7)
- [Using Web Proxies Part 8: Burp Intruder (Web Fuzzing)](/post?slug=walkthrough-htb-using-web-proxies-pt8)
- [Using Web Proxies Part 9: ZAP Fuzzer](/post?slug=walkthrough-htb-using-web-proxies-pt9)

Fifteen days, fifteen days logged. 🌊

— Tides
