Part 13 — the **Skills Assessment** for HTB Academy's **Using Web Proxies**. This is the module's final boss: four questions that each pull a different skill from the module and make you *chain* them. No single trick solves it — you need interception, encoding, fuzzing and tool-proxying all in one sitting. As always: **method and approach only. Every flag and answer is withheld** — the whole point is doing it yourself.

## Q1 — the "disabled" button (`/lucky.php`)

A button on the page *looks* disabled. The lesson from [Part 3](/post?slug=walkthrough-htb-using-web-proxies-pt3): **disabled is a client-side costume, not a lock.** The `disabled` attribute lives in the HTML the server sent you, so you own it.

**Approach:** intercept the response for `/lucky.php` (or edit the live DOM) and **remove the `disabled` attribute** from the button — or use a Match & Replace / response-interception rule to strip it automatically. Then the button clicks like any other, and clicking it does whatever it was always wired to do. *Withholding the flag — just: the control was never really off.*

## Q2 — the multiply-encoded cookie (`/admin.php`)

The `/admin.php` cookie has been **encoded multiple times** — you decode until you reach a value exactly **31 characters** long. This is the [Part 6](/post?slug=walkthrough-htb-using-web-proxies-pt6) encoding skill: peel the layers one at a time.

**Approach:** grab the cookie, drop it into Burp's **Decoder** (or ZAP's Encoder/Decoder, Ctrl+E), and decode layer by layer — it's typically a stack like Base64 → URL → Base64 again. **Smart decode** helps identify each layer. Stop when you hit the 31-char string; that's the answer. *Not posting the value — the skill is recognising the layering and unwrapping it in order.*

## Q3 — fuzz the last character of the md5 cookie

The 31-char value from Q2 is an **md5 hash missing its last character** (real md5 is 32). So you brute-force that final character — but each candidate has to be **re-encoded through the same layers** you peeled in Q2 before it's sent. This is [Part 8](/post?slug=walkthrough-htb-using-web-proxies-pt8) (Intruder) + [Part 6](/post?slug=walkthrough-htb-using-web-proxies-pt6) (encoding) fused together.

**Approach:**
1. Send the `/admin.php` request to **Burp Intruder**.
2. Set the payload position on the **last character** of the (decoded) cookie — append `§§` so Intruder iterates there.
3. Load the **`alphanum-case.txt`** wordlist from SecLists as the payload.
4. Add **Payload Processing** rules to **re-encode** each candidate through the exact layers from Q2 (e.g. Base64 → URL-encode), so what goes on the wire matches the cookie format the server expects — *this is the whole trick*.
5. Start the attack, sort results by response length/status, and the odd one out is the valid hash. *Flag withheld — the lesson is that fuzzing and encoding stack: you fuzz the plaintext but transmit it encoded.*

## Q4 — capture Metasploit's request (`coldfusion_locale_traversal`)

A Metasploit module (`auxiliary/scanner/http/coldfusion_locale_traversal`) isn't behaving, so you **proxy Metasploit through Burp** to see the exact request it fires, then read a directory name out of the traversal path. Straight out of [Part 7](/post?slug=walkthrough-htb-using-web-proxies-pt7).

**Approach:** in msfconsole, `set PROXIES HTTP:127.0.0.1:8080` so the module's traffic lands in Burp's HTTP history. Run it, find the captured request, and read the path it's requesting — the directory-traversal URL has the form `/XXXXX/administrator/..`, and the `XXXXX` is right there in the captured request. *Withholding the specific directory name — the skill is that proxying a tool lets you see and verify exactly what it sends, instead of debugging blind.*

## Why this assessment is good

Look at what it forces you to combine:

1. **Response interception** — defeat a client-side `disabled`.
2. **Layered decoding** — unwrap a multiply-encoded cookie.
3. **Intruder + payload processing** — fuzz a value while encoding every request.
4. **Tool proxying** — capture and read a Metasploit request.

That's four of the module's core skills, and Q3 literally *fuses* two of them. It's the perfect proof that these tools aren't separate tricks — they're one workflow. You intercept, you decode, you fuzz, you proxy, and real targets need all of it at once.

**Using Web Proxies — skills assessment cleared, module 100% done.** ✅ Everything withheld; go earn your own flags.

— Tides
