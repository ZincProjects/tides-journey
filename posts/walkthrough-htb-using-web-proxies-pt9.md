Part 9 of HTB Academy's **Using Web Proxies**. [Part 8](/post?slug=walkthrough-htb-using-web-proxies-pt8) did web fuzzing in Burp Intruder; section 11 does the exact same job in **ZAP Fuzzer**, as an apples-to-apples comparison. The headline difference: ZAP Fuzzer has fewer bells and whistles than Intruder, but it **isn't throttled** — so for free use it's actually the faster, more practical fuzzer. Method and workflow only, no flags or payloads.

## 1. Why ZAP Fuzzer

ZAP's fuzzer is missing some of Intruder's advanced features, but **ZAP doesn't throttle fuzzing speed**. That one fact flips the free-tier verdict from Part 8: free Burp Intruder crawls at ~1 req/sec, while ZAP Fuzzer runs at full speed with built-in wordlists included. For anyone without Burp Pro, ZAP Fuzzer is the better free fuzzing tool.

![Burp Intruder and ZAP Fuzzer are the same tool with different names: positions↔locations, payloads↔payloads, processing↔processors, settings↔options — but free Burp throttles and ZAP doesn't.](/posts/img/intruder-vs-zap.svg)

## 2. Starting a fuzz

Same pattern as Intruder: visit the page so the request lands in **proxy history**, then right-click it → **Attack → Fuzz**, which opens the **Fuzzer** window. The four things to configure map one-to-one onto Intruder:

- **Fuzz Location** ↔ Intruder's payload position
- **Payloads** ↔ Intruder's payloads
- **Processors** ↔ Intruder's payload processing
- **Options** ↔ Intruder's settings

## 3. Locations — where the payload goes

The **Fuzz Location** is ZAP's version of the payload position. Instead of `§…§` markers, you **select the text** in the request you want to iterate (e.g. the `test` in the path) and click **Add**. ZAP drops a **green marker** on it and opens the Payloads window. To fuzz directories, you mark the directory name in the path.

## 4. Payloads — the wordlist

Click **Add** and pick from ~8 payload types. The useful ones:

- **File** — load your own wordlist from a file.
- **File Fuzzers** — ZAP's **built-in** wordlist databases. This is a real convenience: you don't need to supply your own. For directory fuzzing you can pick, say, `dirbuster → directory-list-1.0.txt` straight out of the box. (More databases are installable from the ZAP Marketplace.)
- **Numberzz** — generates number sequences with a custom increment (handy for walking IDs).

## 5. Processors — transforming each payload

**Processors** are ZAP's payload processing — a rule applied to every word *before* it's sent. There's a good spread:

- **Base64 Decode/Encode**, **URL Decode/Encode**
- **MD5 Hash**, **SHA-1/256/512 Hash**
- **Prefix String** / **Postfix String** (bolt a fixed string on either side)
- **Script** — run your own custom script on each payload

For a plain directory fuzz you'd add **URL Encode** so special characters don't break the request, then hit **Generate Preview** to see the final payloads before launching. The hashing processors matter more than they look — if an app stores a value as, say, an MD5 of something, you can make the fuzzer hash each wordlist entry on the fly so the hashes line up with what the server expects.

## 6. Options — speed and strategy

The **Options** tab is ZAP's settings. The big one is **Concurrent Scanning Threads per Scan** — bump it (e.g. to 20) and the scan rips through the list, because there's no throttle to fight. Other options:

- **Payload Replacement Strategy** — **Depth First** (exhaust one position's whole list before moving on — e.g. all passwords for one user) vs **Breadth First** (one payload across all positions first).
- **Retries on IO Error**, **Delay when fuzzing**, **Follow Redirects**.

Thread count is really bounded by your CPU and how many connections the server tolerates, not by the tool.

Then **Start Fuzzer** and read the results, sorting on status/length just like Intruder.

> **Honest note on the exercise:** section 11's question has a nice twist. A directory found earlier sets a **cookie that is the MD5 hash of the username** (you can see the `guest` user's md5 cookie in the request). The task: grab a request with that cookie from `/skills/`, then use ZAP Fuzzer to fuzz the cookie with **MD5-hashed usernames** (from SecLists' `top-usernames-shortlist.txt`) to find the one that unlocks the flag. As always I'm **not posting the flag or the winning username** — just the method, which is a genuinely clever use of processors:
> 1. Capture the `/skills/` request (with its cookie) and send it to the Fuzzer.
> 2. Set the **Fuzz Location** on the **cookie value**.
> 3. **Payloads** → load the username wordlist (`top-usernames-shortlist.txt`).
> 4. **Processors** → add **MD5 Hash**, so each username is hashed to match the cookie format the server expects (the whole trick).
> 5. **Start Fuzzer**, sort the results, and the username whose md5 gets a different/authorised response is the one — open that response to read what it returns.
>
> The lesson isn't the answer, it's the shape: *the server stores a transformed value, so transform your wordlist the same way and fuzz it.*

## Key takeaways

1. **ZAP Fuzzer** does the same job as Burp Intruder, with a near-identical layout (Locations / Payloads / Processors / Options).
2. Its killer advantage for free users: **no speed throttle**, plus **built-in wordlists** (File Fuzzers) you don't have to supply.
3. **Fuzz Location** = select the text + **Add** (green marker), not `§…§`.
4. **Processors** can hash or encode each payload on the fly — **MD5/SHA**, Base64, URL, prefix/postfix, or a custom **Script** — which lets you fuzz values the server stores in a transformed form.
5. **Options** → raise **Concurrent Scanning Threads** for speed, and choose **Depth vs Breadth First** for how payloads sweep the positions.

**Next:** the home stretch of the module — extensions and the final wrap-up of everything Burp and ZAP can do.

— Tides
