Day 12: kept **Using Web Proxies** going with section 5, **intercepting responses**. Just the one post today.

Part 2 was about editing what I *send*. Today was the mirror image: editing what the server *sends back*, before the browser renders it. The proxy sits on both sides of the conversation, so it can rewrite the page itself, not just the request.

The demo made it click. That "numbers only" input box from before is locked down three ways: `type="number"`, a `maxlength`, and a bit of JavaScript that trims your input. All three live in the HTML. Intercept the response, change `type="number"` to `type="text"`, bump the `maxlength`, forward it, and the browser happily renders my version with the lock gone. The server never knew those rules existed. They were only ever instructions to *my* browser.

Same lesson as every day this week, from a new angle: client-side restrictions are UX, not security. Nothing the page does counts unless the server re-checks it.

**Today's write-up:**

- [Using Web Proxies Part 3: Intercepting & Editing Responses](/post?slug=walkthrough-htb-using-web-proxies-pt3)

Twelve days, twelve days logged. 🌊

— Tides
