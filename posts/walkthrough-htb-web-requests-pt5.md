Part 5 of HTB **Web Requests**, section 6: **GET**. This one puts the last four parts together: watching what a page really sends, logging in with **HTTP Basic Auth**, understanding the **Authorization** header, and replaying a browser request with cURL. The flag (and the lab's credentials) are hidden.

## 1. GET: what a page really does

Every time you visit a URL, the browser sends a **GET** request. Then the page usually fires off **more requests** on its own: CSS, JavaScript, fonts, images, and calls to the back end when you click or type.

The module's exercise is a good habit: **open the Network tab on any website and watch** what it does as you use it. It's how you learn how an app talks to its back end, and it's the first step of any web assessment or bug bounty.

## 2. HTTP Basic Auth

Most sites log you in with a **form** that POSTs your username and password to the app's code. **Basic Auth** is different: the **web server itself** (Apache, NGINX) protects a page or folder, before the app is even involved. The browser shows its own grey login pop-up.

Hitting a protected page without credentials:

```bash
curl -i http://<SERVER_IP>:<PORT>/
```

```http
HTTP/1.1 401 Authorization Required
WWW-Authenticate: Basic realm="Access denied"
Content-Length: 13

Access denied
```

Two clues from Part 4: the **`401`** status (log in first) and the **`WWW-Authenticate: Basic`** header (this is how).

### Three ways to send the credentials with cURL

```bash
curl -u user:pass http://<SERVER_IP>:<PORT>/                    # 1. the -u flag
curl http://user:pass@<SERVER_IP>:<PORT>/                       # 2. inside the URL (Part 1)
curl -H 'Authorization: Basic dXNlcjpwYXNz' http://<SERVER_IP>:<PORT>/   # 3. the header itself
```

All three end up sending the same thing, which `-v` reveals.

## 3. The Authorization header

With `-v`, the request shows what cURL actually sent:

```text
* Server auth using Basic with user 'user'
> GET / HTTP/1.1
> Authorization: Basic dXNlcjpwYXNz
```

That value is just **`username:password` in Base64**. Base64 is an **encoding**, not encryption: anyone can reverse it in one command. Using my own example:

```bash
echo -n 'tides:hunter2' | base64      # → dGlkZXM6aHVudGVyMg==
echo 'dGlkZXM6aHVudGVyMg==' | base64 -d   # → tides:hunter2
```

That's why Basic Auth **must** run over HTTPS. Over plain HTTP, anyone sniffing the traffic (Part 2's Wireshark capture) gets the password straight from that header.

Since the header **is** the credential, you can skip the username and password entirely and send it with `-H`. Whoever holds that value is logged in, exactly like a stolen cookie.

### Basic vs Bearer

| Type | Looks like | What it is |
|---|---|---|
| `Basic` | `Authorization: Basic dXNlcjpwYXNz` | `user:pass` in Base64, sent on every request |
| `Bearer` | `Authorization: Bearer eyJhbGciOi…` | A **token** (often a JWT) the server gave you after logging in |

Most modern apps don't use Basic Auth. They use a login form (POST), then keep you logged in with a **cookie** or a **Bearer token**.

**Honest note:** the module calls a JWT a "longer **encrypted** token". A standard JWT is **signed, not encrypted**: it's three Base64URL parts (header, payload, signature) that anyone can decode and read. The signature only stops people from **changing** it without the server noticing. Never put secrets in a JWT payload, and on a test, always decode the ones you find. (Encrypted JWTs do exist, called JWE, but they're rare.)

### Security angles

- **Default credentials.** Basic Auth often protects admin panels, routers, Tomcat managers and staging sites, and they're often left on defaults like `admin:password`. Always try the obvious ones.
- **Brute force.** Basic Auth usually has **no lockout and no CAPTCHA**, so tools like Hydra can try thousands of passwords quickly.
- **Credentials in URLs** (`user:pass@host`) leak into history, logs and `Referer` headers (Part 1). Modern browsers increasingly warn about or block them.

## 4. GET parameters, and "Copy as cURL"

Once logged in, the exercise page has a **city search box**. Typing triggers a background request with the search in the **query string** (Part 1):

```text
GET /search.php?search=le
```

Because GET puts everything in the URL, you can recreate the request in cURL just by using the same URL. But the easiest way is the trick from Part 2: in the Network tab, **right-click the request → Copy → Copy as cURL**. You get a command with every header included, **including the `Authorization` header**, ready to paste into the terminal:

```bash
curl 'http://<SERVER_IP>:<PORT>/search.php?search=le' -H 'Authorization: Basic <value>'
```

```text
Leeds (UK)
Leicester (UK)
```

Same request, same response, no browser needed. From here you can edit the parameter and replay it as many times as you like, which is exactly how testing for injection works.

## 5. The lab (no flag)

The search box looks **broken**: it returns wrong results, so typing what you want in the page doesn't work.

1. Log in with the credentials the question gives you.
2. Open DevTools → **Network**, then type something into the search box.
3. Find the background request (the `fetch` call to the search page) and note **the exact URL and parameter** it sends.
4. Recreate that request in cURL with your own search term, as the question asks. Remember the page is protected, so your cURL request needs the credentials too (`-u`, or the `Authorization` header from **Copy as cURL**).

**The lesson:** the front end is just one way of talking to the back end. If the interface is broken, limited or filtered, **skip it and talk to the server directly**. The back end answered my cURL request that the page itself couldn't make. That's Web Apps Part 2's "client-side checks don't count" idea, from the other direction.

## Cheat sheet

```text
Network tab while browsing = see every request an app makes
Basic Auth: 401 + WWW-Authenticate: Basic → web server login, not the app
curl -u user:pass URL · curl http://user:pass@host/ · curl -H 'Authorization: Basic …'
Basic value = base64(user:pass) → encoding, not encryption → HTTPS only
echo -n 'u:p' | base64 · echo 'BASE64' | base64 -d
Bearer = token (JWT = signed, readable, not encrypted)
Basic Auth targets: default creds, no lockout → brute force
GET params live in the URL · DevTools → right-click → Copy as cURL → replay and edit
Broken front end? Send the request to the back end yourself.
```

*Web Requests: 6 of 8 sections done. Next: POST.*

— Tides
