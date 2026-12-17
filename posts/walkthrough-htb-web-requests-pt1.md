New module: HTB Academy's **Web Requests** (8 sections). It's the one Intro to Web Applications recommended next, because almost every lab so far has been "send a request, read the response". Now I'm learning to do that properly, starting with section 1: **HTTP, URLs and cURL**. The flag is hidden.

## 1. What HTTP is

**HTTP (HyperText Transfer Protocol)** is the application-layer protocol (OSI Layer 7, from the Networking module) that the web runs on. "Hypertext" just means text that contains **links** to other resources.

It's a simple conversation between two sides:

1. The **client** (a browser, cURL, a mobile app) sends a **request** for a resource.
2. The **server** processes it and sends back a **response**.

HTTP's default port is **80** (HTTPS uses **443**), but a server can listen on any port. That's why HTB targets always come as `IP:PORT`.

When you type a **Fully Qualified Domain Name (FQDN)** like `www.hackthebox.com` into a browser, it's sent as part of a **URL**.

## 2. Anatomy of a URL

The module's example packs every part into one URL:

```text
http://admin:password@inlanefreight.com:80/dashboard.php?login=true#status
```

| Part | Example | What it does |
|---|---|---|
| **Scheme** | `http://` | The protocol to use (`http`, `https`, `ftp`…), ended by `://` |
| **User info** | `admin:password@` | Optional credentials, ended by `@` |
| **Host** | `inlanefreight.com` | The server: a domain name or an IP address |
| **Port** | `:80` | Which port to connect to. Defaults to 80 for `http`, 443 for `https` |
| **Path** | `/dashboard.php` | The resource (file or folder) on the server. Defaults to `/` |
| **Query string** | `?login=true` | Parameters for the page, starting with `?`, joined with `&` |
| **Fragment** | `#status` | A section **within** the page, handled by the browser |

Only the **scheme** and **host** are required. Everything else is optional.

**Security angles:**

- The **query string** is where GET parameters live (Part 8 of Web Apps). Every `?id=`, `?search=` and `?file=` is something to test.
- The **fragment is never sent to the server.** The browser keeps it. That's why DOM-based XSS that reads `location.hash` can be invisible in server logs.
- **Credentials in a URL** end up in browser history, logs and `Referer` headers. Modern browsers warn about them or strip them, and they're a red flag if you find them in a page source.

## 3. What happens when you load a page

1. **DNS lookup.** The browser needs an IP address, not a name. It checks the local **`/etc/hosts`** file first, then asks a **DNS server** to resolve the domain.
2. **The request.** With the IP in hand, the browser connects (port 80 by default) and sends a request, e.g. `GET /`.
3. **The response.** The server finds the resource (often `index.html` for `/`) and replies with a **status code** (`200 OK`, Part 6 of Web Apps) and the content.
4. **Rendering.** The browser draws the HTML.

**Why `/etc/hosts` matters:** HTB labs often rely on a hostname that no public DNS server knows. Adding a line to `/etc/hosts` points the name at the target's IP yourself:

```bash
echo "10.129.12.34  academy.htb" | sudo tee -a /etc/hosts
```

That's also why attackers love editing a victim's hosts file: whatever's in it wins over DNS.

## 4. cURL: the browser without the browser

**cURL** ("client URL") is a command-line tool for sending requests. It supports HTTP and many other protocols, which makes it perfect for **scripting and automation**. Alongside the browser, it's one of the two main tools for this module.

The module's first example uses `http://info.cern.ch/`, the **first website ever made**: built by Tim Berners-Lee at CERN in 1990 and opened to the public in 1991. A restored copy is still online over plain HTTP.

```bash
curl http://info.cern.ch/
```

Unlike a browser, cURL doesn't render anything. It prints the **raw HTML**, which is exactly what you want when testing.

### The flags I'll use constantly

| Flag | What it does |
|---|---|
| `-O` | Save the response to a file named after the remote file |
| `-o <name>` | Save it under a name you choose |
| `-s` | Silent: hide the progress bar and errors |
| `-v` | Verbose: show the full request **and** response, headers included |
| `-i` | Include the response headers in the output |
| `-I` | Headers only (sends a `HEAD` request) |
| `-L` | Follow redirects |
| `-h` | Help (and `man curl` for everything) |

```bash
curl -O http://inlanefreight.com/index.html     # saves index.html
curl -s -O http://inlanefreight.com/index.html  # same, but quiet
curl -v http://info.cern.ch/                    # see the whole conversation
```

`-v` is the one to remember. It shows you everything the browser normally hides, which is exactly what web testing is about.

## 5. The lab (no flag)

Spawn the target, then use cURL **from the Pwnbox** to request `/download.php` on the `IP:PORT` you're given. You can just print the response, or add `-O` to save it as a file. The flag is in what comes back.

One small thing I noticed when I did it: the flag printed with **no newline** after it, so my shell prompt was glued to the end of it. That's normal for cURL. It shows the server's response exactly as sent. Adding `; echo` after the command keeps the output tidy.

## Cheat sheet

```text
HTTP = request/response, Layer 7 · port 80 (HTTPS 443) · any port possible
URL: scheme://user:pass@host:port/path?query#fragment  (only scheme + host required)
Fragment never reaches the server · creds in URLs leak into logs/history
Page load: /etc/hosts → DNS → connect → request → status + content → render
/etc/hosts beats DNS (labs use it, attackers abuse it)
curl <url>        raw response
curl -O / -o f    save to file
curl -s           silent        curl -v   full request + response
curl -i / -I      with headers / headers only     curl -L   follow redirects
```

*Web Requests: 1 of 8 sections done. Next: HTTPS.*

— Tides
