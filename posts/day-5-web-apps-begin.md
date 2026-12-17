Day 5: started a new module, HTB Academy's **Introduction to Web Applications** (17 sections, 11 exercises).

A light day: just **section 1**, about what makes a web app different from a website, and the real-world flaws that keep showing up. These include SQL injection, file inclusion, unrestricted file upload, IDOR and broken access control.

**What stuck:** IDOR (changing `/user/701` to `702`) and broken access control (changing `roleid=3` to `1` while registering) are the same mistake. The server trusts a value the user controls.

Small step, but the streak continues. Full notes are in [Web Apps Part 1](/post?slug=walkthrough-htb-intro-to-web-apps-pt1).

— Tides
