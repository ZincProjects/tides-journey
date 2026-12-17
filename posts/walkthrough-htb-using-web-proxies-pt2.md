Part 2 of HTB Academy's **Using Web Proxies**. [Part 1](/post?slug=walkthrough-htb-using-web-proxies-pt1) got traffic flowing *through* Burp and ZAP. Section 4 is where the proxy earns its name: **stopping a request mid-flight, editing it, and sending it on.** As always, method and workflow here, no flags or payloads.

## 1. Turning interception on

### Burp

- Go to **Proxy → Intercept** and click the **Intercept off / on** button.
- With it **on**, every request from the pre-configured browser **stops in Burp** and waits for you.
- For each held request you can:
  - **Forward:** send it to the server (after any edits).
  - **Drop:** throw it away, so the server never sees it.
- The dropdown by **Forward** adds options like **"Respond to this request"** and intercepting the **response**, so you can edit what comes *back* too.

### ZAP

- The intercept control (ZAP calls it a **break**) is the **round button** in the top bar; it turns red when on. Shortcut: **Ctrl+B**.
- Held requests appear in the **Break** tab, with **Step**, **Continue** and **Drop** buttons that do the same jobs as Burp's Forward/Drop.

**The mental model:** interception is a pause button on the conversation between browser and server. While a request is paused, it's just editable text. You change it, then let it go.

## 2. Reading a held request

When a request is paused, you see the raw HTTP, the same anatomy from [Web Requests](/post?slug=walkthrough-htb-web-requests-pt1):

```http
POST /ping HTTP/1.1
Host: <target>
Content-Type: application/x-www-form-urlencoded
Content-Length: 12

ip=127.0.0.1
```

- **Request line:** method, path, version.
- **Headers:** `Host`, `Content-Type`, `Content-Length`, cookies, and so on.
- **Body:** the parameters, here a single `ip` field.

Every one of those is yours to change before you hit Forward.

## 3. Why this matters: the front end is only a suggestion

The section's demo is a page with a box that expects an **IP address** and a **Ping** button. The input looks locked down: the field validates what you type, so in the browser you can only enter something that looks like an IP.

Intercept the request, though, and that `ip=` value is just text in the body. **The browser's validation never reaches the server.** The checks ran on *your* machine, before the request left, so once the request is paused in the proxy you can replace that value with anything at all and forward it.

That's the whole lesson, and it's the same one that keeps coming up in my notes:

> The server only ever sees **what arrives**, not what the page intended to send. Any check that runs only in the browser (a required field, a disabled button, a dropdown of "allowed" options, a maxlength, JavaScript validation) is a usability feature, **not** a security control. If it isn't re-checked on the server, it isn't enforced.

This one page is a microcosm of why the proxy is the core web-testing tool. The section lists where the same intercept-and-edit move leads next, each getting its own module later:

1. SQL injection
2. Command injection
3. Upload bypass
4. Authentication bypass
5. XSS
6. XXE
7. Error handling
8. Deserialization

All of them start the same way: pause a request, change a value the front end thought was fixed, forward it, read the response.

> **Honest note on the lab itself:** section 4 ends with an exercise that uses this exact technique on the ping box to make the server do something it shouldn't. I'm deliberately **not** posting the payload or the flag here. The point I want to remember is the *principle* (client-side validation is bypassable through the proxy), not a copy-paste recipe. If you're doing the box yourself: intercept the ping request, look at how the `ip` parameter is used, and think about what the server does with that value. The module's own hint is there if you're stuck.

## 4. Safe vs unsafe interception habits

A couple of things I noted so I don't shoot myself in the foot later:

- **Interception is global while it's on.** Once it's on, *everything* the browser requests gets held: background API calls, analytics, favicon, the lot. On a busy page you'll be clicking Forward a lot. Turn it on only when you want to catch a specific action, and turn it back off (or use the HTTP history tab) the rest of the time.
- **HTTP history is the passive record.** Both tools log every request that passes through, even with interception off (**Proxy → HTTP history** in Burp, the **History** tab in ZAP). For just *looking*, that's usually enough. Interception is for when you want to *change* something on the way out.
- **Only test what you're allowed to test.** Changing requests to a target you don't own or don't have permission for isn't practice, it's an attack. HTB targets are built for this. Random sites are not.

## Key takeaways

1. **Interception is a pause button** on each request. Forward sends it, Drop kills it, and you can edit everything in between.
2. Burp: **Proxy → Intercept**. ZAP: the **break** button (Ctrl+B).
3. A paused request is **just editable text**: request line, headers and body are all fair game.
4. **Client-side validation is not security.** The server only sees what arrives, so anything checked only in the browser can be changed in the proxy.
5. Use **HTTP history** for passive viewing; turn interception on only when you need to change a specific request.

**Next:** repeating requests (Burp Repeater / ZAP's equivalent), so I can replay and tweak a request over and over without catching it fresh each time.

— Tides
