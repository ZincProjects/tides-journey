Part 6 of HTB **Web Requests**, section 7: **POST**. GET puts parameters in the URL. POST puts them in the **request body**. This section covers logging in through a form, keeping the **session cookie**, and sending **JSON** straight to an API with cURL and the browser console. The flag, the lab's credentials and my session IDs are all hidden.

## 1. Why POST

| | GET | POST |
|---|---|---|
| Where data goes | URL query string | Request body |
| Ends up in logs/history | Yes, the whole URL | Usually not, the body isn't logged by default |
| Encoding | Everything URL-safe | Body can carry raw binary (files) |
| Size | URLs should stay under ~2,000 characters | Large amounts, like file uploads |

**Honest note:** the module lists "lack of logging" as a **benefit** of POST. For privacy it is: passwords in a body don't end up in server logs the way `?password=` would. But for **defenders** it's a blind spot, because a malicious payload sent by POST leaves far less trace in access logs than the same payload in a URL. Same fact, two sides.

## 2. Login forms

A normal login form POSTs the username and password in the body:

```http
POST / HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=user&password=pass
```

`application/x-www-form-urlencoded` is the default for HTML forms: `name=value` pairs joined by `&`, the same format as a query string, just in the body.

With cURL, `-d` sends that body:

```bash
curl -X POST -d 'username=user&password=pass' http://<SERVER_IP>:<PORT>/
```

A small thing my own terminal pointed out: cURL printed *"Note: Unnecessary use of -X or --request, POST is already inferred."* Using `-d` **already makes it a POST** and sets the `Content-Type` to form-urlencoded, so `-X POST` is optional here. You need `-X` for other methods, or for a POST without a body.

## 3. The session cookie

After a successful login, the server sends a cookie so you don't have to log in again on every request:

```bash
curl -d 'username=user&password=pass' http://<SERVER_IP>:<PORT>/ -i
```

```http
HTTP/1.1 200 OK
Set-Cookie: PHPSESSID=<session-id>; path=/
```

That `PHPSESSID` value **is** your login now. Sending it back is enough to be authenticated, with no password needed:

```bash
curl -b 'PHPSESSID=<session-id>' http://<SERVER_IP>:<PORT>/
curl -H 'Cookie: PHPSESSID=<session-id>' http://<SERVER_IP>:<PORT>/   # same thing as a header
```

In the browser, the same cookie is under **DevTools → Storage → Cookies** (Firefox) or **Application → Cookies** (Chrome). You can view it, change it, or swap in someone else's.

**Security angles:**

- **Session hijacking:** whoever has the cookie is you. That's what the XSS cookie theft in Web Apps Part 4 was after. Replace your cookie with a stolen one in DevTools, refresh, and you're logged in as them.
- **Check the cookie's flags.** In the lab, the Storage tab showed the session cookie with **`HttpOnly: false`**, **`Secure: false`** and **`SameSite: None`**. Using Part 3's table, that means JavaScript can read it (XSS can steal it), it travels over plain HTTP (sniffable), and it's attached to cross-site requests (CSRF risk). On a real test, that's three findings from one row.
- **Session fixation:** if the session ID doesn't change after login, an attacker who planted an ID before you logged in can use it after. A good app issues a fresh cookie on login.

## 4. JSON requests

After logging in, the city search sends a POST to `search.php` with a **JSON** body:

```json
{"search":"london"}
```

Right-click the request in the Network tab → **Copy → Copy Request Headers** to see why the server understands it:

```http
POST /search.php HTTP/1.1
Content-Type: application/json
Cookie: PHPSESSID=<session-id>
```

Two headers matter: **`Content-Type: application/json`** (so the server parses the body as JSON) and the **`Cookie`** (so it knows you're logged in). To replay it with cURL:

```bash
curl -X POST -d '{"search":"london"}' \
     -b 'PHPSESSID=<session-id>' \
     -H 'Content-Type: application/json' \
     http://<SERVER_IP>:<PORT>/search.php
```

```json
["London (UK)"]
```

No login page, no front end, just the API. That's the fastest way to test an app: find the endpoint, then talk to it directly.

The module's exercise is to try it **without** the cookie or the `Content-Type` header and see what changes. Without the cookie, you're not logged in. Without `Content-Type: application/json`, cURL's `-d` sends `application/x-www-form-urlencoded`, and the server may not parse the JSON at all.

### Copy as Fetch

DevTools can also give you the request as JavaScript: right-click → **Copy → Copy as Fetch**, paste it into the **Console** tab, edit the body and run it. The browser sends it with your cookies automatically (`"credentials": "include"`). It's handy when you're already in the browser and want to tweak and resend quickly.

## 5. The lab (no flag)

1. **Log in** with the credentials the question gives you, using a POST with `-d` (add `-i` or `-v` to see the response headers).
2. **Grab the session cookie** from the `Set-Cookie` header (or from DevTools → Storage).
3. **Send a JSON POST** to `/search.php` searching for the word the question asks for, with the cookie (`-b`) **and** `Content-Type: application/json` (`-H`).

If you get nothing back, check the two headers first. Missing either one is the usual reason.

## Cheat sheet

```text
POST = data in the body · not in URLs/logs (privacy for users, blind spot for defenders)
Form body: application/x-www-form-urlencoded → user=a&pass=b
curl -d 'a=1&b=2' URL       (-d already means POST)
Set-Cookie: PHPSESSID=… → your session · whoever has it is you
curl -b 'NAME=value' URL  =  curl -H 'Cookie: NAME=value' URL
DevTools → Storage/Application → Cookies (view, edit, swap)
Check cookie flags: HttpOnly · Secure · SameSite
JSON API: -d '{"k":"v"}' -H 'Content-Type: application/json' -b 'session'
DevTools: Copy Request Headers · Copy as cURL · Copy as Fetch → Console
```

*Web Requests: 7 of 8 sections done. Last one: CRUD API.*

— Tides
