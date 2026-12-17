Day 10: **Web Requests, started and finished in one day.** It's the module Introduction to Web Applications pointed me to. All 8 sections: **HTTP, URLs and cURL**, **HTTPS**, the anatomy of **requests and responses**, **HTTP headers**, **methods and status codes**, **GET with Basic Auth**, **POST**, and a **CRUD API**.

I took apart a URL piece by piece: scheme, credentials, host, port, path, query string and fragment. The detail that surprised me: the **fragment** (`#status`) never reaches the server at all. The browser keeps it to itself.

Then the first real cURL lab. I sent one request from the Pwnbox terminal and the flag came straight back, no browser needed. The `-v` flag is going to be my best friend in this module, because it shows the whole request and response that the browser normally hides.

Then **HTTPS**. The module shows a Wireshark capture of an HTTP login, and the username and password are just sitting there in plain text. The same capture over HTTPS is unreadable gibberish. After that, I took apart a request and a response line by line, and used `curl -v` and the browser's Network tab to find out which web server and version a target was running, straight from its response headers. That's the first step of every public-vulnerability search.

Next, **HTTP headers**: what `Host`, `Cookie`, `Set-Cookie` and the security headers actually do. The lab hid its flag in a request the page's JavaScript made in the background, so it never appeared on screen. The Network tab's **Initiator** column gave it away straight away: one `fetch()` among a pile of images. Anything a page loads, I can see.

Then **methods and status codes**. The trick I'm keeping: if a page blocks `GET`, try `POST` or `HEAD`, because access checks are sometimes written for one method only. And a `403` after a test payload can mean a filter caught it, which tells me what it doesn't like.

Then **GET and Basic Auth**. The `Authorization` header is just `username:password` in Base64, so it's readable by anyone who sees it, and sending the header alone logs you in. The lab's search box was "broken", so I watched what it sent in the Network tab, copied the request, and sent my own search straight to the back end with cURL. If the front end won't do it, talk to the server directly.

And **POST**: I logged in with cURL, took the session cookie from the response, then sent JSON straight to the search API with that cookie, no login page needed. In DevTools I noticed my session cookie had **HttpOnly, Secure and SameSite all switched off**, which is exactly the list of protections from the headers section.

Last, the **CRUD API**: create with `POST`, read with `GET`, update with `PUT`, delete with `DELETE`, all from the terminal, with `jq` making the JSON readable. The scary part: I changed and deleted data **without logging in at all**. On a real app, that alone would be a critical finding.

**Today's write-ups:**

- [Web Requests Part 1: HTTP, URLs & cURL](/post?slug=walkthrough-htb-web-requests-pt1)
- [Web Requests Part 2: HTTPS, Requests & Responses](/post?slug=walkthrough-htb-web-requests-pt2)
- [Web Requests Part 3: HTTP Headers](/post?slug=walkthrough-htb-web-requests-pt3)
- [Web Requests Part 4: Methods & Status Codes](/post?slug=walkthrough-htb-web-requests-pt4)
- [Web Requests Part 5: GET & Basic Auth](/post?slug=walkthrough-htb-web-requests-pt5)
- [Web Requests Part 6: POST, Cookies & JSON](/post?slug=walkthrough-htb-web-requests-pt6)
- [Web Requests Part 7: CRUD API & Module Complete](/post?slug=walkthrough-htb-web-requests-pt7)

**Evening: back to uni prep.** After HTB, I read **SC1006 Chapter 1**: the three classes of computer, **Harvard vs von Neumann**, what's inside a microcomputer, and a teardown of the iPad 2's A5 chip. The fun part was finding where the slides are out of date or oversimplified. Titan isn't the top supercomputer any more, and ENIAC wasn't actually a stored-program machine when it was built. I also sorted all my SC1006 handouts into a week-by-week roadmap so I know what's coming.

- [SC1006 Notes: Chapter 1, Classes of Computers & Harvard vs von Neumann](/post?slug=notes-sc1006-ch1-intro)

Late night, I kept going into **Chapter 2**: how C variables are actually laid out in memory. Endianness, ASCII, arrays and pointers, and why reordering a struct can make it a third smaller.

- [SC1006 Notes: Chapter 2, Data Organisation in Memory](/post?slug=notes-sc1006-ch2-data-in-memory)

Linux Fundamentals, Introduction to Networking, Introduction to Web Applications and now Web Requests: four HTB modules in ten days. Ten days, ten days logged. 🌊

— Tides
