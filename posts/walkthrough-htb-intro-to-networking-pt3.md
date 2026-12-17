The final part of HTB **Introduction to Networking**, sections 15–21. These were the most security-heavy sections in the module, and the ones I care most about: **Wi-Fi security, VPNs and IPsec, VLANs and VLAN hopping, key exchange, authentication protocols, the IP header and spoofing, and cryptography**. There are no lab questions here, so it's all notes. **Module complete.**

## 1. Wireless networks

Wi-Fi sends data as **radio frequency (RF)** signals, in the **2.4 GHz** band (longer range, more crowded) or the **5 GHz** band (faster, shorter range). Devices talk through a **Wireless Access Point (WAP)**, which connects the wireless network to the wired one and controls who gets to transmit. On a bigger scale, a **WWAN** uses mobile data (3G, 4G LTE, 5G) to cover a whole city.

Wi-Fi security has three layers:

| Layer | What it does | Weak spot |
|---|---|---|
| **Encryption** | Scrambles the traffic in the air | Old protocols like WEP are broken |
| **Access control** | Decides which devices can join (password, MAC address) | MACs can be spoofed (Part 2) |
| **Firewall** | Blocks unwanted traffic in and out | Only as good as its rules |

### Wi-Fi encryption, oldest to newest

| Protocol | Status |
|---|---|
| **WEP** | **Broken.** Its key can be cracked in minutes from captured traffic. Never use it. |
| **WPA** | Stopgap replacement for WEP (TKIP). Also outdated. |
| **WPA2** | Uses **AES**. Still the most common. Weak passwords can be cracked offline after capturing the 4-way handshake. |
| **WPA3** | Uses **SAE**, which blocks that offline password cracking. The current best choice. |

**Security angle:** for Wi-Fi, the password matters more than anything else. A WPA2 network with a weak password is close to an open one.

## 2. VPNs and IPsec

A **VPN** creates an **encrypted tunnel** from a remote device into a private network, so it acts as if it's plugged in locally. The device even gets an **internal IP**. That's how admins manage internal-only servers from home, and how HTB puts you on its lab network.

| VPN protocol | Port | Notes |
|---|---|---|
| **PPTP** | TCP/1723 | Old, and its encryption is **broken**. Avoid it. |
| **IKEv1 / IKEv2** (IPsec) | UDP/500 | The standard for site-to-site VPNs |

### IPsec

**IPsec** secures traffic at Layer 3 using two protocols:

- **AH (Authentication Header):** proves a packet is genuine and hasn't been changed. It does **not** encrypt anything.
- **ESP (Encapsulating Security Payload):** **encrypts** the payload, with optional integrity checks. This is the one that keeps data secret.

It runs in two modes:

| Mode | What gets protected | Used for |
|---|---|---|
| **Transport** | Only the payload; the original IP header stays visible | Host-to-host |
| **Tunnel** | The **entire original packet**, wrapped in a new IP header | Network-to-network VPNs |

Tunnel mode is encapsulation from Part 1 again: the whole packet goes inside another one.

## 3. Vendor specific: Cisco IOS

**Cisco IOS** is the operating system on Cisco routers and switches. It's worth knowing because Cisco gear is everywhere in corporate networks. It's mostly managed through a **CLI**, and supports:

| Type | Examples |
|---|---|
| Routing | **OSPF**, **BGP** |
| Switching | **VTP**, **STP** (Spanning Tree, which stops switch loops) |
| Network services | **DHCP** (hands out IP addresses automatically) |
| Security | **ACLs** (who can reach what) |

## 4. VLANs and VLAN hopping

### Why VLANs exist

HTB's scenario: a startup called XQ can only afford **one switch**, but has servers, executives and finance staff all on it. If they're all in one broadcast domain, any insider can see broadcast traffic or flood the network (a **broadcast storm**).

The fix is **VLANs (Virtual LANs)**, which split one physical switch into several **logical mini-switches**:

| Department | VLAN | Subnet |
|---|---|---|
| Servers | 10 | 192.168.1.0/24 |
| C-Level | 20 | 192.168.2.0/24 |
| Finance | 30 | 192.168.3.0/24 |

Each VLAN is its **own broadcast domain** with its **own subnet**, and broadcasts in one never reach another. This is the segmentation idea from Part 1, done inside a single switch, with subnetting from Part 2 deciding the addresses.

### How a frame knows its VLAN: 802.1Q

When frames travel between switches over a **trunk** link, a 4-byte **802.1Q tag** is inserted into the Ethernet frame:

| Field | Size | Meaning |
|---|---|---|
| **TPID** | 16 bits | Always `0x8100`, which marks the frame as tagged |
| **PCP** | 3 bits | Priority |
| **DEI** | 1 bit | Can be dropped first if the link is congested |
| **VID** | 12 bits | **The VLAN ID** |

12 bits gives 2¹² = 4096 values. 0 and 4095 are reserved, so there are **4094 usable VLANs**. Putting two tags in one frame is **double tagging** (802.1ad), which ISPs use legitimately.

One special VLAN per trunk is the **native VLAN**: its traffic crosses the trunk **untagged**. That detail is what the attack below abuses.

### The double-tagging VLAN hopping attack

The goal is to send a frame into a VLAN you aren't in. It only works if the **attacker's port is in the same VLAN as the trunk's native VLAN**. Example: native VLAN = 10, attacker is in VLAN 10, victim is in VLAN 30.

1. The attacker sends a frame with **two tags**: an outer tag of **10** and a hidden inner tag of **30**.
2. Switch 1 sees the outer tag (10), which is the native VLAN, so it **strips that tag** and forwards the frame across the trunk without adding a new one (native VLAN traffic goes untagged). The inner **30** tag is still there because nothing checked it.
3. Switch 2 receives it, reads the **30** tag, and delivers the frame into **VLAN 30**, where the victim is.

Tools like **Scapy** and **Yersinia** can craft these frames.

Important limitations: the attack is **one-way** (replies can't come back the same route), and it's easy to prevent:

- **Don't use the default VLAN 1 as the native VLAN**, and never put user ports in the native VLAN.
- **Tag the native VLAN** too, so nothing crosses a trunk untagged.
- Put unused ports in an unused VLAN and shut them down.

## 5. Key exchange: Diffie-Hellman

Encryption is only as safe as the key, so how do two strangers agree on a secret key over a network that anyone might be watching? **Key exchange** solves this.

**Diffie-Hellman (DH)** lets two parties each combine public values with their own private number so that they **both arrive at the same secret**, without ever sending that secret. The classic analogy is paint: mixing colours is easy, but unmixing them to recover someone's secret colour is practically impossible. DH is used inside **TLS** for HTTPS.

Its weakness: plain DH **doesn't prove who you're talking to**. A **man-in-the-middle** can run one exchange with each side and read everything in between. That's why real protocols combine it with **certificates** to authenticate the other side.

**ECDH** (elliptic-curve DH) gives the same security with smaller keys and less computing power, so it's preferred on phones and IoT devices.

## 6. Authentication protocols

Authentication = **proving who you are**. The ones I need to know:

| Protocol | What it is |
|---|---|
| **Kerberos** | Ticket-based login through a **Key Distribution Center (KDC)**. It's the heart of **Windows Active Directory**, and a huge attack area later (Kerberoasting, golden tickets…) |
| **SRP** | Password login designed so that eavesdroppers and MITMs can't learn the password |
| **SSL / TLS** | Encrypt and authenticate connections. **TLS replaced SSL**, and SSL is now considered broken |
| **OAuth** | Lets an app access your account **without your password** ("Sign in with Google" permissions). Strictly, it's about **authorization**, not authentication |
| **OpenID** | One identity used to log in to many sites |

**Authentication vs authorization:** authentication asks *who are you?* Authorization asks *what are you allowed to do?* Mixing them up is the root of many web vulnerabilities.

## 7. TCP/UDP connections and the IP header

HTB's analogy: **TCP is a phone call** (both sides stay connected, and anything missed gets repeated). **UDP is shouting a message** (fast, but nobody checks it arrived).

An **IP packet** is a letter in an envelope: the **header** is the envelope (sender, recipient, routing instructions) and the **payload** is the letter. The header fields worth knowing:

| Field | Meaning | Why I care |
|---|---|---|
| Version | IPv4 or IPv6 | |
| IHL | Header length | |
| Total length | Size of the packet | |
| Identification, Flags, Fragment offset | Rebuilding a packet that was split into pieces | Fragmentation tricks can slip past some firewalls |
| **TTL** (Time to Live) | Hops left before the packet is dropped | Default TTL hints at the OS: **64 ≈ Linux, 128 ≈ Windows** |
| Protocol | What's inside (TCP, UDP, ICMP) | |
| Checksum | Detects header errors | |
| **Source / Destination** | Where it's from and going | The source **can be faked** |

### Blind spoofing

Because the **source address can be forged**, an attacker can send packets pretending to be someone else. In **blind spoofing** they never see the replies (those go to the real owner of the address), so to inject into a TCP connection they must **guess the Initial Sequence Number (ISN)** that TCP uses to keep data in order.

In the past, ISNs were predictable, so this worked. Modern systems **randomise ISNs**, which makes blind TCP spoofing very hard today. Spoofing is still common in **UDP**-based attacks like DDoS amplification, where no handshake is needed.

## 8. Cryptography

### Symmetric vs asymmetric

| | Symmetric | Asymmetric (public-key) |
|---|---|---|
| Keys | **One shared key** to encrypt and decrypt | A **public key** to encrypt and a **private key** to decrypt |
| Speed | Fast | Slow |
| Problem | How do you share the key safely? | Much heavier computation |
| Examples | **AES** (current standard), DES (**broken**, 56-bit key) | **RSA**, elliptic-curve (ECC) |

Real systems use **both**: asymmetric crypto (or DH from section 5) to agree on a key safely, then fast symmetric AES for the actual data. That's exactly what happens every time you open an HTTPS site.

### Cipher modes

AES encrypts fixed **128-bit blocks**. A **mode** decides how to handle a message longer than one block:

| Mode | How it works | Verdict |
|---|---|---|
| **ECB** | Each block encrypted on its own | **Avoid.** Identical blocks give identical output, so patterns leak (the famous "ECB penguin" image is still recognisable after encryption) |
| **CBC** | Each block is mixed with the previous one | Common in disk encryption and older TLS, but vulnerable to **padding oracle** attacks if done wrong |
| **CFB / OFB** | Turn the block cipher into a stream | Used for streams of data |
| **CTR** | Encrypts a counter to make a keystream | Fast and parallel, used in IPsec and BitLocker |
| **GCM** | CTR + built-in integrity check | **The modern default**: encryption and tamper detection together (TLS 1.3, VPNs, Wi-Fi) |

**Honest note:** the module says CBC is "the default mode for AES". AES doesn't really have a default mode; it depends on the software. Modern **TLS 1.3 dropped CBC completely** in favour of authenticated modes like **GCM**. If you're choosing a mode today, GCM is the answer.

## What I'm taking away from the whole module

1. **Segmentation is the backbone of network defence.** Flat networks → subnets → VLANs → ACLs are all the same idea at different layers.
2. **Every protocol that trusts without verifying is an attack.** ARP spoofing, VLAN double tagging, IP spoofing and unauthenticated DH all come from that.
3. **Encryption has a lifespan.** WEP, PPTP, DES, SSL and ECB were all once fine and are now broken. Knowing what's outdated is a big part of a pentest report.
4. **Layers explain everything.** Every attack in this module sits at a specific OSI layer, and so does its defence.

## Cheat sheet

```text
Wi-Fi: WEP ❌ · WPA ❌ · WPA2 (AES, weak passwords crackable) · WPA3 (SAE) ✅
VPN: PPTP TCP/1723 ❌ · IKE UDP/500 ✅
IPsec: AH = integrity only · ESP = encryption · Transport = payload · Tunnel = whole packet
802.1Q tag: TPID 0x8100 · VID 12 bits → 4094 usable VLANs
VLAN hopping: needs attacker in native VLAN · one-way · fix: change and tag native VLAN
DH: shared secret without sending it · needs authentication or it's MITM-able
Kerberos = AD tickets · OAuth = authorization · TLS replaced SSL
TTL 64 ≈ Linux · 128 ≈ Windows · source IP can be spoofed · ISNs now random
Symmetric = AES (fast) · Asymmetric = RSA/ECC (key exchange, signatures)
ECB ❌ · CBC (padding oracle risk) · CTR · GCM ✅
```

*Introduction to Networking: done. Next HTB module coming up.*

— Tides
