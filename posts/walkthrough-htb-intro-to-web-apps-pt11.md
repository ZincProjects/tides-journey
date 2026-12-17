Section 17 of 17: **Next Steps**. **Introduction to Web Applications is done.** That's my third HTB Academy module in nine days. This last post is the map of everything I wrote, what actually stuck, and the plan for what comes next.

## 1. What the module says to do next

HTB's advice is to stop reading and **build something**. Developing a small web app teaches you how the pieces connect in a way no amount of reading does. Their nine steps:

| Step | To-do | Where I am |
|---|---|---|
| 1 | Set up a VM with a web server | Next |
| 2 | Create an HTML page | ✅ This blog |
| 3 | Design it with CSS | ✅ This blog |
| 4 | Add simple functions with JavaScript | ✅ This blog (it loads and renders every post with JS) |
| 5 | Program a simple web application | Next |
| 6 | Connect it to a database | Next |
| 7 | Experiment with APIs | Next |
| 8 | Test it for vulnerabilities | Next |
| 9 | Fix the code and config to close them | Next |

I realised halfway through this module that **this blog is already steps 2–4**. Every post is a Markdown file, JavaScript fetches it, and the page renders it with `innerHTML`. That's exactly the pattern Part 4 warned about. It's safe only because the output goes through **DOMPurify** first. If I removed that one line, any post containing a `<img onerror=...>` would run JavaScript on my own site. Seeing a lesson from the module inside my own code was the moment it really clicked.

## 2. My plan for steps 5–9

A small, deliberately simple project to build and then break:

1. **A LAMP stack in a VM** (Linux, Apache, MySQL, PHP) from Part 5, so I learn to set up the server myself, not just use a host.
2. **A tiny notes app**: register, log in, add notes, search notes. That's every feature the module talked about.
3. **Write it the naive way first**: search built with string concatenation, notes shown with no output encoding, notes fetched by `?id=`.
4. **Attack my own app**: SQL injection on search (Part 7), stored XSS in a note (Part 4), IDOR on `?id=` (Part 8), a CSRF on "change password" (Part 5).
5. **Fix each one** with what the module taught (prepared statements, output encoding, ownership checks, CSRF tokens and `SameSite`) and **write up every before-and-after here**.

Breaking code I wrote myself should teach me both sides at once: why developers make these mistakes, and why the fixes work.

## 3. The modules HTB recommends next

| Module | Why |
|---|---|
| **Web Requests** | HTTP in depth: methods, headers, cookies, cURL, and talking to APIs directly |
| **JavaScript Deobfuscation** | Reading the minified and obfuscated JS from Parts 2–3 |
| **SQL Injection Fundamentals** | The full version of Parts 7 and 9 |
| **Hacking WordPress** | A real CMS that runs a huge share of the web, plus its plugins (like the one in Part 9) |
| **Easy boxes on HackTheBox** | Putting it all together on full machines |

Web Requests is the obvious next module. Almost every lab so far has been "send a request, read the response", and I want to do that properly with cURL and Burp, not just the browser.

## 4. The whole module, part by part

1. [Layout, Front vs Back End & HTML](/post?slug=walkthrough-htb-intro-to-web-apps-pt1): what a web app is, infrastructure models, whitebox vs blackbox, the DOM, URL encoding
2. [CSS & JavaScript](/post?slug=walkthrough-htb-intro-to-web-apps-pt2): hidden isn't protected, client-side checks can be skipped
3. [Sensitive Data Exposure](/post?slug=walkthrough-htb-intro-to-web-apps-pt3): `Ctrl + U` first, always
4. [HTML Injection & XSS](/post?slug=walkthrough-htb-intro-to-web-apps-pt4): `innerHTML`, the `<img onerror>` payload, HttpOnly
5. [CSRF & Back End Servers](/post?slug=walkthrough-htb-intro-to-web-apps-pt5): borrowed sessions, tokens and SameSite, LAMP/WAMP/WINS
6. [Web Servers](/post?slug=walkthrough-htb-intro-to-web-apps-pt6): status codes as clues, Apache vs NGINX vs IIS
7. [Databases](/post?slug=walkthrough-htb-intro-to-web-apps-pt7): SQL vs NoSQL, and where SQL injection comes from
8. [Frameworks & APIs](/post?slug=walkthrough-htb-intro-to-web-apps-pt8): GET/POST, SOAP, REST, and my first real IDOR
9. [Common Web Vulnerabilities](/post?slug=walkthrough-htb-intro-to-web-apps-pt9): auth bypass, file upload, command injection, SQLi
10. [Public Vulnerabilities & CVSS](/post?slug=walkthrough-htb-intro-to-web-apps-pt10): version → exploit search → CVSS and vectors

## 5. The five things that stuck

- **The front end belongs to the user.** HTML comments, hidden fields, JavaScript checks and disabled buttons can all be read, changed or skipped. Real security lives on the back end.
- **Most injection is one mistake.** XSS, SQL injection and command injection are all **user input treated as code**. Only the language changes. The fix is always to keep data and code separate.
- **The server must check who's asking, every time.** IDOR, broken access control, the `roleid` trick and CSRF all come from a server that trusts what the client says.
- **Every detail is a clue.** A `403` instead of a `404`, a `Server:` header, a `PHPSESSID` cookie, a `?ver=` in a file name. Fingerprinting is half the job.
- **Know the version, then search.** Before hunting for new bugs, check whether someone has already found and published one.

## 6. Three modules in nine days

| Module | Sections | Finished |
|---|---|---|
| Linux Fundamentals | 30 | Day 3 |
| Introduction to Networking | 21 | Day 4 |
| Introduction to Web Applications | 17 | Day 9 |

Linux taught me the machine, Networking taught me how machines talk, and Web Applications taught me what most of them are actually running. Each one kept building on the last: shell operators from Linux came back as command injection, ports and proxies from Networking came back as web servers and Burp.

Next: **Web Requests**, and starting the notes app.

— Tides
