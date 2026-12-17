Part 7 of HTB **Web Requests**, section 8 of 8: **CRUD API**. The City Search app from the last two parts also has an **API**, and this section uses every method from Part 4 to read, create, update and delete its data directly. **Web Requests is complete.** The flag is hidden.

## 1. APIs that talk to a database

Many APIs map straight onto database tables. The URL says **which table and which row**, and the **HTTP method** says what to do with it:

```text
http://<SERVER_IP>:<PORT>/api.php/city/london
                          └──┬──┘ └┬─┘ └─┬──┘
                          endpoint table  row
```

This is the REST style from Web Apps Part 8: the target goes in the path, the action is the method.

## 2. CRUD

Almost every API does four things to its data:

| Operation | HTTP method | What it does |
|---|---|---|
| **C**reate | `POST` | Add a new entry |
| **R**ead | `GET` | Fetch an entry |
| **U**pdate | `PUT` (or `PATCH`) | Change an existing entry |
| **D**elete | `DELETE` | Remove an entry |

## 3. Read

```bash
curl http://<SERVER_IP>:<PORT>/api.php/city/london
```

```json
[{"city_name":"London","country_name":"(UK)"}]
```

The raw JSON is on one line. Piping it into **`jq`** formats it nicely, and `-s` hides cURL's progress output:

```bash
curl -s http://<SERVER_IP>:<PORT>/api.php/city/london | jq
```

```json
[
  {
    "city_name": "London",
    "country_name": "(UK)"
  }
]
```

`jq` can do much more than pretty-print. For example, `jq '.[].city_name'` pulls out just the names, which is useful when an API returns hundreds of entries.

## 4. Create

POST the new entry as JSON, with the JSON `Content-Type` from Part 6:

```bash
curl -X POST http://<SERVER_IP>:<PORT>/api.php/city/ \
     -d '{"city_name":"HTB_City", "country_name":"HTB"}' \
     -H 'Content-Type: application/json'
```

Then read it back to confirm it exists:

```bash
curl -s http://<SERVER_IP>:<PORT>/api.php/city/HTB_City | jq
```

## 5. Update

`PUT` is like POST, but the URL names **which entry to change**:

```bash
curl -X PUT http://<SERVER_IP>:<PORT>/api.php/city/london \
     -d '{"city_name":"New_HTB_City", "country_name":"HTB"}' \
     -H 'Content-Type: application/json'
```

Reading `london` now returns nothing, and `New_HTB_City` exists in its place.

| | `PUT` | `PATCH` |
|---|---|---|
| Changes | The **whole** entry | **Only** the fields you send |
| Check which is allowed | `curl -X OPTIONS -i …` (Part 4) | same |

Some APIs also create the entry if it doesn't exist when you PUT to it (an "upsert"). This one doesn't, and the module suggests trying it to see what you get.

## 6. Delete

```bash
curl -X DELETE http://<SERVER_IP>:<PORT>/api.php/city/New_HTB_City
curl -s http://<SERVER_IP>:<PORT>/api.php/city/New_HTB_City | jq     # → []
```

An empty array means it's gone.

## 7. The security point of the whole section

Look at what I just did: **created, changed and deleted data with no login at all.** No cookie, no `Authorization` header, nothing.

In a real app that's a serious vulnerability. Each user should only be allowed to **read** or **write** what they're entitled to, and every request should prove who's asking (a session cookie from Part 6 or a token from Part 5). The questions to ask on every API:

- **Does it check who I am?** Try the request with no cookie or token at all.
- **Does it check what I'm allowed to touch?** Try reading, changing or deleting **another user's** entry by changing the name or ID in the URL. That's IDOR / BOLA, OWASP API Security #1 (Web Apps Part 8).
- **Does it check which actions I'm allowed?** A normal user who can `GET` shouldn't be able to `PUT` or `DELETE`. Sending admin-only methods as a normal user tests for **broken function-level authorization**.
- **Does it validate the data?** Whatever goes into `city_name` probably ends up in a database query and on a web page, so the injection lessons from Web Apps Parts 4, 7 and 9 all apply.

## 8. The lab (no flag)

The question gives three steps, in order:

1. **Update** any existing city so its name becomes the word the question asks for: `PUT` to that city's URL, with a JSON body and the JSON `Content-Type`.
2. **Delete** any city with `DELETE`.
3. **Read** the city with the new name using `GET` (pipe it into `jq` to make it readable). The flag is in the result.

If the update seems to do nothing, check the two usual suspects from Part 6: the `Content-Type: application/json` header, and valid JSON in the body (quotes inside single quotes).

## 9. Web Requests: the whole module

1. [HTTP, URLs & cURL](/post?slug=walkthrough-htb-web-requests-pt1): every part of a URL, the page-load flow, cURL's core flags
2. [HTTPS, Requests & Responses](/post?slug=walkthrough-htb-web-requests-pt2): cleartext vs TLS in Wireshark, request and response anatomy, `curl -v`, DevTools
3. [HTTP Headers](/post?slug=walkthrough-htb-web-requests-pt3): the headers that matter, cookie flags and security headers
4. [Methods & Status Codes](/post?slug=walkthrough-htb-web-requests-pt4): what each method and code tells a tester, method tampering
5. [GET & Basic Auth](/post?slug=walkthrough-htb-web-requests-pt5): the Authorization header, Base64, Copy as cURL
6. [POST, Cookies & JSON](/post?slug=walkthrough-htb-web-requests-pt6): logging in, session cookies, JSON APIs
7. CRUD API: this post

### What stuck

- **Every web action is just a request.** Once I can see it (`curl -v`, the Network tab), I can copy it, change it and replay it.
- **The front end is optional.** Broken search boxes, hidden fetches and login pages can all be skipped by talking to the back end directly.
- **Identity is a value.** A cookie, a Basic header or a token is all the server sees. Whoever holds it is that user.
- **Headers are evidence.** `Server`, `Set-Cookie` flags and missing security headers tell you what's running and what's weak before you send a single payload.

## Cheat sheet

```text
API URL: /api.php/<table>/<row> · the method says what to do
CRUD: POST create · GET read · PUT/PATCH update · DELETE delete
curl -s URL | jq                        pretty JSON (jq '.[].field' to filter)
curl -X POST URL -d '{json}' -H 'Content-Type: application/json'
curl -X PUT URL/row -d '{json}' -H 'Content-Type: application/json'
curl -X DELETE URL/row
PUT = whole entry · PATCH = some fields · OPTIONS = which are allowed
Test every API: no auth? other users' rows? forbidden methods? injection in fields?
```

*Web Requests: 8 of 8 sections done. Module complete.*

— Tides
