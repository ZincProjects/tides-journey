Part 5 of HTB Academy's **Using Web Proxies**. Up to now, trying one more variation on a request meant intercepting, editing, forwarding, and checking the browser — five or six steps, every single time. Section 7 fixes that with **request repeating**: Burp's **Repeater** and ZAP's **Request Editor**. As always, workflow and method only — no flags or payloads.

## 1. Why repeating exists

The earlier sections got me to a point where I could change a request's value and see a different response. But to test the *next* value, I had to do the whole intercept-edit-forward-check dance again. For anything where you want to try many variations in a row, that's painfully slow.

**Request repeating** lets you resend any request that has already passed through the proxy, edit it in place, and see the response right there in the tool — no re-intercepting between tries.

![Intercept one request once and send it to Repeater; then loop: edit, Send, read the response, tweak, Send again — two steps per attempt instead of five or six.](/posts/img/repeater-loop.svg)

## 2. Proxy history: where requests come from

Both tools keep a **history** of everything that has passed through the proxy, even with interception off. That's where you pick the request to repeat.

- **Burp:** **Proxy → HTTP history**. A table of every request with method, URL, status, length, MIME type and more.
- **ZAP:** the **History** tab at the bottom of the main window (or the History pane in the HUD).

Both let you **filter and sort** the history, which matters once an app has generated hundreds of requests and you're hunting for one. Clicking any row shows that request and its response side by side.

> **Note on WebSockets:** both tools keep a separate **WebSockets history** too — the background connections an app keeps open after load (live updates, data fetching). Useful for deeper testing, but out of scope here.

## 3. Repeating in Burp (Repeater)

1. In **HTTP history** (or the intercept window), find the request you want.
2. Right-click → **Send to Repeater**, or press **Ctrl+R**. Jump to the tab with **Ctrl+Shift+R**.
3. In the **Repeater** tab you get the request on the left, response on the right.
4. Edit anything in the request, then click **Send** (or **Ctrl+Space**). The response updates immediately.
5. Change something, Send again. Repeat as many times as you like.

A few things that make it faster:

- **Right-click → Change Request Method** flips POST↔GET without rewriting the request by hand.
- The **Inspector** panel breaks the request into request attributes, query params, body params, cookies and headers, so you can edit a single value cleanly instead of hunting through raw text.
- Repeater keeps **numbered tabs**, so you can park several different requests and flick between them.

## 4. Repeating in ZAP (Request Editor)

ZAP's equivalent:

1. Find the request in the **History** tab.
2. Right-click → **Open/Resend with Request Editor**.
3. The editor opens with the request; edit it and click **Send**.
4. The response shows in the same window.

Same idea, slightly different name. Burp calls it Repeater; ZAP calls it the Request Editor (resend).

## 5. What repeating is actually *for*

The reason this matters: once you've found a request that does something interesting, **enumeration** means trying many small variations of it and reading each response. Repeater turns that from a chore into a tight loop:

- Testing a parameter against a list of values to see which ones behave differently.
- Walking through IDs one at a time (the IDOR pattern from earlier modules).
- Probing how an endpoint reacts to malformed, empty, or oversized input.
- Checking whether a fix actually closed something, by replaying the exact request that triggered it.

Each of these is "same request, change one thing, read the response" — exactly what Repeater is built for. When the variations get *numerous* enough that you'd rather automate them, that's the next tool (Intruder / the fuzzer). Repeater is the manual, precise version.

> **Honest note on the lab:** section 7's exercise is to use Repeater to **quickly run different commands** against the earlier command-injection point and read each response, to find another flag. I'm keeping to my usual rule here: **no payloads, no flags.** The transferable skill is the Repeater loop itself — send the request over, edit the one parameter, hit Send, read the response, repeat. Whatever you learned to put in that parameter in the earlier sections, Repeater just lets you iterate on it fast. The module's hint is there if you're stuck.

## 6. Repeater vs intercept, when to reach for which

| | Intercept (sections 4–5) | Repeater (this section) |
|---|---|---|
| Catches a live request before it's sent | ✓ | — (works on a copy) |
| Good for a one-off change to a real in-flight request | ✓ | overkill |
| Good for trying many variations fast | ✗ (5–6 steps each) | ✓ (edit + Send) |
| Response shown in-tool | after forwarding | immediately, side by side |
| Affects what the browser sees | yes | no (it's your own separate request) |

**Rule of thumb:** intercept to *catch and tweak* something happening right now; send it to **Repeater** the moment you realise you'll want to try it more than once.

## Key takeaways

1. **Request repeating** resends a request that already went through the proxy, so you can iterate without re-intercepting.
2. Requests come from **proxy history** (Burp: HTTP history; ZAP: History tab), which you can filter and sort.
3. **Burp Repeater:** Ctrl+R to send, edit, Ctrl+Space / Send, read response, repeat. Use the Inspector and Change Request Method to edit cleanly.
4. **ZAP:** right-click → **Open/Resend with Request Editor** does the same job.
5. Repeater is the **manual enumeration loop** — same request, change one thing, read the response. When you want it automated, that's Intruder / the fuzzer next.

**Next:** encoding and decoding (Burp Decoder, ZAP Encode/Decode) — turning Base64, URL-encoding and hashes back and forth while testing.

— Tides
