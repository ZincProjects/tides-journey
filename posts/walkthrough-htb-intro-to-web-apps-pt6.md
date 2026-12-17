Part 6 of HTB **Introduction to Web Applications**, section 12: **Web Servers**. This is where every request I've been talking about actually lands. The lab answer is hidden.

## 1. What a web server does

A **web server** is an application running on the back-end server (Part 5). It:

1. **receives** HTTP requests from browsers,
2. **routes** each one to the right page or piece of the app,
3. **responds** with the content and a **status code**.

It usually listens on **TCP port 80** (HTTP) or **443** (HTTPS), the same ports from the Networking module's port table. Labs often use other ports, like the `IP:PORT` targets from Intro to Academy.

## 2. The workflow and HTTP status codes

Every response carries a three-digit **status code**. The first digit tells you the category:

| Range | Meaning | Common examples |
|---|---|---|
| **1xx** | Informational | `100 Continue` |
| **2xx** | Success | `200 OK`, `204 No Content` |
| **3xx** | Redirect | `301 Moved Permanently`, `302 Found` |
| **4xx** | **Client** error (your request was wrong) | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed` |
| **5xx** | **Server** error (the server broke) | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

The easy way to remember it: **4xx = you messed up, 5xx = they messed up.**

### Reading codes like a tester

Status codes are information. Small differences tell you a lot:

- **`403` vs `404`:** a 404 means "nothing here". A 403 means "something is here, but you're not allowed". During directory brute-forcing (the `dirb` from Day 1), a 403 on `/admin` is a find, not a dead end.
- **`401` vs `403`:** 401 means "log in first". 403 means "even logged in, you can't".
- **`302` after login:** a redirect is often how you know a login *worked*, even if the page looks the same.
- **`500`:** I broke something on the server. If my input caused it (say, a single `'`), that's a hint the input reaches a database or code unsafely, like the SQL injection from Part 1.

### Seeing it yourself with cURL

```bash
curl -I https://academy.hackthebox.com     # -I = headers only, shows the status line
curl -s -o /dev/null -w "%{http_code}\n" http://<target>/admin   # just the code
```

The headers also often show a **`Server:`** line (like `Server: nginx` or `Server: Apache/2.4.29 (Ubuntu)`), which ties straight into stack fingerprinting from Part 5.

## 3. The big three web servers

### Apache (`httpd`)

- One of the oldest and most widely used, **open-source**, and runs on Linux, Windows and macOS.
- Usually paired with **PHP** (the "A" in LAMP), but also supports .NET, Python, Perl and even **Bash** through **CGI**.
- Extended with **modules**. To serve PHP, you install PHP on the server and enable Apache's PHP module (`mod_php`). Others include `mod_ssl` and `mod_rewrite` from Linux Fundamentals.
- Well documented, well supported, and used by big companies.

**Security angle:** CGI is a famous example of why "supports Bash" is scary. **Shellshock** (CVE-2014-6271) let attackers run commands on servers by putting a crafted string in an HTTP header, because Apache passed headers to Bash scripts through CGI. Old Apache versions and enabled-but-unused modules are classic findings.

### NGINX

- Built to handle **many concurrent requests** with low memory and CPU, using an **asynchronous** (event-driven) design instead of one thread per connection.
- Very popular with high-traffic sites, and also free and open-source.
- Often used as a **reverse proxy** or load balancer in front of other servers, which connects back to the proxy section of the Networking module.

### IIS (Internet Information Services)

- **Microsoft's** web server, so it runs on **Windows Server** and is the "I" in the WINS stack.
- Usually hosts **.NET** apps, but can also run PHP or serve FTP.
- Integrates tightly with **Active Directory**, so it can use **Windows authentication**. That's convenient for companies and interesting for attackers.

**Security angle:** IIS has its own classic issues, like **short-name (`~1`) enumeration**, where old 8.3 filename support leaks the start of hidden file and folder names.

### Others worth knowing

- **Apache Tomcat:** for Java apps. Its manager page with default or weak credentials is a well-known way to upload a malicious app and get code execution.
- **Node.js:** JavaScript running as the web server itself (the MEAN/MERN stacks).

### Honest note: market share

The module says Apache hosts over 40% of websites and NGINX about 30%. Those figures are dated and depend on who's counting. Surveys like **W3Techs** and **Netcraft** have shown **NGINX overtaking Apache** in recent years, with **Cloudflare's** server also taking a large share. The lesson still holds: Apache, NGINX and IIS are the three you'll meet most. Just don't quote one survey's numbers as fact.

Also, Apache isn't "pre-installed" on most Linux distributions. It's one command away in the package manager (`apt install apache2`), but a fresh Ubuntu install doesn't run it.

## 4. The lab question (no answer)

- **What does HTTP status code 201 stand for?** It's in the 2xx family, so it's a kind of success. Think about what the server would say after a request that **makes something new** (like registering an account or uploading a file). The [MDN list of status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) has every code with its name.

## Cheat sheet

```text
Web server = receives HTTP requests, routes them, responds with content + status code
Ports: 80 (HTTP) · 443 (HTTPS) · labs often use others
1xx info · 2xx success · 3xx redirect · 4xx client error · 5xx server error
403 = exists but forbidden (a find!) · 404 = not there · 401 = log in first · 500 = I broke it
curl -I <url> → status line + headers (Server: …)
Apache (httpd): PHP, modules, CGI (Shellshock) · NGINX: async, reverse proxy · IIS: Windows, .NET, AD auth
Also: Tomcat (Java, manager page) · Node.js
```

*Introduction to Web Applications: about 71% done. Next: databases.*

— Tides
