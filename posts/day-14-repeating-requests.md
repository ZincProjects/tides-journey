Day 14: section 7 of **Using Web Proxies**, **repeating requests**. This is the one that makes the whole toolset click into a real workflow.

Up to now, trying one more variation on a request meant intercept, edit, forward, check the browser, and do it all again. Five or six steps per attempt. Repeater (Burp) and the Request Editor (ZAP) collapse that to two: edit the request, hit Send, and the response shows up right next to it. No re-intercepting.

The flow is: grab a request from **proxy history**, send it to Repeater (Ctrl+R in Burp), then loop, edit, Send, read, tweak, Send. For enumerating anything, walking IDs, testing a parameter against a list, probing how an endpoint reacts, it turns a chore into a tight loop. When the variations get too many to do by hand, that's the next tool (Intruder / the fuzzer); Repeater is the precise manual version.

Then I kept going into section 8, **encoding/decoding**. This is the plumbing that makes the tampering actually work: a value with a space, `&` or `#` in it has to be URL-encoded or the server reads it wrong, and half of what comes back (cookies, tokens) is Base64 you have to decode to read. Burp's Decoder and ZAP's Encoder/Decoder/Hash handle both directions, and the big realisation is that **Base64 is encoding, not encryption** — no key, so anyone can peel it back. A cookie that trusts a readable `is_admin` flag is trusting data the client fully controls.

Two weeks in now. The proxy has gone from "a thing that shows me requests" to something I actually drive.

**Today's write-ups:**

- [Using Web Proxies Part 5: Repeating Requests (Repeater)](/post?slug=walkthrough-htb-using-web-proxies-pt5)
- [Using Web Proxies Part 6: Encoding & Decoding](/post?slug=walkthrough-htb-using-web-proxies-pt6)

Fourteen days, fourteen days logged. 🌊

— Tides
