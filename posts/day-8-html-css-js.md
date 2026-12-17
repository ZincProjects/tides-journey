Day 8: a productive one. **Sections 4 to 11: HTML, CSS, JavaScript**, the three languages of the front end, then all four front-end vulnerabilities: **sensitive data exposure, HTML injection, XSS and CSRF**, and my first step into the back end.

- **HTML** is the structure. The browser turns it into the **DOM**, a live tree that JavaScript can edit.
- **CSS** is the look. Hiding something with CSS is not the same as protecting it.
- **JavaScript** is the behaviour. It runs in my browser, so I can read it, pause it and change it.

Then I attacked the front end for the first time: a login page with **test credentials left in an HTML comment**. One `Ctrl + U` and they were right there. After that I injected my own HTML into a page, then ran my own JavaScript in it with an `<img onerror>` payload and popped the cookie. My first XSS.

Then **CSRF**: getting a logged-in victim's own browser to change their password for you. The front end is done, and the back end starts with servers and stacks (LAMP, WAMP, WINS…).

I also covered **URL encoding** (`%20`, `%27`, `%3C`…), which will matter as soon as I start sending payloads.

**Today's write-ups:**

- [Web Apps Part 1: Layout, Front vs Back End & HTML](/post?slug=walkthrough-htb-intro-to-web-apps-pt1)
- [Web Apps Part 2: CSS & JavaScript](/post?slug=walkthrough-htb-intro-to-web-apps-pt2)
- [Web Apps Part 3: Sensitive Data Exposure](/post?slug=walkthrough-htb-intro-to-web-apps-pt3)
- [Web Apps Part 4: HTML Injection & XSS](/post?slug=walkthrough-htb-intro-to-web-apps-pt4)
- [Web Apps Part 5: CSRF & Back End Servers](/post?slug=walkthrough-htb-intro-to-web-apps-pt5)

Eight days, eight days logged. 🌊

— Tides
