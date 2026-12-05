# Nmap home Wi-Fi scan — simple notes (5 Dec 2026)

Written from today's own scan and questions, in simple English, so you can revise it later.
All numbers below are from your own PC and Wi-Fi today.

## 1. What Nmap is

Nmap is a tool that asks devices on a network which doors are open.

- A **port** is like a door on a device.
- **Open** means a program (a service) is sitting at that door, waiting for a connection.
- **Closed** means nothing is there. Nobody can connect through that door.
- Nmap only checks if the door is open. It does not see who is using it right now.

Example: a shop with its door open does not mean a customer is inside. It means
the shop is ready if someone comes.

## 2. What we did today, step by step

1. **Installed Nmap 7.993** from nmap.org, with Npcap 1.90 (the driver that lets
   Nmap send packets) and Zenmap (the picture version of Nmap).
2. **Checked it works:** `nmap --version` showed 7.993.
3. **Ping scan of the whole Wi-Fi:** `nmap -sn 192.168.1.0/24`
   - `-sn` means ping scan: only find which devices are there, do not scan ports yet.
   - `192.168.1.0/24` means 256 addresses, from .0 to .255.
   - It took about 15 seconds and found **3 devices**.
4. **Confirmed your PC:** `ipconfig` showed your IPv4 address is **192.168.1.7**.
   Your address changed from .19 to .7. That is normal — DHCP gives a new one sometimes.
5. **Port scan of the router:** `nmap 192.168.1.1` — checked the 1000 most common ports.
6. **Port scan of the phone:** `nmap 192.168.1.3` — checked the same 1000 ports.
7. **Same ping scan in Zenmap:** picked "Ping scan" and clicked Scan. It showed
   **5 devices**, not 3, because two more phones had woken up.

## 3. Your Wi-Fi map today

| Address | Device | Open ports |
|---|---|---|
| 192.168.1.1 | Router (ZTE) | 4 open: 23, 53, 80, 443 |
| 192.168.1.3 | Phone | 0 open |
| 192.168.1.11 | Phone | not port-scanned |
| 192.168.1.21 | Phone | not port-scanned |
| 192.168.1.7 | Your PC | this was the machine doing the scan |

The other 251 addresses in the /24 had no device, so nothing answered. That is normal.
A home has only a few devices.

## 4. The router's 4 open ports — what they are

- **53, DNS:** normal. The router answers name lookups (turning names like
  facebook.com into addresses).
- **80, HTTP and 443, HTTPS:** normal. This is the router settings page — how you
  open 192.168.1.1 in a browser.
- **23, Telnet:** the one to notice. Telnet is old and sends passwords in clear
  text, with no encryption. Many ISP routers leave it open. Never log in through
  it — use the web page instead.

996 of the 1000 ports on the router are closed, which is good.

## 5. Why only one phone showed at first

Phones sleep. When the screen is off, the phone puts Wi-Fi to sleep and stops
answering Nmap, so it does not show — even though it is still connected.

The phone that showed (.3) was awake at that moment. Later, in Zenmap, .11 and
.21 appeared too, once they woke up. Test: turn a phone's screen on and scan again,
and it should appear.

How we know which device is which:

- **Router (.1):** `ipconfig` shows Default Gateway 192.168.1.1 — the gateway is
  the router, by definition. Its MAC starts 18:B0:A4, maker ZTE. Its open ports
  (53, 80, 443) are router work.
- **Your PC (.7):** `ipconfig` on your PC showed 192.168.1.7 — direct proof.
  Nmap shows your own machine with no MAC and no time.
- **Phones (.3, .11, .21):** MAC shows Unknown, because modern phones use a random
  MAC for privacy. They appear and disappear as they wake and sleep. .3 has zero
  open ports — a phone runs no services that listen.
- To be 100% sure of a device name, open the router page at 192.168.1.1 — it lists
  device names like Galaxy or iPhone.

## 6. What 0 open ports means

A phone with 0 open ports means no program on it is listening. Nobody can connect
to it. It can still answer "I am here" to a ping, but there is no door to walk through.

A phone is built like that on purpose: it only makes connections out, to apps and
the internet. It accepts nothing in.

Open is not automatically bad. 80 and 443 on your router are meant to be open —
that is how you manage it. The question is always: what service is it, and is it
safe and needed? Telnet 23 is open and unsafe — that is the bad combination.

## 7. Attacker vs SOC analyst — same scan, different question

Same tool, same output. The difference is what each one does with it.

**Attacker — "How do I get in?"**
- 23 Telnet: "Old, no encryption. Let me try default passwords like admin/admin."
- 80, 443 web page: "What version is it? Any known bug? Is there a login page?"
- 53 DNS: "Can I trick it, redirect users to a fake site?"
- Then he goes deeper: a version scan to learn the exact software, searches for
  known bugs in that version, then tries to break in.

**SOC analyst — "What should be here, and what is weak?"**
- 23 Telnet: a red flag. "This should not be open. Close it or replace it with SSH."
- 80, 443: expected on a router, fine — but check the password is strong and the
  firmware is updated.
- 53: expected, fine.
- His goal is to defend: find the weak doors before the attacker does, close what
  is not needed, update what is, and watch for scans. A scan from an unknown IP is
  itself a warning sign — that is Practice 6.

## 8. The DNS hijack chain (from today's questions)

This is the attack we traced from the open ports:

1. Attacker sees 80/443 open, so he knows the router page is there. He opens
   192.168.1.1 and tries passwords (admin/admin, or the default). Same for Telnet 23.
2. Once logged in, he changes the DNS setting — inside the router page, in the
   network/internet settings (WAN / Internet Settings / DHCP/DNS). It is not in the
   Wi-Fi settings. He puts his own server's address there.
3. A user types a real site name, like facebook.com. The router asks the attacker's
   DNS server, which gives the address of his fake site, not the real one.
4. The browser opens the fake login page. It looks exactly like the real one.
5. The user types their password. The attacker gets it.
6. The fake page sends the user to the real site, so nothing looks wrong.

Two limits to remember:

- The open port is only the way in. The weak password is what lets him through.
  A strong router password, changed from the default, stops step 1 — and the whole
  chain stops with it.
- The fake page itself lives on the attacker's own server. The open port does not
  deliver it.

And most fake-login attacks do not need the router at all: the attacker just sends
a link by SMS or email, and the victim clicks it.

## 9. Ranges — how big is a scan?

The number after the slash tells you how big the range is. Smaller number, bigger range.

- `192.168.1.1` — 1 address, just the router.
- `192.168.1.0/24` — 256 addresses, .0 to .255. Your whole Wi-Fi. What we scanned.
- `192.168.1.0/16` — 65,536 addresses. A big company network.
- `10.0.0.0/8` — about 16 million addresses. A huge network.
- `0.0.0.0/0` — the whole internet, about 4 billion addresses.

You can also write it plainly: `nmap 192.168.1.1-50` scans .1 to .50 only.
Bigger means slower: our /24 took 15 seconds; the whole internet would take days,
so mass scanners split it into pieces.

Neighbours are NOT included in your /24 scan. Each Wi-Fi is a separate network with
its own password. Your scan only reaches your own router and devices — even if the
neighbour also uses 192.168.1.1, that is their router, not yours.

These addresses are NOT permanent. Your router gives them out by DHCP and they
change (your PC was .19, now .7). The network itself, 192.168.1.0/24, usually stays
the same but can be changed in the router settings.

## 10. Inside vs outside scanning

- **To scan 192.168.1.0/24, an attacker must be on that network** — on the Wi-Fi or
  plugged in. Private addresses like that only exist inside; they cannot be reached
  from the internet.
- **From the internet, he can scan a company's public IP from anywhere.** A website
  and public servers have public addresses, and anyone can Nmap those. That is the
  external scan. Most of it is automated: bots scanning thousands of public IPs at
  once, looking for any open door.
- **To scan, you need an IP first.** Nmap must know where to send the packets:
  an IP, a range, or a name (`nmap safeshieldx.com` — Nmap looks up the IP first).
  Attackers find IPs from a domain name, from public records of what a company owns,
  or by scanning big ranges blindly and seeing what answers.

How you know your router's address: `ipconfig` shows Default Gateway 192.168.1.1.
How someone knows a company's address: from public information — a domain name gives
a public IP through DNS. But that only gives the public address, not the internal
Wi-Fi addresses. The internal 192.168.x.x addresses are hidden from the internet.

## 11. How the Etqaan case maps to today's scan

The ransomware case from last week, in the same steps:

1. **Scan from the internet.** The attacker scanned from outside and found the
   company's public VPN (FortiGate). A VPN gateway is a public service, like a
   website. He did not need to be on their Wi-Fi — he just needed the public IP.
   He found it from DNS, or by mass-scanning for VPN ports like 443 and 10443.
   (We never learned exactly which way — the friend never confirmed that part.)
2. **Get in through the VPN.** He got in with a weak or stolen login, or an
   unpatched hole. The firewall was not active, so nothing blocked him. FortiGuard
   was blind and the event log was empty, so nobody saw him.
3. **Now he is inside.** Once through the VPN, he was inside the network, like being
   on the company Wi-Fi. From there he could scan the internal network the same way
   we scanned our /24 at home, and find the servers.
4. **RDP, the open port.** He found RDP, port 3389, open on the machines, and logged
   in as domain admin. 3389 open means remote desktop is waiting — and with the admin
   password he walked straight in. Note: he did NOT see RDP from outside; RDP was
   inside only. He found it after getting in through the VPN.
5. **The payload.** At 09:21 he ran et.exe, the Chaos locker, on at least 3 servers.
   Drives G and K encrypted, two more drives formatted. The ransom note came with
   the address redbtcx@aol.com.
6. **Why nobody stopped it:** no firewall, no FortiGuard, no logs. A SOC analyst
   would have seen the VPN login, the internal scan and the RDP logins — but only if
   logging was on. It was not.

Full chain: outside scan → VPN in → inside scan → RDP → payload.

One fix from today's questions: a VPN port being open is not the weakness — a VPN
must be open to work. The weakness is what protects it: a weak password, no MFA,
or unpatched software. In the Etqaan case we never learned if it was random scanning
or targeted. Both happen — mass scanning is automated, and Shodan lists VPNs too.

## 12. What is next

Practice 6 — spotting a port scan in Wireshark. Nmap is ready now, so the scan we
did today can be watched from the traffic side. Step 1 (already given in chat):
open Wireshark, pick Wi-Fi, and start a capture.

---
Sources: today's chat, 5 Dec 2026, 14:04–15:34 UTC — install and version check,
ping scan, router and phone port scans, Zenmap scan, and the question chain about
ports, DNS, ranges, inside/outside scanning and the Etqaan case.
