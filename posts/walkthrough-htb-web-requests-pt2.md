Part 2 of HTB **Web Requests**, sections 2–3: **HTTPS**, then the anatomy of **HTTP requests and responses**, read through `curl -v` and the browser's DevTools. Lab answers are hidden.

## 1. Why HTTP isn't enough

Plain HTTP sends everything in **clear text**. Anyone between you and the server (on the same café Wi-Fi, a compromised router, your ISP) can run a **man-in-the-middle (MitM)** and read it.

The module shows a Wireshark capture of an HTTP login. You can see the TCP handshake (SYN, SYN-ACK, ACK, from the Networking module), then a `POST /login.php` packet, and inside it, readable as plain text:

```text
Form item: "username" = "admin"
Form item: "password" = "password"
```

Anyone capturing that traffic now has the credentials. This is the "plaintext protocols leak credentials" lesson from Linux Fundamentals, seen on the wire.

## 2. HTTPS

**HTTPS** is HTTP wrapped inside **TLS** encryption. The same capture over HTTPS shows only:

```text
Transport Layer Security
  TLSv1.2 Record Layer: Application Data Protocol: http-over-tls
  Encrypted Application Data: bfbb1a63857cc8fb4f78e3650ab13767…
```

The URL path, headers, cookies, form data and response are all unreadable. That's why HTTPS is now the default across the web and browsers increasingly warn about or block plain HTTP sites.

### How a connection gets upgraded

1. You visit `http://site.com` (port 80).
2. The server replies with a **`301 Moved Permanently`** redirect to `https://site.com` (port 443).
3. Client and server do a **TLS handshake**: they agree on a cipher, the server proves its identity with a **certificate**, and they derive shared keys (the Diffie-Hellman key exchange from the Networking module).
4. All further HTTP traffic travels inside that encrypted tunnel.

**Security angle:** step 1 is still plain HTTP. An attacker in the middle can intercept that first request and keep the victim on HTTP (an **SSL stripping / downgrade attack**). The defence is **HSTS** (`Strict-Transport-Security` header), which tells the browser to *always* use HTTPS for that site, even if you type `http://`.

### What HTTPS doesn't hide

HTTPS protects the **contents**, but some things still leak:

- **The domain name.** DNS lookups are usually unencrypted, and the hostname is sent in the TLS **SNI** field so the server knows which certificate to use.
- **Who's talking to whom.** IP addresses and ports, the timing and size of traffic.

So HTTPS means "nobody can read or change what you sent", not "nobody knows you visited".

### cURL and certificates

cURL handles HTTPS automatically. If a certificate is **invalid, expired or self-signed**, it refuses to connect, just like a browser warning, because that's exactly what a MitM looks like:

```text
curl: (60) SSL certificate problem: Invalid certificate chain
```

Lab and local test servers often have self-signed certificates, so `-k` skips the check:

```bash
curl -k https://www.inlanefreight.com
```

Use `-k` only on systems you know. On a real target network, a bad certificate is a warning sign, not an obstacle.

**Honest note:** the module says "SSL certificate" throughout. That's the common name, but **SSL is dead**: every version is broken and disabled. Modern HTTPS uses **TLS** (ideally 1.3). The certificates are really X.509 certificates used by TLS, and people just kept the old name.

## 3. The HTTP request

Every request has three parts: a **request line**, **headers**, and an optional **body**.

```http
GET /users/login.html HTTP/1.1
Host: inlanefreight.com
User-Agent: Mozilla/5.0 (Ubuntu; Linux x86_64;) Firefox/78.0
Accept: text/html,application/xhtml+xml,application/xml
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Connection: close
Cookie: PHPSESSID=c4ggt4jull9obt7aupa55o8vbf
Upgrade-Insecure-Requests: 1
Cache-Control: max-age=0

```

**Line 1, the request line**, has three fields separated by spaces:

| Field | Example | Meaning |
|---|---|---|
| **Method** | `GET` | The action to perform |
| **Path** | `/users/login.html` | The resource, plus any query string (`?id=1`) |
| **Version** | `HTTP/1.1` | The protocol version |

Then come **headers**, one `Name: value` per line. A **blank line** ends the headers, and an optional **body** follows (used by POST requests for form data or JSON, as in the login capture above).

Headers worth noticing already:

- **`Host`** says which site you want. One server can host many sites on one IP, so this is required in HTTP/1.1. (Changing it is a whole attack class later.)
- **`User-Agent`** says which client you are. It's just text, so it's trivially faked with `curl -A`.
- **`Cookie`** carries the session ID. Stealing that value is what the XSS in Web Apps Part 4 was all about.

## 4. The HTTP response

A response also has three parts: a **status line**, **headers**, and an optional **body**.

```http
HTTP/1.1 200 OK
Date: Mon, 13 Jul 2020 10:46:21 GMT
Server: Apache/X.Y.ZZ (Ubuntu)
Set-Cookie: PHPSESSID=m4u64rq1pfthrvvb12ai9voqqf; path=/
Content-Length: 964
Content-Type: text/html; charset=UTF-8

<html lang="en"><head>…
```

| Part | Example | Meaning |
|---|---|---|
| **Version** | `HTTP/1.1` | Protocol version |
| **Status code** | `200 OK` | Did it work? (Web Apps Part 6) |
| **Headers** | `Server`, `Set-Cookie`, `Content-Type`… | Information about the response |
| **Body** | HTML, JSON, images, files… | The actual content, after a blank line |

**Security angle:** response headers are free reconnaissance. `Server` can reveal the web server **and its exact version**, `X-Powered-By` can reveal PHP or ASP.NET versions, and `Set-Cookie` names give away the framework (`PHPSESSID` = PHP). That's step 1 of the public-vulnerability workflow from Web Apps Part 10.

### HTTP versions

The module uses **HTTP/1.1**, where everything is plain text you can read line by line. **HTTP/2** and **HTTP/3** send the same information in a **binary** format (and HTTP/3 runs over UDP using QUIC). The concepts of method, path, headers, status and body are identical, but you'll only see the readable text in tools that decode it for you.

## 5. Seeing it all with `curl -v`

`-v` prints the whole conversation. Each line starts with a symbol telling you who it's from:

| Prefix | Meaning |
|---|---|
| `*` | cURL's own notes (connecting, TLS info) |
| `>` | **What you sent**: the request line and headers |
| `<` | **What the server sent back**: the status line and headers |
| (none) | The response body |

```bash
curl inlanefreight.com -v
```

```text
*   Trying SERVER_IP:80...
* Connected to inlanefreight.com (SERVER_IP) port 80 (#0)
> GET / HTTP/1.1
> Host: inlanefreight.com
> User-Agent: curl/7.65.3
> Accept: */*
>
< HTTP/1.1 401 Unauthorized
< Server: Apache/X.Y.ZZ (Ubuntu)
< WWW-Authenticate: Basic realm="Restricted Content"
```

Notice cURL tells the server exactly what it is (`User-Agent: curl/…`). Some sites block that, which is one reason to know how to change it. For even more detail, `-vvv`.

## 6. Browser DevTools: the Network tab

Every browser has built-in **DevTools** (`F12` or `Ctrl + Shift + I`). For this module the important tab is **Network**:

1. Open DevTools and click **Network**.
2. Refresh the page.
3. Every request the page makes is listed: **status**, **method**, **domain**, **file**, type, size and timing.

Loading one page usually triggers many requests (HTML, CSS, JS, images, API calls), so use the **filter box** to search by name. Click any request to see its full **headers**, **cookies**, **request body** and **response**.

The most useful trick: **right-click a request → Copy → Copy as cURL**. You get the exact request as a cURL command, ready to edit and replay from the terminal. That's the bridge between the two tools in this module.

**Security angle:** the Network tab often reveals what the page itself hides: **hidden API endpoints**, internal parameters, and data the front end fetches but never displays. It's the browser equivalent of reading the source with `Ctrl + U`.

## 7. The lab (no answers)

1. **Which HTTP method is used when you intercept the request?** Spawn the target, then send a request with `curl -v`, or open the page with the DevTools Network tab open. In `curl -v`, it's the **first word** on the first `>` line. In DevTools, it's in the **Method** column.
2. **Which Apache version is running?** Send a request to the target and read the **response headers** (the `<` lines in `curl -v`, or `curl -I`). One header names the web server and its version. Submit just the `X.Y.ZZ` part.

Question 2 is the "find the version" step from Web Apps Part 10 in practice. With that version, the next move on a real test would be `searchsploit apache` followed by the version number.

## Cheat sheet

```text
HTTP = cleartext (Wireshark reads passwords) · HTTPS = HTTP inside TLS
http → 301 → https → TLS handshake (certificate + key exchange) → encrypted traffic
SSL stripping beats the first http request · HSTS stops it
HTTPS hides contents, not the domain (DNS, SNI) or who's talking
curl -k = skip certificate check (lab/test only) · "SSL" really means TLS today
Request:  METHOD /path HTTP/1.1 · headers · blank line · optional body
Response: HTTP/1.1 CODE TEXT · headers · blank line · body
curl -v:  * cURL notes · > sent · < received
DevTools: F12 → Network → refresh → click request · right-click → Copy as cURL
Response headers (Server, X-Powered-By, Set-Cookie) = free fingerprinting
```

*Web Requests: 3 of 8 sections done. Next: HTTP headers in depth.*

— Tides
