*Day 1 · 1 Dec 2026 · Hack The Box Academy*

Day 1 kept going. After TryHackMe I signed up for **Hack The Box Academy** with the student plan, and finished the first module, **Intro to Academy**. It's short, but it teaches the setup you'll use in every module after it.

![Intro to Academy completed](/posts/img/htb-complete.webp)

## 1. What HTB Academy is

TryHackMe is guided, room by room. HTB Academy is closer to a textbook: each **module** is split into **sections** you read, and most sections end with questions you answer from a lab. Completing modules earns **cubes**, the Academy's currency for unlocking more modules (the 200 in my top bar).

## 2. The Pwnbox: an attack machine in your browser

Instead of installing Kali or Parrot on my laptop, HTB gives you a **Pwnbox**: a Parrot Security VM that runs in their cloud and streams to the browser.

- Pick a **location** (I used UK) and start it.
- It's already on the HTB **VPN**, which is the network the targets live on. The `10.10.14.x` address in the top bar is my VPN IP.
- Free time is limited (the timer said about 2 hours), so finish what you need and **Terminate** it when you're done.

First command I ran on it:

```bash
cat /etc/issue
# Parrot Security 7.1 \n \l
```

`/etc/issue` is the banner text shown before login, so it's a quick way to check which OS and version a Linux box is running. This is a Linux Fundamentals habit carried straight over.

![Parrot terminal on the Pwnbox](/posts/img/htb-pwnbox.webp)

## 3. Spawning a target

Most sections have a **Target(s)** box. Click spawn and HTB starts a machine just for you and shows its address as `IP:PORT`. Mine was a web server on a high port (`:44666`), not the usual 80/443.

- Targets have their own timer (90 min) plus reset (↻) and stop (✕) buttons.
- If a target misbehaves, **reset** it before assuming you're doing something wrong.

## 4. Getting the proof

The question: open the target's `IP:PORT` in a browser and read the "proof" on the page.

1. Copy the `IP:PORT` from the Target box.
2. Open **Firefox inside the Pwnbox** and paste it in as `http://IP:PORT/`.
3. The page shows *Welcome to HTB Academy!* and the proof string. Submit that string as the answer.

![Target web page with the proof hidden](/posts/img/htb-target.webp)

*(Proof hidden. Spawn the target and get it yourself 😉)*

Note that Firefox flags the page as **Not Secure**. That's because it's plain `http` with no TLS, which is normal for lab targets. The Pwnbox Firefox also has security extensions like **Wappalyzer** built in, which identifies the tech stack a site runs on. That will be useful in later modules.

## Takeaways

- **Pwnbox = ready-made attack box**, already on the VPN with the tools installed. You don't need a VM on your laptop to start.
- **Target = IP:PORT.** Services don't have to be on default ports, so always read the port.
- `cat /etc/issue` tells you what OS a box is running.
- Mind the timers: terminate the Pwnbox when you're done.

Next up on HTB: **Linux Fundamentals** there too, to compare it with the TryHackMe version.

— Tides
