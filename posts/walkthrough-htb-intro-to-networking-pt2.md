Part 2 of HTB **Introduction to Networking**, sections 7–14: the **TCP/IP model**, the **network layer**, **IPv4**, **subnetting**, **MAC addresses and ARP**, **IPv6**, and the first look at **TCP vs UDP**. Subnetting is the one section with lab questions, so I've worked the method through on a *different* network instead of giving the answers.

## 1. The TCP/IP model

TCP/IP is named after its two main protocols: **IP** (Internet Protocol) at OSI **Layer 3** and **TCP** (Transmission Control Protocol) at OSI **Layer 4**. It has four layers:

| TCP/IP layer | Job |
|---|---|
| 4. Application | The protocols apps use to talk (HTTP, DNS, SSH…) |
| 3. Transport | TCP sessions and UDP datagrams for the apps above |
| 2. Internet | Addressing, packaging and **routing** (IP) |
| 1. Link | Putting packets onto the actual medium (cable, Wi-Fi) |

In one line: **IP gets the packet to the right machine, and TCP makes sure the data arrives complete and in order.** TCP/IP doesn't care whether the medium underneath is ethernet, Wi-Fi or fibre, which is a big reason it took over.

## 2. The network layer (Layer 3)

Packets usually can't go straight to the receiver, so they hop **node to node** (router to router) until they arrive. Layer 3 does two jobs:

- **Logical addressing:** giving every host an IP address.
- **Routing:** choosing the path, using **routing tables**.

Routers in the middle only look at Layer 3. They read the destination IP, pick the next hop and pass the packet on without opening the layers above.

Main protocols here: **IPv4 / IPv6**, **IPsec** (encrypted IP), **ICMP** (what `ping` uses), **IGMP** (multicast groups), and the routing protocols **RIP** and **OSPF**.

## 3. IP addresses vs MAC addresses

HTB's postal analogy works well:

- **IP address** = the street address and district of the building. It gets data to the right *network* anywhere in the world.
- **MAC address** = the exact floor and flat. It gets data to the right *device* on the local network.

A MAC address alone only works inside one local network. To reach anything further away you need IP.

### IPv4 structure

An IPv4 address is **32 bits**, written as **4 octets** (8 bits each, 0–255) in dotted decimal:

```
192     .168     .12      .160
11000000.10101000.00001100.10100000
```

Every address has a **network part** (which network) and a **host part** (which device on it). The **subnet mask** decides where one ends and the other starts.

Ranges worth memorising, the **private** addresses (RFC 1918) that you'll see inside every home, office and HTB lab:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | `10.0.0.0/8` |
| 172.16.0.0 – 172.31.255.255 | `172.16.0.0/12` |
| 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` |

And `127.0.0.1` is **localhost**, the machine itself (from the `netstat` lesson in Linux Fundamentals).

## 4. Subnetting, step by step

**Subnetting** means splitting a range of addresses into smaller networks. That's how the network segmentation from Part 1 is actually done.

For any subnet you want five things: the **network address**, the **broadcast address**, the **first host**, the **last host** and the **number of hosts**.

### The module's example: `192.168.12.160/26`

`/26` means the first **26 bits are the network part**, leaving **32 − 26 = 6 bits** for hosts.

```
IP:    11000000.10101000.00001100.10|100000   192.168.12.160
Mask:  11111111.11111111.11111111.11|000000   255.255.255.192
                                    ^ network | host
```

1. **Mask:** 26 ones = `255.255.255.192` (the last octet is `11000000` = 128 + 64 = 192).
2. **Block size:** 2⁶ = **64 addresses** per subnet, so the subnets start at .0, .64, .128, .192.
3. **Which block is .160 in?** It's between 128 and 191, so:
   - **Network address** (host bits all 0) = `192.168.12.128`
   - **Broadcast address** (host bits all 1) = `192.168.12.191`
   - **First host** = network + 1 = `.129`
   - **Last host** = broadcast − 1 = `.190`
   - **Usable hosts** = 64 − 2 = **62**

The network and broadcast addresses can't be given to a host, which is why you always subtract 2.

**Why it matters:** if the source and destination have the **same network address**, the packet is delivered directly. If not, it goes to the **default gateway** (the router) to be routed elsewhere.

### The shortcut I use

```
block size = 256 − (last non-255 octet of the mask)
/24 → 256   /25 → 128   /26 → 64   /27 → 32   /28 → 16   /29 → 8   /30 → 4
```

### Splitting a network (practice example, not the lab's numbers)

Say you need to split **`172.16.5.0/26`** into **4 subnets**:

1. 4 subnets = 2², so **borrow 2 bits**: /26 → **/28**.
2. A /28 has a block size of **16**.
3. Count up in 16s from the start:

| Subnet | Network | First host | Last host | Broadcast |
|---|---|---|---|---|
| 1st | 172.16.5.0 | .1 | .14 | .15 |
| 2nd | 172.16.5.16 | .17 | .30 | .31 |
| 3rd | 172.16.5.32 | .33 | .46 | .47 |
| 4th | 172.16.5.48 | .49 | .62 | .63 |

Each broadcast is just the next network address minus 1.

### The lab questions (no answers)

All four use the same `/27` network, so apply the steps above:

- **Decimal mask for a /27:** write 27 ones, then convert the last octet to decimal.
- **Broadcast of the /27:** block size for /27, then network + block − 1.
- **Split it into 4 subnets:** borrow 2 bits, find the new block size, list the subnets like the table above, and read off the row you need. Watch whether the question asks for the **network** or the **broadcast** address.

## 5. MAC addresses and ARP

A **MAC address** is **48 bits (6 octets)** written in hex, e.g. `DE:AD:BE:EF:13:37` (also written `DE-AD-BE-EF-13-37` or `DEAD.BEEF.1337`). It's the **physical address** of a network interface: ethernet (IEEE 802.3), Wi-Fi (802.11) or Bluetooth (802.15).

- The **first 3 octets** are the **OUI**, which identifies the manufacturer. You can look it up to tell what kind of device something is.
- MACs are set at the factory but **can be changed** (spoofed), at least temporarily. So MAC filtering on Wi-Fi isn't real security.

### ARP: turning an IP into a MAC

**ARP (Address Resolution Protocol)** connects Layer 3 to Layer 2. To send to `192.168.1.5` on the LAN, your machine needs that host's MAC:

1. **ARP request** (broadcast to everyone): *"Who has 192.168.1.5? Tell me at my MAC."*
2. **ARP reply** (sent directly back): *"192.168.1.5 is at aa:bb:cc:dd:ee:ff."*
3. Your machine caches the answer (`ip neigh` or `arp -a` shows the cache).

**Security angle:** ARP has **no authentication**. Any device can send a fake reply saying *"the gateway's IP is at my MAC"*, and victims will send their traffic through the attacker. That's **ARP spoofing**, the classic Layer 2 man-in-the-middle attack mentioned in Part 1.

## 6. IPv6

IPv4 has only about 4.3 billion addresses, which ran out long ago. **IPv6** is **128 bits**, written as 8 groups of hex:

```
2001:0db8:0000:0000:0000:0000:0000:0001
2001:db8::1          ← same address, shortened
```

Shortening rules: drop leading zeros in each group, and replace **one** run of all-zero groups with `::`.

| | IPv4 | IPv6 |
|---|---|---|
| Size | 32-bit | 128-bit |
| Written as | Dotted decimal | Hex groups with `:` |
| Auto-configuration | DHCP | SLAAC (or DHCPv6) |
| NAT needed? | Usually | Not designed to need it |
| Broadcast | Yes | **No** (uses multicast instead) |

Hosts usually have **several IPv6 addresses** at once, and IPv4 and IPv6 often run side by side (**dual stack**).

**Security angle:** many networks are configured carefully for IPv4 while IPv6 is left on by default and forgotten. A firewall that only filters IPv4 can be bypassed over IPv6.

## 7. Key terminology and common protocols

The terminology section is a long glossary: WEP, SSH, FTP, SMTP, HTTP and many more. HTB's advice is to come back to it often and add to it as you learn new protocols, so I'm keeping my own copy.

The two transport protocols everything else is built on:

| | TCP | UDP |
|---|---|---|
| Connection | **Connection-oriented** (3-way handshake first) | **Connectionless** (just sends) |
| Reliability | Retransmits lost data, keeps order | No guarantees |
| Speed | Slower, more overhead | Faster |
| Used for | Web, SSH, email, file transfer | DNS, streaming, gaming, VoIP |

The **three-way handshake**: client sends **SYN** → server replies **SYN-ACK** → client sends **ACK**, and the connection is open. When you load a web page, the HTTP request and the HTML response both travel over that TCP connection.

Ports I'm memorising now, because they show up in every scan:

| Port | Service | Port | Service |
|---|---|---|---|
| 21 | FTP | 110 / 143 | POP3 / IMAP |
| 22 | SSH | 139 / 445 | SMB |
| 23 | Telnet | 443 | HTTPS |
| 25 | SMTP | 3306 | MySQL |
| 53 | DNS | 3389 | RDP |
| 80 | HTTP | 5900 | VNC |

## Cheat sheet

```text
IP = which network (L3, routed) · MAC = which device on the LAN (L2)
Private: 10.0.0.0/8 · 172.16.0.0/12 · 192.168.0.0/16 · localhost 127.0.0.1
Host bits = 32 − prefix · addresses = 2^host bits · usable = that − 2
Block size = 256 − mask octet  (/26=64, /27=32, /28=16, /29=8)
Network = host bits all 0 · Broadcast = host bits all 1
Split into 2^n subnets → borrow n bits
ARP: "who has IP?" broadcast → reply with MAC (no auth → spoofable)
IPv6: 128-bit hex, :: compresses zeros, no broadcast
TCP: SYN → SYN-ACK → ACK · UDP: fire and forget
```

*Introduction to Networking: about 62% done. Next: the rest of common protocols, wireless networks, VPNs and vendor-specific info.*

— Tides
