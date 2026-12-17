Day 13: section 6 of **Using Web Proxies**, **automatic modification**. This is the "set a rule once" upgrade to the hand-editing from the last two days.

Burp calls it **Match and Replace**; ZAP calls it **Replacer**. Same idea: match some text in a request or response, replace it, and the proxy does it on every matching message by itself. No more clicking Forward and retyping the same change.

The two examples made it concrete. First, rewrite the **User-Agent** header on every request, handy for getting past filters that key off the browser string. Then the one that actually solved a problem from yesterday: a **response-body** rule that keeps the "numbers only" field unlocked. In Part 3, that HTML edit vanished on every refresh. As a rule, it reapplies itself each page load, so the lock just stays gone.

The thread through this whole module is one sentence now: the proxy can rewrite anything that flows through it, and Match and Replace makes that rewrite automatic.

**Today's write-up:**

- [Using Web Proxies Part 4: Automatic Modification (Match & Replace / Replacer)](/post?slug=walkthrough-htb-using-web-proxies-pt4)

Thirteen days, thirteen days logged. 🌊

— Tides
