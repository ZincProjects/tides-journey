Part 8 of HTB **Introduction to Web Applications**, section 14: **Development Frameworks & APIs**. This is how the front end (Parts 1–5) and the back end (Parts 5–7) actually talk to each other. The lab answer is hidden.

## 1. Web development frameworks

Modern web apps are too big to write from scratch, and most of them need the same features: registration, login, sessions, database access, forms. **Frameworks** give developers those pieces ready-made, so they can build the rest on top.

| Framework | Language | Known users (per the module) |
|---|---|---|
| **Laravel** | PHP | Popular with startups and smaller companies |
| **Express** | Node.js | PayPal, Yahoo, Uber, IBM, MySpace |
| **Django** | Python | Google, YouTube, Instagram, Mozilla, Pinterest |
| **Rails** | Ruby | GitHub, Hulu, Twitch, Airbnb, and Twitter in its early years |

Big sites usually mix several frameworks and web servers, not just one.

**Security angle:** frameworks make apps safer by default (Django and Rails escape HTML output and include CSRF protection), but they come with their own classic mistakes:

- **Debug mode left on in production.** Django's `DEBUG = True` or Laravel's `APP_DEBUG=true` turns an error into a detailed page showing code, settings and sometimes secrets.
- **Leaked secret keys.** Rails and Laravel sign cookies with a secret key. If it leaks (say, in a public GitHub repo), attackers can forge sessions.
- **Mass assignment.** A framework that copies every submitted form field into the user object lets an attacker add `role=admin` to the request. It's the `roleid` trick from Part 1.
- **Known framework CVEs.** Fingerprint the framework (cookie names like `laravel_session` or `csrftoken`, error pages, Wappalyzer) and check its version.

## 2. APIs: how the front end asks the back end for things

An **API (Application Programming Interface)** is the agreed way for one piece of software to ask another to do something. In a web app, the front end sends the back end a **request** ("search for apples", "give me user 1"), the back end does the work, and it sends a **response** the front end renders.

There are three common ways to pass that input.

### Query parameters: GET and POST

**GET** puts the parameters **in the URL**, after a `?`:

```http
GET /search.php?item=apples HTTP/1.1
Host: example.com
```

**POST** puts them **in the body** at the bottom of the request:

```http
POST /search.php HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

item=apples
```

Several parameters are joined with `&`, like `?item=apples&sort=price`.

| | GET | POST |
|---|---|---|
| Where the data goes | URL | Request body |
| Visible in | Address bar, browser history, server logs, `Referer` headers | Only the request itself |
| Typical use | Fetching data (search, filters, page IDs) | Sending data (logins, forms, uploads) |

**Security angle:** never send passwords or tokens by GET, because URLs end up in logs and history. And remember **POST is not more secure against attackers**. It's just less visible. I can edit a POST body in Burp as easily as a URL.

### SOAP

**SOAP** sends requests and responses as **XML** wrapped in an envelope:

```xml
<?xml version="1.0"?>
<soap:Envelope xmlns:soap="http://www.example.com/soap/soap/"
  soap:encodingStyle="http://www.w3.org/soap/soap-encoding">
  <soap:Header></soap:Header>
  <soap:Body>
    <soap:Fault></soap:Fault>
  </soap:Body>
</soap:Envelope>
```

It's strict and verbose, which makes it good for complex, structured data like whole objects. You mostly see it in older enterprise, banking and government systems. Its interfaces are often described in a **WSDL** file, which lists every available operation.

**Security angle:** anything that parses XML can be vulnerable to **XXE (XML External Entity)** injection, where a crafted XML document makes the server read local files or make requests. And a public WSDL file hands an attacker a menu of everything the API can do.

### REST

**REST** puts the input in the **URL path** and uses the **HTTP method** to say what to do. Responses are usually **JSON**:

```http
GET /category/posts/          → list posts
GET /search/users/1           → user with ID 1
```

```json
{
  "100001": { "date": "01-01-2021", "content": "Welcome to this web application." },
  "100002": { "date": "02-01-2021", "content": "This is the first post on this web app." }
}
```

REST splits an app into **small, single-purpose endpoints** (search, sort, filter), which is what makes it modular and easy to scale. It's what most modern apps and mobile apps use. Other response formats include XML, `x-www-form-urlencoded` and raw data.

The HTTP methods map to actions:

| Method | Action |
|---|---|
| `GET` | Read |
| `POST` | Create |
| `PUT` / `PATCH` | Update |
| `DELETE` | Delete |

**Security angle:** REST APIs make **IDOR** (Part 1) very easy to try. If `/api/users/1` returns user 1, what does `/api/users/2` return? Does the server check that *I'm* allowed to see it? This is called **BOLA (Broken Object Level Authorization)** and it tops the **OWASP API Security Top 10**. Also try other methods on the same endpoint. An API that blocks `GET` but allows `DELETE` without checks is a real finding.

### Honest notes

- **SOAP stands for "Simple Object Access Protocol"**, not "Simple Objects Access" as the module writes it. (Since version 1.2 it's officially just "SOAP".)
- **The module calls SOAP good for "stateful" objects.** That's misleading. SOAP can carry complex objects, but like REST it normally runs over **stateless** HTTP. State lives in sessions or tokens, not in the protocol.
- **REST isn't really "data through the URL path".** REST is a set of design principles: resources identified by URLs, **standard HTTP methods** as the verbs, stateless requests. Putting the ID in the path is one result of that design, not the definition. Data is also sent in request bodies, like a JSON `POST`.

## 3. The lab (no answer)

The target has an `index.php` page that takes an `id` **GET parameter**. The question gives you a starting URL with `id=0`.

- Open the target's `IP:PORT/index.php?id=0` in the Pwnbox's Firefox and see what comes back.
- Change the **value** of the `id` parameter to the user number the question asks about, then reload.
- The page shows that user's name. That's your answer.

Notice what you just did: you changed one number in a URL and read another user's data, with no login check at all. That's **IDOR** in its simplest form, the same flaw from Part 1, found in under a minute.

## Cheat sheet

```text
Frameworks: Laravel (PHP) · Express (Node.js) · Django (Python) · Rails (Ruby)
Framework bugs: debug mode on · leaked secret key · mass assignment · old versions
API = how the front end asks the back end for things
GET ?a=1&b=2 (URL, logged) · POST body (hidden, not safer)
SOAP = XML envelope, WSDL describes it, watch for XXE
REST = URL path + HTTP method, JSON responses
GET read · POST create · PUT/PATCH update · DELETE delete
Change the ID: /users/1 → /users/2 = IDOR / BOLA (OWASP API #1)
```

*Introduction to Web Applications: about 82% done. Next: common web vulnerabilities.*

— Tides
