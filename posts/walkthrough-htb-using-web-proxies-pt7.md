Part 7 of HTB Academy's **Using Web Proxies**. Everything so far has been about the *browser's* traffic. Section 9 is the step that makes the proxy genuinely powerful for pentesting: routing **command-line tools and thick clients** through Burp/ZAP too, so you can see — and replay, and rewrite — the requests *they* send. Method and workflow only, no flags or payloads.

## 1. Why proxy a tool at all

A proxy on your browser only shows you what the browser does. But a real test involves scanners, scripts, exploit frameworks and standalone apps that all talk HTTP on their own. If you can't see what they send, you're debugging blind.

Point a tool at your proxy and two things happen:

- **Transparency** — you see the exact request it builds, headers and body included.
- **Every proxy feature now applies to it** — the same intercept, Repeater and Match & Replace from the earlier parts work on the tool's traffic.

![Point curl, proxychains or Metasploit at 127.0.0.1:8080 and their traffic flows through Burp/ZAP, where you can inspect, repeat and rewrite it.](/posts/img/proxy-tools.svg)

The mechanism is always the same: tell the tool to use **`http://127.0.0.1:8080`** as its proxy. *How* you tell it differs per tool, so part of the job is figuring out each one's setting.

> **Note from the module:** proxying a tool **slows it down** (every request takes a detour), so only proxy when you actually need to investigate the requests — not for normal scanning or usage.

## 2. curl — the quick one

cURL has a built-in proxy flag:

```bash
curl -x http://127.0.0.1:8080 http://target/path
```

`-x` (or `--proxy`) sends the whole request through Burp/ZAP, where it shows up in HTTP history like any browser request. For HTTPS targets you'll also need the proxy's CA trusted (or `-k` to skip verification in a lab).

## 3. proxychains — the universal one

For a tool that has **no** proxy option of its own, **proxychains** forces its traffic through a proxy anyway. It's the simplest way to route an arbitrary command-line tool.

Setup:

1. Edit **`/etc/proxychains.conf`**.
2. Scroll to the bottom. **Comment out** the default last line (the `socks4 127.0.0.1 9050` entry) by putting a `#` in front of it.
3. **Add** your proxy on a new line:
   ```
   http 127.0.0.1 8080
   ```
4. Save. Now prefix any command with `proxychains`:
   ```bash
   proxychains <your-command>
   ```

Everything that command sends is funnelled through Burp/ZAP. This is the go-to when a tool is a black box about its own networking.

## 4. Metasploit — set PROXIES

Exploit frameworks make HTTP requests too, and it's genuinely useful to watch (and debug) what a module actually sends. Metasploit has a module option for it:

```
msfconsole
msf6 > use auxiliary/scanner/http/robots_txt
msf6 auxiliary(...) > set PROXIES HTTP:127.0.0.1:8080
msf6 auxiliary(...) > set RHOST <server-ip>
msf6 auxiliary(...) > set RPORT <port>
msf6 auxiliary(...) > run
```

The key line is **`set PROXIES HTTP:127.0.0.1:8080`**. After `run`, switch to Burp/ZAP, open **HTTP history**, and the module's request is sitting there — method, path, headers and all — exactly as it went out. The same works for other scanners and exploits: set the proxy, run, read the history.

## 5. The general pattern (and thick clients)

The same idea extends to almost anything: standalone scripts, desktop "thick client" apps, mobile apps on a configured device. If you can point its traffic at `127.0.0.1:8080`, you can:

- **examine** exactly what it sends and receives,
- **repeat** an interesting request in Repeater,
- **modify** it with Match & Replace or by intercepting.

The only variable is *how* each tool is told to use a proxy — a flag, a config file, a system setting, or proxychains as the catch-all.

> **Honest note on the exercise:** section 9's question asks you to run `auxiliary/scanner/http/http_put` in Metasploit through Burp against any site, then read the sent request and give its **last line**. I'm keeping to my rule of not posting module answers. But the *method* is the whole point, and it's worth doing: `use auxiliary/scanner/http/http_put`, `set PROXIES HTTP:127.0.0.1:8080`, set `RHOSTS`/`RPORT` (and the module's path/filename options), `run`, then open Burp's **HTTP history**, click the request, read it in the **Raw** tab. The `http_put` module uploads a small test file, so the last line of the request is the **body it writes** — you'll see it plainly in the raw request once it's gone through the proxy. That's exactly the transparency this section is about.

## Key takeaways

1. Proxying isn't just for the browser — route **command-line tools and thick clients** through Burp/ZAP to see their traffic.
2. The mechanism is always "use **`http://127.0.0.1:8080`** as the proxy"; only the *how* differs per tool.
3. **curl:** `-x http://127.0.0.1:8080`. **Metasploit:** `set PROXIES HTTP:127.0.0.1:8080`.
4. **proxychains** is the universal fallback: comment the last line of `/etc/proxychains.conf`, add `http 127.0.0.1 8080`, then run `proxychains <command>`.
5. Once a tool's traffic is in **HTTP history**, every earlier skill — inspect, Repeater, Match & Replace — applies to it. Proxying slows tools down, so switch it on only while investigating.

**Next:** the final sections — Burp/ZAP extensions and automation, and wrapping up the module.

— Tides
