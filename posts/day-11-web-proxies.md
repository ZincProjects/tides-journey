Day 11: **new module, Using Web Proxies.** Four HTB modules down, and this one brings in the tools real web pentesters use all day: **Burp Suite** and **ZAP**. Today I did sections 1–3.

The idea clicked fast after Web Requests. A web proxy is a **man-in-the-middle that I set up myself**: it sits between the browser and the server, so I can see every request, stop it, change it, and send it again. Wireshark can only *watch* traffic, and HTTPS is mostly unreadable to it. A proxy sits *in the path* and can change things.

Setup was mostly clicking through installs (both tools are already on the Pwnbox), then the part that actually taught me something: **the CA certificate**. Without it, every HTTPS site throws a warning, because the proxy is literally pretending to be the site. Trusting the proxy's CA fixes that, and it also showed me why HTTPS works at all: the whole trick only works because *I* chose to trust that certificate. That's also why apps with certificate pinning refuse to talk through Burp.

Two things the module doesn't mention that I wrote down anyway: it's just **"ZAP"** now (it left OWASP in 2023), and Burp and ZAP **both default to port 8080**, so running them together needs one of them moved.

**Today's write-up:**

- [Using Web Proxies Part 1: Proxies, Setup & the CA Certificate](/post?slug=walkthrough-htb-using-web-proxies-pt1)
- [Using Web Proxies Part 2: Intercepting & Editing Requests](/post?slug=walkthrough-htb-using-web-proxies-pt2)

Section 4 was the one that made it click: **interception is a pause button** on a request, and a paused request is just editable text. The demo page has an input box that only accepts an IP address, but that check runs in the browser, so once the request is paused in Burp the value is mine to change. Same lesson as every module so far: the server only trusts what arrives, not what the page meant to send.

Eleven days, eleven days logged. 🌊

— Tides
