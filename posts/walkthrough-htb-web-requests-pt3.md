Part 3 of HTB **Web Requests**, section 4: **HTTP Headers**. Part 2 showed where headers sit in a request and response. This part goes through what the important ones actually do, and which ones matter for attacking and defending. The flag is hidden.

## 1. Header categories (and a nice honesty from the module)

Headers are `Name: value` lines that pass extra information between client and server. The module sorts them into five groups:

1. **General**: used in both requests and responses
2. **Entity** (representation): describe the body being sent
3. **Request**: sent only by the client
4. **Response**: sent only by the server
5. **Security**: response headers that tell the browser how to protect the user

What I liked: the module itself points out that this five-way split comes from the old **RFC 2616** (HTTP/1.1, 1999), which was replaced in 2014 and again in 2022 by **RFC 9110**. The current spec groups headers by **function** instead. The categories are kept as a learning model, which is a fair choice. For once there's no "honest note" needed, because the module already wrote it.

## 2. General headers

| Header | Example | What it does |
|---|---|---|
| `Date` | `Date: Wed, 16 Feb 2022 10:38:44 GMT` | When the message was created (in UTC) |
| `Connection` | `Connection: close` / `keep-alive` | Close the TCP connection after this message, or keep it open for more requests |
| `Cache-Control` | `Cache-Control: no-store` | Whether browsers and proxies may cache the message |

**Security angle:** pages with **session tokens or personal data** should send `Cache-Control: no-store`. Otherwise that data can end up written to disk or in a shared proxy cache, where the next person on the same computer or network can find it.

## 3. Entity (representation) headers

These describe the **body**.

| Header | Example | What it does |
|---|---|---|
| `Content-Type` | `text/html; charset=UTF-8`, `application/json` | What kind of data the body is, and its character encoding |
| `Content-Length` | `Content-Length: 385` | Body size in bytes, so the receiver knows where it ends |
| `Content-Encoding` | `Content-Encoding: gzip` | The body was compressed (or otherwise transformed) |
| `Transfer-Encoding` | `Transfer-Encoding: chunked` | The body is sent in pieces, without knowing the total size up front |
| `boundary` | `multipart/form-data; boundary=b4e4fbd93540` | Separates the parts of a multi-part body, like a form with a file upload |

**Security angles:**

- **`Content-Length` vs `Transfer-Encoding`:** if a front-end proxy and a back-end server **disagree about where a request ends** (one trusts `Content-Length`, the other `Transfer-Encoding: chunked`), an attacker can hide a second request inside the first. That's **HTTP request smuggling**, one of the more advanced web attacks, and it starts from these two headers.
- **`Content-Type`** matters for file uploads (Web Apps Part 9): an upload filter that only trusts the `Content-Type` the client sends is trivially fooled.

## 4. Request headers

| Header | Example | What it does |
|---|---|---|
| `Host` | `Host: www.inlanefreight.com` | Which site on the server you want |
| `User-Agent` | `User-Agent: curl/7.77.0` | Which client you are: browser, version, OS |
| `Referer` | `Referer: http://www.inlanefreight.com/` | The page that linked you here |
| `Accept` | `Accept: */*` | Which content types you can handle (`*/*` = anything) |
| `Cookie` | `Cookie: PHPSESSID=b4e4fbd93540` | Your cookies, as `name=value` pairs separated by `;` |
| `Authorization` | `Authorization: Basic …` / `Bearer …` | Credentials or a token for authentication |

**Security angles:**

- **`Host`:** one server often hosts several sites, picked by this header. Changing it can uncover **hidden sites (virtual hosts)** on the same IP, and an app that trusts it blindly (for example, to build password-reset links) can be hit with **Host header injection**.
- **`User-Agent` and `Referer` are just text.** I can send any value. A site that only shows an admin page when `Referer` is its own admin panel, or blocks requests that say `curl`, is relying on something the client fully controls (the same lesson as Web Apps Parts 1–2).
- **`Cookie` and `Authorization`** carry your identity. Whoever has those values **is** you, which is why XSS goes after cookies and why tokens should never appear in URLs (Part 1).

## 5. Response headers

| Header | Example | What it does |
|---|---|---|
| `Server` | `Server: Apache/X.Y.ZZ (Ubuntu)` | Which web server answered |
| `Location` | `Location: https://www.inlanefreight.com/login` | Where to go next, used with `3xx` redirects |
| `Set-Cookie` | `Set-Cookie: PHPSESSID=…; Secure; HttpOnly; SameSite=Strict` | Tells the browser to store a cookie |
| `WWW-Authenticate` | `WWW-Authenticate: Basic` | Which login method the server expects (sent with `401`) |

**Security angles:**

- **`Server`** gives away software and version: free fingerprinting (Part 2). Hardening guides recommend hiding or genericising it.
- **`Location`:** if the redirect target comes from user input (`/login?next=https://evil.com`), the site can be used to send victims anywhere: an **open redirect**, great for phishing because the link starts with a trusted domain.
- **`Set-Cookie` attributes** decide how safe a session cookie is:

| Attribute | Protects against |
|---|---|
| `Secure` | Sending the cookie over plain HTTP, where it could be sniffed |
| `HttpOnly` | JavaScript reading it, which blocks cookie theft through XSS (Web Apps Part 4) |
| `SameSite=Strict` / `Lax` | The browser attaching it to cross-site requests, which blocks classic CSRF (Web Apps Part 5) |

A session cookie missing these is a finding in itself.

## 6. Security headers

Response headers whose whole job is protecting the user. These are the ones I'll check on every target:

| Header | Example | Defends against |
|---|---|---|
| `Content-Security-Policy` | `script-src 'self'` | **XSS**: the browser only runs scripts from allowed sources |
| `Strict-Transport-Security` | `max-age=31536000` | **SSL stripping**: always use HTTPS for this site (Part 2) |
| `X-Content-Type-Options` | `nosniff` | The browser guessing a file's type, which can turn an uploaded "image" into running HTML/JS |
| `X-Frame-Options` | `DENY` | **Clickjacking**: the page can't be loaded inside someone else's `<iframe>` (now mostly replaced by CSP's `frame-ancestors`) |
| `Access-Control-Allow-Origin` | `https://www.inlanefreight.com` | Controls which other sites may read responses (**CORS**). Misconfigured, e.g. reflecting any `Origin` with credentials allowed, it lets other sites read your data |
| `Referrer-Policy` | `origin` | Leaking full URLs (with tokens or IDs in them) in the `Referer` header |

**Missing security headers** is one of the most common findings in real web assessments. It's quick to check with `curl -I` and a short list.

## 7. Headers with cURL

| Flag | What it does |
|---|---|
| `-I` | Send a **`HEAD`** request: response headers only, no body |
| `-i` | Send the normal request and show headers **plus** body |
| `-v` | Show request **and** response headers |
| `-H 'Name: value'` | Set any request header |
| `-A 'value'` | Set the `User-Agent` |
| `-b 'name=value'` | Send a cookie |

```bash
curl -I https://www.inlanefreight.com                    # just the headers
curl https://www.inlanefreight.com -A 'Mozilla/5.0'      # pretend to be a browser
curl http://target/ -H 'Referer: http://target/admin'    # fake where I came from
```

The difference between `-I` and `-i` matters: `-I` changes the **method** to `HEAD`, while `-i` keeps your request as it is and just prints the headers too. Some servers answer `HEAD` and `GET` differently.

## 8. The lab (no flag)

The page **loads the flag after it finishes loading**, using JavaScript in the background. It never shows up on screen, so View Source won't find it either.

1. Open DevTools (`F12`) and go to the **Network** tab **before** loading the page (or refresh with it open).
2. You'll see about 20 requests, mostly images. Look at the **Initiator** column: one request wasn't made by an `<img>` tag but by a **`fetch()` call in the page's JavaScript**. Its **Type** is plain text, not an image.
3. Click it to see the full URL, then open that URL (or check its **Response** tab) to read the flag.

This is the security angle of the Network tab from Part 2, made real: **data the page fetches but never shows is still sent to your browser.** Hidden API endpoints and "invisible" data are always visible to whoever is watching the traffic.

## Cheat sheet

```text
Categories (RFC 2616 model): general · entity · request · response · security (RFC 9110 groups by function)
Cache-Control: no-store for sensitive pages
Content-Length vs Transfer-Encoding disagreement = request smuggling
Host → virtual hosts, Host header injection · User-Agent/Referer = attacker-controlled text
Cookie / Authorization = your identity
Location from user input = open redirect
Set-Cookie: Secure · HttpOnly (stops XSS theft) · SameSite (stops CSRF)
Security headers: CSP · HSTS · nosniff · X-Frame-Options · CORS · Referrer-Policy (missing = finding)
curl -I (HEAD, headers only) · -i (headers + body) · -H · -A · -b
Network tab Initiator column shows what JavaScript fetched behind the scenes
```

*Web Requests: 4 of 8 sections done. Next: HTTP methods and status codes.*

— Tides
