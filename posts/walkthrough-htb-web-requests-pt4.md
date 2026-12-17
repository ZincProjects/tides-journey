Part 4 of HTB **Web Requests**, section 5: **HTTP Methods and Codes**. The **method** is the first word of every request (what you want to do), and the **status code** is the first number of every response (what happened). This section has no lab questions.

## 1. Where to see them

- **`curl -v`:** the first `>` line starts with the method (`GET / HTTP/1.1`), and the first `<` line holds the status code (`HTTP/1.1 200 OK`).
- **DevTools → Network:** the **Method** and **Status** columns (Part 2).

## 2. Request methods

| Method | What it does | Security angle |
|---|---|---|
| `GET` | Fetch a resource. Extra data goes in the URL's query string (`?param=value`) | Parameters end up in logs, history and `Referer` headers (Part 1) |
| `POST` | Send data in the **request body**: forms, logins, file uploads, any binary data | Hidden from the URL, but not from Burp or DevTools |
| `HEAD` | Same as GET, but only returns the **headers**, no body | Quick fingerprinting (`curl -I`) without downloading the page |
| `PUT` | Upload a resource to a specific URL | If allowed without checks, I can upload my own file, like a web shell (Web Apps Part 9) |
| `DELETE` | Remove a resource | If not protected, I can delete files and take the site down |
| `OPTIONS` | Ask the server which methods it accepts | Recon: tells me if `PUT` or `DELETE` are turned on |
| `PATCH` | Partly update a resource | Same access-control questions as PUT |

```bash
curl -X OPTIONS http://target/ -i       # which methods are allowed? (look at the Allow header)
curl -X DELETE http://target/api/users/2 # try a method directly with -X
```

Whether a method actually works depends on how the server and app are configured. REST APIs (Web Apps Part 8) use them heavily: `GET` reads, `POST` creates, `PUT`/`PATCH` update and `DELETE` removes.

### Safe and idempotent

Two words from the HTTP spec that are worth knowing:

- **Safe** methods (`GET`, `HEAD`, `OPTIONS`) should only **read**, never change anything on the server.
- **Idempotent** methods (`GET`, `PUT`, `DELETE`…) give the same result whether you send them once or ten times. `POST` isn't, which is why browsers warn before re-submitting a form.

**Security angle:** apps that change data on a `GET` request (like `/delete?id=5`) break the "safe" rule, and that makes CSRF trivial: one `<img src="/delete?id=5">` on any page triggers it (Web Apps Part 5).

### Method tampering

Access controls are sometimes written for **one method only**. If the server blocks `GET /admin` but forgets that `POST /admin` or `HEAD /admin` reach the same code, switching the method with `-X` walks straight past the check. When something returns `403`, trying another method is one of the first things to test.

**Honest note:** the module says `PUT` "creates new resources". More precisely, `PUT` **creates or replaces** the resource at the exact URL you give it. `POST` is the usual way to create something new when the server picks the URL. And `HEAD` isn't mainly for "checking the length": it's the general way to fetch only the headers.

## 3. Status codes

The first digit gives the class (also covered in Web Apps Part 6):

| Class | Meaning |
|---|---|
| `1xx` | Information, doesn't affect the request |
| `2xx` | Success |
| `3xx` | Redirect |
| `4xx` | **Client** error: something wrong with the request |
| `5xx` | **Server** error: something broke on the server |

The ones you'll see most:

| Code | Meaning | What it tells a tester |
|---|---|---|
| `200 OK` | It worked, and the body has the resource | Normal page |
| `302 Found` | Redirect, e.g. to the dashboard after logging in | A `302` instead of the usual `200` can mean a login **worked** |
| `400 Bad Request` | Malformed request (missing line endings, bad syntax) | My crafted request broke the format |
| `401 Unauthorized` | Log in first | The page exists and needs credentials |
| `403 Forbidden` | You're not allowed, **or** the server spotted malicious-looking input | Something's here, or a WAF just blocked my payload |
| `404 Not Found` | No such resource | Dead end (or the server is hiding a 403 as a 404) |
| `405 Method Not Allowed` | Wrong method for this resource | The resource exists, so try another method |
| `500 Internal Server Error` | The server failed to handle the request | My input broke something, a hint it reaches code or a database unsafely |

That `403` row is worth remembering: the same code can mean "access denied" or "**your payload was blocked**". If a normal request returns `200` and your test payload returns `403`, a filter or WAF is probably in the way, and you've learned what it doesn't like.

The full list is on [MDN's status code reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status), and cloud providers (Cloudflare, AWS) add their own codes in the `5xx` range.

## Cheat sheet

```text
Method = first word of the request · status = first number of the response
GET read (query string) · POST send (body) · HEAD headers only · PUT upload/replace
DELETE remove · OPTIONS list allowed methods · PATCH partial update
curl -X METHOD url · curl -X OPTIONS -i url → Allow header
Safe: GET/HEAD/OPTIONS shouldn't change data · state change on GET = easy CSRF
Method tampering: blocked on GET? try POST/HEAD/PUT
200 ok · 302 redirect (login worked?) · 400 bad format · 401 log in · 403 denied or WAF
404 missing · 405 try another method · 500 my input broke something
```

*Web Requests: 5 of 8 sections done. Next: GET in practice.*

— Tides
