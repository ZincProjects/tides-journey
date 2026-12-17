Part 3 of HTB **Introduction to Web Applications**, section 7: **Sensitive Data Exposure**, the first of the front-end vulnerability sections. It's the simplest attack in the module, and one of the most common in real life. The lab answer is hidden.

## 1. Why front-end bugs still matter

Front-end components run in the **user's browser**, not on the server. So attacking them usually doesn't damage the back end directly. That doesn't make them harmless:

- They put **users** at risk, and if the user is an **admin**, that can mean unauthorized access, data theft or service disruption.
- A front-end leak can hand you the **key to the back end**, like an admin panel login, which can lead to compromising the whole server.

Most web pentesting focuses on the back end, but **always check the front end first**. It's quick and free.

## 2. What sensitive data exposure is

**Sensitive data exposure** means sensitive information sitting in **plain text where any user can see it**, usually in the page's **source code** (the HTML, CSS and JS the browser downloads). This is *not* the back-end source code. It's just what's already been sent to your browser.

### How to view the page source

| Method | How |
|---|---|
| Right-click | **View Page Source** |
| Keyboard | **`Ctrl + U`** |
| URL | `view-source:https://site.com` |
| Proxy | Look at the response in **Burp Suite** |
| DevTools | `F12` → **Elements** / **Sources** |

Some sites **disable right-click** to stop this. That's not real protection, because `Ctrl + U`, `view-source:` or Burp still work. This is the "front end belongs to the user" rule from Part 1 again.

### What to look for

- **HTML comments** (`<!-- ... -->`): developers leave TODOs, notes and test credentials in them
- **Hidden links or pages**, like `/admin`, `/dev`, `/backup`, or old endpoints
- **JavaScript files** with API keys, tokens, internal URLs or debug code
- **Hidden form fields** with values the server trusts
- Usernames, email addresses, version numbers and internal hostnames

## 3. The module's example

A normal-looking login page. In its source, between the password field and the login button:

```html
<!-- TODO: remove test credentials test:test -->
```

A developer added test credentials while building the page, left a note to remove them, and **never did**. The page looks fine, but the source hands you a working login.

## 4. The lab (no answer)

Spawn the target, open it in the Pwnbox's Firefox, and **read the source of the login page**. Use any method from the table above, and look carefully at the comments between the form fields. The credentials follow the same `username:password` pattern as the example. Submit only the **password** part.

The real lesson isn't the answer. It's the habit: **`Ctrl + U` is the first thing to do on any web target.**

## 5. Prevention

- **Ship only the code that's needed.** No leftover comments, test accounts, debug code or unused links in production.
- **Review what users can see** before deploying, or run automated tools that scan for exposed secrets.
- **Classify data** and decide what may and may not reach the client side.
- **Never put secrets in front-end code at all.** If the browser needs a key, assume every user can read it.

**Honest note:** the module suggests JavaScript **packing or obfuscation** to make sensitive data harder for automated tools to find. That can slow down scanners, but it's **not a real fix**. Obfuscated JS can be reversed by anyone with a beautifier and some patience. If something shouldn't be seen, it **shouldn't be sent to the browser at all**. Obfuscation is a speed bump, not a lock.

## Cheat sheet

```text
Sensitive data exposure = secrets in plain text on the client side
View source: Ctrl+U · view-source:URL · Burp · F12 DevTools
Right-click disabled ≠ protected
Look for: <!-- comments -->, TODOs, test creds, hidden links, API keys in JS, hidden fields
Habit: Ctrl+U first on every web target
Fix: don't ship it. Obfuscation only slows people down, it doesn't hide anything.
```

*Introduction to Web Applications: about 41% done. Next: HTML injection, XSS and CSRF.*

— Tides
