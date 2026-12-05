# Home Wi-Fi Scan

Date: 5 December 2026

## What I did

Installed Nmap 7.993 (with Npcap 1.90 and Zenmap) and scanned my own home Wi-Fi network.

- Ping scan `nmap -sn 192.168.1.0/24` found 5 hosts: router 192.168.1.1 (ZTE), my PC 192.168.1.7, and three phones (.3, .11, .21).
- Router port scan: 4 open ports out of 1000 — 23 (Telnet), 53 (DNS), 80 (HTTP), 443 (HTTPS).
- Phone scan: 0 open ports (normal — phones listen on nothing).

## Files

- `nmap-home-wifi-scan-notes.md` — full notes
- `nmap-home-wifi-scan-notes.pdf` — same notes as PDF
