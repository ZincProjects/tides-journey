New module: HTB Academy's **Using Web Proxies** (15 sections, Easy, Tier 2). [Web Requests](/post?slug=walkthrough-htb-web-requests-pt7) taught me to read and craft HTTP by hand with cURL and DevTools. This module brings in the tools pentesters actually live in: **Burp Suite** and **ZAP**. Part 1 covers sections 1–3: **what a web proxy is, installing both tools, and getting a browser to send everything through them.**

## 1. What a web proxy is

Most modern web and mobile apps are a thin front end that constantly talks to **back-end servers**. So most web app pentesting is really **testing those requests**. That applies to mobile apps too, since they talk to the same kind of APIs.

A **web proxy** sits **between the client and the server** and sees every request and response that passes through. In other words, it's a deliberate **man-in-the-middle (MITM)**, set up by you, on your own traffic.

![The browser sends traffic to Burp or ZAP on 127.0.0.1:8080, which can view, edit, drop or replay it before forwarding it to the web server. For HTTPS there are two separate encrypted connections.](/posts/img/web-proxy-mitm.svg)

### Web proxy vs Wireshark

Both let you look at traffic, but they work very differently:

| | **Wireshark** (network sniffer) | **Burp / ZAP** (web proxy) |
|---|---|---|
| What it sees | *All* packets on an interface, every protocol | HTTP/HTTPS (and WebSockets) sent **through it** |
| HTTPS | Mostly unreadable, because it's encrypted | **Readable**, because the proxy decrypts it (section 3) |
| Can it change traffic? | No, it only watches | Yes: **intercept, edit, drop, replay** |
| Best for | Network problems, non-web protocols | Web app testing |

### What a proxy lets you do

- **See every request** an app makes, including the background ones you'd never notice. It's the DevTools Network tab, but for *any* app.
- **Intercept** a request before it leaves, **change it** (parameters, headers, cookies, method), then forward it on.
- **Replay** a request again and again with small changes, to see how the server reacts.
- Plus extras, many of them covered later in this module:
  - **Scanning:** web vulnerability scanning
  - **Fuzzing:** sending thousands of payload variations
  - **Crawling:** mapping every page of an app
  - **Mapping:** building a picture of the app's structure
  - **Analysis** and **testing configurations**
  - **Code review**

**My take:** Web Requests showed me the server only trusts *what arrives*, not what the page was "supposed" to send. A proxy turns that idea into a workflow. Every hidden field, disabled button and client-side check is just bytes in a request that I can edit.

## 2. Setting up Burp Suite and ZAP

Both tools run on Windows, macOS and Linux, and both are **pre-installed** on the Pwnbox, Kali and Parrot.

### Burp Suite

- Download it from PortSwigger's site and run the installer for your OS. Then start it from the app menu or by typing `burpsuite` in a terminal.
- Alternatively, grab the **JAR** file and run it on any OS that has Java: `java -jar /path/to/burpsuite.jar`.
- On startup, Burp asks you to create a **project**. Then it asks for a configuration: **use Burp defaults** is fine for now.

**Community vs Pro:**

| | **Community** (free) | **Professional** (paid) |
|---|---|---|
| Proxy, Repeater, Decoder, Comparer | ✓ | ✓ |
| Saving projects | ✗, **temporary projects only** | ✓ |
| Intruder (automated attacks) | ✓, but **heavily rate-limited** | ✓, full speed |
| Active web vulnerability scanner | ✗ | ✓ |
| Extensions that need Pro | ✗ | ✓ |

### ZAP (Zed Attack Proxy)

- **Free and open source**, with no paid tier and no rate limits on its features. That's its big selling point compared with Burp Community.
- Install it from the download page, or run `zaproxy` on Linux.
- On startup it asks whether to **save the session**. "No, I do not want to persist this session" is fine for practice.

> **Honest note: it's just "ZAP" now, not "OWASP ZAP".** The module and lots of older guides still say OWASP ZAP. In 2023 the project left OWASP and was renamed simply **ZAP**, and in 2024 its core team joined Checkmarx ("ZAP by Checkmarx"). It's still free and open source, and it's the same tool. Only the name and the organisation behind it changed.

> **Note:** both tools run on **Java**. The installers bundle their own Java runtime, so you only need to install Java yourself if you use the bare JAR.

**Which one to learn?** Both. Burp is the industry default and what most write-ups use. ZAP is the free tool with no rate limits, and its automation is great for scripts and CI pipelines. The module teaches them side by side, so I'll compare them as I go.

## 3. Proxy setup: getting traffic into the tool

To be useful, the proxy needs your app's traffic to go **through it**. There are two ways.

### Option A: the pre-configured browser (easiest)

Both tools ship with a **built-in browser** (Chromium-based) that's already set up: it uses the proxy and already trusts its certificate.

- **Burp:** **Proxy → Intercept → Open browser**
- **ZAP:** the **Firefox/Chrome icon** in the top bar ("Manual Explore")

That's it. Everything you browse in it shows up in the tool.

### Option B: your own browser (Firefox + FoxyProxy)

Sometimes you want your own browser, with its extensions and profiles. Then you set the proxy yourself.

- Both Burp and ZAP listen on **`127.0.0.1:8080`** by default (127.0.0.1 is localhost, your own machine).
- Firefox *can* point at that in its network settings. But switching back and forth by hand gets old fast, so the module uses the **FoxyProxy** extension: add a proxy profile with **IP `127.0.0.1`, port `8080`**, then switch it on or off with one click. (FoxyProxy is pre-installed in the Pwnbox's Firefox.)

> **Tip: port clash.** Burp and ZAP *both* default to 8080, so if you run them at the same time, one will fail to start its proxy. Change one of them (e.g. ZAP to **8081** under *Tools → Options → Network → Local Servers/Proxies*) and add a second FoxyProxy profile for it.

### Installing the CA certificate (for HTTPS)

With only the proxy set, **HTTP** works but **HTTPS** sites throw certificate errors. Here's why:

1. Your browser starts an HTTPS connection, but the **proxy** answers instead of the real site.
2. The proxy makes up a certificate for that site on the fly, signed by **its own certificate authority (CA)**.
3. Your browser has never heard of that CA, so it warns you: "someone may be impersonating this site". Which, to be fair, is exactly what's happening.

The fix is to tell the browser to **trust the proxy's CA**:

1. **Get the certificate.**
   - **Burp:** with FoxyProxy set to Burp, browse to **`http://burp`** and click **CA Certificate**.
   - **ZAP:** go to **Tools → Options → Network → Server Certificates** and click **Save**.
2. **Import it into Firefox:** go to `about:preferences#privacy`, scroll to the bottom, and click **View Certificates**. Open the **Authorities** tab, click **Import**, and pick the file.
3. Tick **"Trust this CA to identify websites"** (and "…email users"), then click OK.

Now HTTPS traffic decrypts cleanly in the tool. The diagram at the top shows why: there are really **two** encrypted connections. One runs between your browser and the proxy (using the proxy's certificate), and one runs between the proxy and the real site (using the site's real certificate). The proxy decrypts in the middle.

> **Honest note: be careful where you install that CA.** A trusted CA certificate is powerful. Anyone holding the matching **private key** can impersonate *any* HTTPS site to that browser. Burp and ZAP generate a unique CA for each install, so the risk is low. But best practice is to install it **only in a separate testing browser or profile**, not the one you use for banking and email. Or just use the pre-configured browser, which keeps it all contained.

> **Honest note: this is also why some apps "break" under a proxy.** HTTPS is designed to defeat exactly this kind of middleman. It only works here because *you* chose to trust the proxy. Apps that use **certificate pinning** (common in banking and mobile apps) only accept one specific certificate, so they'll refuse to connect through Burp until the pinning is bypassed. That's a whole topic of its own for mobile testing.

## Key takeaways

1. A web proxy is a **MITM you set up on purpose**. It lets you see, intercept, change and replay every HTTP(S) request.
2. **Wireshark watches packets. Burp and ZAP sit in the path** and can change traffic.
3. **Burp Community** is free but has temporary projects and a slow Intruder. **ZAP** is fully free and open source (and no longer "OWASP" ZAP).
4. Get traffic in with the **pre-configured browser**, or with **FoxyProxy → 127.0.0.1:8080**. Watch out for the port clash if you run both tools.
5. For HTTPS, the browser must **trust the proxy's CA**. Keep that certificate out of your everyday browser.

**Next:** section 4 onwards, actually **intercepting and changing requests**. This is where the proxy starts to feel like a superpower.

— Tides
