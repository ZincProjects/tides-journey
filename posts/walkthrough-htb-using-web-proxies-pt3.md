Part 3 of HTB Academy's **Using Web Proxies**. [Part 2](/post?slug=walkthrough-htb-using-web-proxies-pt2) edited requests on the way *out*. Section 5 flips it around: **intercepting the response on the way back**, so you can change the page itself before the browser ever renders it. Method and workflow only, no flags or payloads.

## 1. The idea: edit the page, not just the request

So far I've been changing what I *send*. But the proxy sits on both sides of the conversation, so it can also change what the server *sends back*.

![Request interception edits the data on the way out; response interception edits the HTML on the way back, before the browser renders it.](/posts/img/response-interception.svg)

Why would you want to edit a response? Because the browser is the thing enforcing all those client-side restrictions. If you change the HTML *before* it reaches the browser, the restriction never exists in the first place:

- **Re-enable a disabled button** (remove `disabled`).
- **Reveal a hidden field** (`type="hidden"` → `type="text"`).
- **Loosen an input limit** (`maxlength`, `type="number"` → `type="text"`).
- **Strip client-side JavaScript validation** so the field accepts anything.

This is the same lesson as Part 2, from the other direction: **the restrictions live in the page, and the page is just text the proxy can rewrite.**

## 2. Turning response interception on

### Burp

Response interception is **off by default**. Turn it on in **Proxy → Proxy settings → Response interception**, and tick **"Intercept responses based on the following rules"**.

- There's a rules table so you only stall the responses you care about (e.g. match on `Content-Type: text/html`), instead of every image and script.
- The flow then becomes: intercept the **request**, forward it, and Burp stalls the **response** for you to edit before it continues to the browser.

### ZAP

In ZAP, the **break** button (Ctrl+B, from Part 2) already catches **both** directions. When you step a request through, ZAP shows you the response next, ready to edit. There's no separate setting to enable.

## 3. A worked example: the "numbers only" field

The demo page from Part 2 has an input that only accepts numbers. In the browser you physically can't type anything else, because the HTML looks like this:

```html
<input type="number" id="ip" name="ip" min="1" max="255" maxlength="3"
  oninput="javascript: if (this.value.length > this.maxLength)
    this.value = this.value.slice(0, this.maxLength);"
  required>
```

Three things are fighting you, all **client-side**:

1. `type="number"` — the field rejects non-numeric characters.
2. `maxlength="3"` — no more than 3 characters.
3. The `oninput` JavaScript — trims anything longer than `maxLength` as you type.

### Editing the response

1. In Burp, turn on **response interception** (above).
2. Turn request interception on too, then **force a full refresh** of the page (**Ctrl+Shift+R**, so the HTML is fetched fresh rather than from cache).
3. Forward the request. Burp now stalls the **response** containing that HTML.
4. Edit the HTML right there in the intercept window:
   - `type="number"` → **`type="text"`** (now it accepts any character)
   - `maxlength="3"` → **`maxlength="100"`** (now it accepts long input)
5. Forward the response. The browser renders *your* version of the page.

Back in Firefox, the input box now takes **any value you type**, directly in the browser. No proxy editing needed for each attempt any more, because you removed the restriction at the source.

> **Why this matters:** the server never knew or cared about `type="number"`. That attribute was only ever a hint to *your* browser. Editing the response just makes the browser stop enforcing a rule the server was never relying on. Same as Part 2: **client-side validation is UX, not security.**

> **Honest note on the lab:** section 5 ends with an exercise that reuses the command from the earlier section, now typed straight into the unlocked field. As with Part 2, I'm **not** posting the payload or the flag. The thing worth remembering is the *technique* — intercept the response, rewrite the HTML, drop the client-side lock — not the specific string. The module's hint is there if you get stuck on the box.

## 4. Request vs response interception, side by side

| | Intercept **request** | Intercept **response** |
|---|---|---|
| Edits | What you **send** (params, headers, cookies, method, body) | What you **receive** (the HTML/JS/JSON of the page) |
| Typical use | Bypass server-side checks, inject payloads, tamper with values | Re-enable disabled controls, reveal hidden fields, strip client-side limits |
| Burp | On by default | **Off** by default — enable in Proxy settings |
| ZAP | Break button | Same break button catches it too |
| Permanence | One request at a time | Changes the page for as long as it's loaded |

**When to use which:** if the thing stopping you is **in the page** (a greyed-out button, a locked field), edit the **response**. If the thing stopping you is **on the server** (it rejects a value you sent), edit the **request**. Often you'll do both: edit the response to let the browser send something, or just edit the request directly and skip the page entirely.

## Key takeaways

1. The proxy sits on **both sides**, so it can edit the **response** as well as the request.
2. Editing the response lets you **rewrite the page**: re-enable disabled buttons, show hidden fields, remove input limits.
3. In **Burp**, response interception is **off by default** — enable it in **Proxy settings**. In **ZAP**, the **break** button already does both.
4. Client-side restrictions (`type`, `maxlength`, `disabled`, `oninput` validation) are **only enforced by the browser**, so rewriting the HTML removes them.
5. Response-editing and request-editing are two angles on the same truth: **nothing the client does is a security control unless the server re-checks it.**

**Next:** automating the boring parts — Burp's **Repeater** and **Intruder** (and ZAP's equivalents), so I can replay and fuzz requests instead of hand-editing every one.

— Tides
