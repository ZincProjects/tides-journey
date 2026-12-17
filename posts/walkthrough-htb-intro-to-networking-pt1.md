Linux done, so next up is HTB Academy's **Introduction to Networking**: 21 sections, about 3 hours, free on the student plan. HTB's own description says it plainly: without networking you won't get far in any area of security. This post covers sections 1–6: why network design matters, network types, topologies, proxies and the **OSI / TCP/IP models**. None of these sections have lab questions, so there's nothing to hide.

## 1. Why networking matters: flat vs segmented

A network is just two or more computers that can talk to each other, using some **topology** (star, mesh, tree…), **medium** (ethernet, fibre, coax, wireless) and **protocol** (TCP, UDP…).

The key security idea in the first section is the **flat network**:

- A flat network puts everything on one big network. It's easy to run, but HTB compares it to a house where the **only** security is the lock on the front door. Once an attacker is in, they can reach everything.
- A **segmented** network splits things into smaller networks (servers, printers, staff, guests) with **access control lists (ACLs)** between them. That's like putting a fence around the property: there are fixed entry and exit points, and anyone climbing over stands out.

HTB's example question sums it up: *why is the printer network talking to the servers over HTTP?* In a segmented network, odd traffic like that is easy to spot. In a flat one, it just blends in.

**Security angle:** segmentation doesn't stop attackers moving around (pivoting), but it slows them down and makes them noisy, and noise is what defenders catch.

## 2. Network types

The terms you'll actually hear:

| Type | What it is |
|---|---|
| **WAN** (Wide Area Network) | The internet, or any big network made of many LANs joined together |
| **LAN** (Local Area Network) | An internal network, like home or an office |
| **WLAN** (Wireless LAN) | A LAN you reach over Wi-Fi |
| **VPN** (Virtual Private Network) | Connects remote sites or users into one LAN as if they were there |

A router usually has a **WAN address** (facing the internet) and a **LAN address** (facing inside). That's why your PC's IP at home is something like `192.168.1.x` while websites see a different public IP.

There are also "book terms" (GAN, MAN, PAN/WPAN) that are mostly useful for exams. HTB's joke here references the famous true story of an email server that couldn't send mail more than about 500 miles. It's worth looking up: the cause was a timeout that was so short that the speed of light became the limit.

## 3. Topologies: how the network is laid out

A **topology** is how devices are connected, either **physically** (the actual cables) or **logically** (how data actually flows). These two don't have to match: computers arranged in a circle in a room probably don't form a ring network.

**Connections:**

| Wired | Wireless |
|---|---|
| Coaxial cable | Wi-Fi |
| Glass fibre | Cellular |
| Twisted pair (normal ethernet) | Satellite |

**Nodes** are the devices on the network: hosts like **clients and servers**, plus network devices like **switches, bridges, routers**, hubs, firewalls and gateways that move traffic between them.

**The 8 basic topologies:**

| Topology | Shape | Weak point |
|---|---|---|
| Point-to-point | Two devices linked directly | Only connects two devices |
| Bus | Everyone on one shared cable | One cable break takes everyone down |
| **Star** | Everyone connects to a central switch | The switch is a single point of failure |
| Ring | Each device passes data to the next | One break can stop the ring |
| **Mesh** | Devices linked to many others | Expensive, but very resilient |
| Tree | Stars connected in a hierarchy | A failed branch cuts off everything below it |
| Hybrid | A mix of two or more | Depends on the mix |
| Daisy chain | Devices linked one after another | Everything after a break is cut off |

Most home and office networks are **star** (everything plugs into a switch or router). The internet's core is closer to **mesh**, which is why it survives individual links failing.

## 4. Proxies: what they actually are

This section clears up a common misunderstanding. A **proxy** sits in the middle of a connection and acts as a **mediator**: it can **see and inspect the traffic** passing through. If a device in the middle can't inspect the contents, it's a **gateway**, not a proxy.

So a **VPN isn't really a proxy**, even though most people think "my IP changed, so it's a proxy". Proxies almost always work at **Layer 7** (the application layer) of the OSI model, which is next up below.

| Type | Sits in front of | Example |
|---|---|---|
| **Forward proxy** | Clients, going out to the internet | **Burp Suite**: your browser sends traffic through it so you can read and edit requests |
| **Reverse proxy** | Servers, taking requests in from the internet | **Cloudflare**, or **ModSecurity** as a web application firewall |
| **Transparent proxy** | Clients, without them knowing | A company proxy that intercepts traffic silently |

A **non-transparent** proxy is one the client is configured to use on purpose, like setting Burp as your browser's proxy.

**Security angle:** pentesters use proxies all the time, both Burp for web testing and SOCKS/SSH proxies (Chisel, sshuttle) for **pivoting** into networks they can't reach directly. That links straight back to segmentation in section 1.

## 5. Networking models: OSI vs TCP/IP

Two models describe how data gets from one host to another, broken into **layers**:

| OSI layer | Examples | TCP/IP layer | PDU (data unit) |
|---|---|---|---|
| 7. Application | HTTP, FTP | 4. Application | Data |
| 6. Presentation | JPG, PNG, SSL/TLS | 4. Application | Data |
| 5. Session | NetBIOS | 4. Application | Data |
| 4. Transport | TCP, UDP | 3. Transport | Segment / datagram |
| 3. Network | Routers, L3 switches | 2. Internet | Packet |
| 2. Data link | Switches, bridges | 1. Link | Frame |
| 1. Physical | Network card, cables | 1. Link | Bit |

**OSI** is the detailed reference model for understanding and troubleshooting. **TCP/IP** is the simpler model the internet actually runs on: it merges OSI's top three layers into one, and the bottom two into one.

A mnemonic for the OSI layers from 1 to 7: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way (Physical, Data link, Network, Transport, Session, Presentation, Application).

### Encapsulation

When you send something, each layer **wraps the data from the layer above in its own header**, like putting a letter in an envelope, then in a box, then in a shipping container:

1. Your app produces **data** (e.g. an HTTP request).
2. Transport adds a TCP header (ports) → **segment**.
3. Network adds an IP header (IP addresses) → **packet**.
4. Data link adds a frame header (MAC addresses) → **frame**.
5. Physical sends it as **bits**.

The receiver does the reverse, **unwrapping** one layer at a time until the app gets the original data.

## 6. The OSI layers, one by one

| Layer | Job (in my words) | Attacks that live here |
|---|---|---|
| 7. Application | Where apps send and receive data | SQL injection, XSS, phishing |
| 6. Presentation | Converts data into a standard format (encoding, encryption, compression) | SSL/TLS downgrade attacks |
| 5. Session | Opens, keeps and closes the connection between two systems | Session hijacking |
| 4. Transport | End-to-end delivery: splits data into segments, handles congestion | Port scans, SYN floods |
| 3. Network | Routes packets across networks from sender to receiver | IP spoofing, route manipulation |
| 2. Data link | Reliable, error-free transfer on the local link, as frames | ARP spoofing, MAC flooding |
| 1. Physical | The actual signals on cables and radio | Cutting cables, rogue devices, jamming |

**Why this matters:** when something breaks, or when you're attacking or defending something, the first question is "which layer?". A firewall rule on ports is Layer 4. Burp works at Layer 7. ARP spoofing is a Layer 2 attack that a Layer 7 defence will never see.

## Cheat sheet

```text
Flat network = one lock on the door. Segmented + ACLs = fences and checkpoints.
WAN (internet) · LAN (internal) · WLAN (Wi-Fi) · VPN (remote → LAN)
Star = everything to one switch · Mesh = many paths, resilient
Proxy = mediator that can inspect traffic (Layer 7). Can't inspect = gateway.
Forward (Burp) · Reverse (Cloudflare/WAF) · Transparent (client doesn't know)
OSI 1→7: Please Do Not Throw Sausage Pizza Away
PDUs: Bit → Frame → Packet → Segment → Data
Encapsulation = each layer wraps the one above in its own header
```

*Introduction to Networking: about 29% done. Next: the TCP/IP model, network layer, IP addresses and subnetting.*

— Tides
