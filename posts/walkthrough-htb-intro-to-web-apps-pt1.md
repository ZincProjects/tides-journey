Third HTB Academy module: **Introduction to Web Applications** (17 sections, 11 interactive exercises, about 3 hours). Linux and Networking were the foundation. Web apps are where most real attacks start, because they're public, used by millions of people, and built by humans under deadlines. This post covers sections 1–4: **what a web app is, how it's laid out, front end vs back end, and HTML**. Lab answers are hidden as always.

## 1. What a web application is

A **website** shows pages. A **web application** is an interactive program that runs in your browser: Gmail, Amazon, Google Docs. Every web app has two halves:

- the **front end**: what the user sees, running **client-side** in the browser
- the **back end**: the source code and databases, running **server-side**

Companies love web apps because they can update them instantly for every user worldwide. Attackers love them for the same reason: they're **public, always online, and full of user input**.

### The flaws that show up again and again

The module opens with real-world examples. In my own words:

| Flaw | What it looks like |
|---|---|
| **SQL injection** | Tricking the database into dumping data, e.g. pulling Active Directory usernames, then password-spraying a VPN or email portal with them |
| **File inclusion** | Making the app read files it shouldn't, leaking source code or hidden pages, sometimes leading to **remote code execution** |
| **Unrestricted file upload** | A "profile picture" upload that accepts *any* file, including code the server will run |
| **IDOR** | Changing `/user/701/edit-profile` to `/user/702/` and editing someone else's profile |
| **Broken access control** | Registering with `roleid=3` in the request, changing it to `0` or `1`, and becoming an admin |

The last two are the **same mistake**: the server **trusts a value the client controls**. I'll be looking for that pattern through the whole module.

## 2. Web application layout

The module splits any web app into three things to understand:

| Category | Meaning | What an attacker asks |
|---|---|---|
| **Infrastructure** | The machines: web server(s) and database server(s) | "If I break in here, what else can I reach?" |
| **Components** | UI/UX, client-side code, server-side code | "Which part trusts my input?" |
| **Architecture** | How the components connect | "Where's the weakest link?" |

### Infrastructure models

1. **Client-server:** a browser sends requests and a server sends back pages. The basis of everything.
2. **One server:** the app and the database are on the same machine. Simplest and riskiest: compromise one part and you have **everything**.
3. **Many servers, one database:** web servers are separated from the database, so one compromised web server doesn't automatically mean the whole system is lost.
4. **Many servers, many databases:** the most segmented and resilient.

This is the **segmentation lesson from the Networking module** again. A one-server web app is the web-app version of a flat network.

## 3. Front end vs back end

| | Front end (client-side) | Back end (server-side) |
|---|---|---|
| Runs in | The browser | The server |
| Built with | **HTML, CSS, JavaScript** | OS (Linux/Windows/containers), web server (**Apache, NGINX, IIS**), database (**MySQL, MSSQL, PostgreSQL, MongoDB**), framework (**Laravel, ASP.NET, Spring, Django, Express**) |
| Can you see the code? | **Always** (View Source) | Normally not |
| Testing style | **Whitebox**: read the code | **Blackbox**: probe it from outside |

**The most important idea in this section:** everything on the front end belongs to the user. JavaScript checks, hidden form fields, disabled buttons and comments can all be read, changed or skipped. **Real security has to be enforced on the back end.** That's exactly why the `roleid` trick from section 1 works.

The line between blackbox and whitebox isn't fixed:

- **Open-source** apps are whitebox from the start, because you can read their code.
- A **Local File Inclusion** bug can leak the back-end source code, turning a blackbox test into a whitebox one. From there you might find hard-coded passwords or bugs you'd never spot from outside.

Server-side flaws like **SQL injection** (abusing database queries) and **command injection** (getting the server to run OS commands) happen when the back end doesn't handle input safely.

The section ends with HTB's list of the **top 20 developer mistakes**. Reading it, almost every item comes down to one of three things: **trusting input, missing authentication or authorization, and storing or sending sensitive data unprotected.**

## 4. HTML

**HTML (HyperText Markup Language)** is the skeleton of every web page: titles, text, forms, images. The browser reads it and draws the page.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Page Title</title>
    </head>
    <body>
        <h1>A Heading</h1>
        <p>A Paragraph</p>
    </body>
</html>
```

- **`<head>`** holds things that aren't shown on the page: the title, and links to CSS and scripts.
- **`<body>`** holds everything you actually see.
- **`<style>`** holds CSS (the look), and **`<script>`** holds JavaScript (the behaviour). Both come in the next sections.

Elements nest inside each other like a tree, from `html` → `head`/`body` → headings, paragraphs and so on.

### The DOM

The browser turns that HTML into a **DOM (Document Object Model)**: a live tree of objects that scripts can read and change on the fly. When JavaScript changes text after you click a button, it's editing the DOM. The W3C splits the standard into **Core DOM**, **XML DOM** and **HTML DOM**.

**Security angle:** the DOM is where **DOM-based XSS** happens. If a page's JavaScript takes something from the URL and writes it straight into the DOM, an attacker can inject their own script through a crafted link.

### URL encoding

URLs can only contain a limited set of characters, so anything else gets **percent-encoded**: a `%` followed by the character's hex code.

| Character | Encoded |
|---|---|
| space | `%20` (or `+` in form data) |
| `'` | `%27` |
| `"` | `%22` |
| `<` / `>` | `%3C` / `%3E` |
| `&` | `%26` |
| `=` | `%3D` |
| `/` | `%2F` |

**Why I care:** payloads like `' OR 1=1` or `<script>` have to be encoded correctly to survive the trip to the server, and filters that only block the raw characters can sometimes be bypassed with encoded versions. **Burp Suite's Decoder** converts between encodings quickly.

### The lab question (no answer)

- **The tag used to show an image:** it's a common element and its name is short for "image". Check any HTML reference, or right-click an image on any website and choose **Inspect**.

## Cheat sheet

```text
Web app = front end (browser: HTML/CSS/JS) + back end (server, web server, DB, framework)
Front end is user-controlled → never trust it. Enforce security on the back end.
Whitebox = you have the code · Blackbox = you don't · LFI can turn black into white
One-server app = flat network: one break-in exposes everything
IDOR & broken access control = server trusting client-controlled values
<head> = metadata · <body> = visible page · <style> = CSS · <script> = JS
DOM = live tree of the page that JS edits (DOM XSS lives here)
URL encoding: space %20 · ' %27 · " %22 · < %3C · > %3E · & %26
```

*Introduction to Web Applications: 23.5% done. Next: CSS, JavaScript and front-end vulnerabilities.*

— Tides
