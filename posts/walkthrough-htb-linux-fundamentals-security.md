Sections 23–27 of HTB **Linux Fundamentals**. The module moves from running a system to **protecting** one: containers, network configuration, remote desktop, hardening and firewalls. There were no lab questions in this chunk, so it's all notes.

## 1. Containerization: Docker and LXC

Containers run apps in **isolated environments** that share the host's **kernel**. That's the key difference from a virtual machine, which runs a whole OS of its own.

| | Virtual machine | Container |
|---|---|---|
| Includes | Full guest OS + kernel | Just the app + its libraries |
| Size / startup | GBs, minutes | MBs, seconds |
| Isolation | Strong (separate kernel) | Lighter (shared kernel) |

HTB's analogy: instead of building a new stage for every band at a concert (a VM), you give each band a portable **stage pod** that all sit on the same main stage (the host).

```bash
docker run hello-world          # test the install
docker ps                       # running containers
docker images                   # downloaded images
docker exec -it <id> bash       # shell inside a container
```

The install script adds the user to the `docker` group (`usermod -aG docker htb-student`) so they can run Docker without `sudo`.

**Security angle:** being in the `docker` group is effectively **root**. A user in it can start a container that mounts the host's whole filesystem and edit anything. On a pentest, `id` showing `docker` (or `lxd`) is a classic privilege-escalation find.

## 2. Network configuration

Pentesters need to configure interfaces, IPs and routes, and to understand **TCP/IP, DNS and DHCP**.

```bash
ip a                     # interfaces and IPs (modern ifconfig)
ip route                 # routing table
sudo ip link set eth0 up # bring an interface up
cat /etc/resolv.conf     # DNS servers
ping / traceroute / dig  # troubleshoot connectivity and DNS
```

**Network Access Control (NAC)** models:

| Model | Who decides access |
|---|---|
| **DAC** (Discretionary) | The **owner** of the resource (normal Linux file permissions) |
| **MAC** (Mandatory) | The **OS** enforces policy and owners can't override it (SELinux, AppArmor) |
| **RBAC** (Role-Based) | Your **role** (admin, dev, guest…) |

AppArmor ties back to Day 3: the `snapd.apparmor` service was loading MAC profiles.

## 3. Remote desktop: RDP vs VNC

| | RDP | VNC |
|---|---|---|
| Mainly on | Windows | Linux (cross-platform) |
| Default port | 3389 | 5900+ |

HTB's analogy: RDP is a key made for Windows buildings, and VNC is a universal key that's mostly used on Linux ones. Linux graphics run on **X11** (the X server). Our Pwnbox is a VNC session, which is why the tab says `[VNC config]`.

**Security angle:** VNC often runs with **weak or no passwords** and without encryption. Tunnel it over SSH (`ssh -L 5901:localhost:5901 user@host`) instead of exposing it to the network.

## 4. Linux security: hardening basics

The checklist from this section:

- **Patch everything:** `apt update && apt dist-upgrade`
- **Firewall:** restrict traffic in and out with `iptables`, `ufw` or `nftables`
- **SSH:** turn off password login (use keys) and set `PermitRootLogin no`
- **Least privilege:** don't work as root, and give users only the specific commands they need in `sudoers`, not full sudo
- **fail2ban:** bans IPs after too many failed logins, which stops brute-force attacks
- Extra layers: **SELinux / AppArmor** (MAC), audit logs, remove unused services

As an attacker, flip each point around. Every missing item on this list is a possible way in.

## 5. Firewall setup: iptables

iptables configures **Netfilter**, the firewall built into the Linux kernel. It replaced the older `ipchains` and `ipfwadm` back in kernel 2.4 (2000).

A rule is **chain + matches + target**:

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
#             │  │     │      │          └ target: what to do (ACCEPT / DROP / REJECT)
#             │  │     │      └ match: destination port 22
#             │  │     └ match: protocol TCP
#             │  └ chain: incoming traffic
#             └ -A = append rule to the chain
```

| Match | Means |
|---|---|
| `-p tcp/udp/icmp` | Protocol |
| `--dport` / `--sport` | Destination / source port |
| `-s` / `-d` | Source / destination IP |
| `-m state --state ESTABLISHED,RELATED` | Allow replies to connections you made |
| `-m multiport --dports 80,443` | Several ports at once |
| `-m string --string "x"` | Packets that contain a string |

**Chains:** `INPUT` (traffic into the host), `OUTPUT` (traffic out), `FORWARD` (traffic routed through the host). **Rules are checked top to bottom, and the first match wins**, so order matters. A common setup is to allow what you need, then drop everything else.

```bash
sudo iptables -L -n -v --line-numbers   # list rules
sudo iptables -D INPUT 3                # delete rule #3
```

## Cheat sheet

```bash
docker ps / images / exec -it <id> bash
id                              # in docker/lxd group? = root path
ip a ; ip route ; dig <domain>
apt update && apt dist-upgrade  # patch
grep -i "PermitRootLogin\|PasswordAuthentication" /etc/ssh/sshd_config
sudo iptables -L -n -v          # view firewall rules
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

*Linux Fundamentals: 100% done. Wrap-up: [Logs, Solaris & Shortcuts](/post?slug=walkthrough-htb-linux-fundamentals-logs).*

— Tides
