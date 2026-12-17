Day 9: **sections 12 to 17, and Introduction to Web Applications is complete.** Six sections in one day: Web Servers, Databases, Frameworks & APIs, Common Web Vulnerabilities, Public Vulnerabilities and Next Steps.

A web server takes a request, finds the right page, and answers with content and a **status code**. I learned the families properly: **2xx** success, **3xx** redirect, **4xx** my mistake, **5xx** the server's mistake. Then the big three: **Apache** (PHP, modules, CGI), **NGINX** (fast, async, often a reverse proxy) and **IIS** (Windows, .NET, Active Directory).

**What stuck:** status codes are clues, not just errors. A `403` on `/admin` means something is there and I'm not allowed in yet, which is more interesting than a `404`. A `500` after I type a `'` means my input reached something it shouldn't.

Then **databases**: relational (SQL) tables linked by keys, versus NoSQL's key-value, document, wide-column and graph models. The part that clicked: a search box that pastes my input straight into a SQL query is **SQL injection**, and it's the same mistake as XSS. Input gets treated as code. The fix is prepared statements.

Last, **frameworks and APIs**: Laravel, Express, Django and Rails, then GET vs POST, SOAP and REST. The lab was my favourite moment today. I changed one number in a URL and got another user's name back. That's IDOR, the flaw from Day 5, found for real in under a minute.

Then everything came together in **common web vulnerabilities**: broken authentication and access control, malicious file uploads, command injection and SQL injection. Seeing `' or 0=0 #` log someone in, I could finally explain every character of it. And three of the four are the same mistake I keep meeting: **input treated as code**.

And late at night, **public vulnerabilities**: find the version, search for public exploits, and read **CVSS** scores and vector strings properly. I looked up a CVE on NVD myself for the lab, and learned that the same bug can be "High" in CVSS v2 and "Critical" in v3, so the version always matters.

Then the last section, **Next Steps**, and the module is done. Its advice is to build a small web app and then attack it. I realised this blog already covers the HTML, CSS and JavaScript steps, and it even uses `innerHTML`, kept safe by DOMPurify, exactly the lesson from Part 4. Next I'm building a deliberately vulnerable notes app to break and fix.

**Today's write-ups:**

- [Web Apps Part 6: Web Servers](/post?slug=walkthrough-htb-intro-to-web-apps-pt6)
- [Web Apps Part 7: Databases](/post?slug=walkthrough-htb-intro-to-web-apps-pt7)
- [Web Apps Part 8: Frameworks & APIs](/post?slug=walkthrough-htb-intro-to-web-apps-pt8)
- [Web Apps Part 9: Common Web Vulnerabilities](/post?slug=walkthrough-htb-intro-to-web-apps-pt9)
- [Web Apps Part 10: Public Vulnerabilities & CVSS](/post?slug=walkthrough-htb-intro-to-web-apps-pt10)
- [Web Apps Part 11: Module Complete & Next Steps](/post?slug=walkthrough-htb-intro-to-web-apps-pt11)

Three HTB modules in nine days. Nine days, nine days logged. 🌊

— Tides
