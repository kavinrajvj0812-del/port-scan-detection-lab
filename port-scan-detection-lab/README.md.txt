# Port Scan Detection Lab

## Project Overview
This project demonstrates basic reconnaissance detection using Nmap scanning and Wireshark packet analysis in a controlled and safe environment.

---

## Objective
To understand how port scanning works and analyze TCP SYN packet behavior associated with reconnaissance activity.

---

## Tools Used
- Nmap
- Wireshark
- Windows OS

---

## Scan Target
- scanme.nmap.org (Official safe practice target from Nmap)

---

## Nmap Commands Used

### Basic Scan
```bash
nmap scanme.nmap.org
```

### SYN Scan
```bash
nmap -sS scanme.nmap.org
```

---

## Packet Analysis
Traffic was captured using Wireshark while running Nmap scans.

Filter used:
```text
tcp.flags.syn == 1
```

The capture showed multiple TCP SYN packets targeting several ports rapidly.

---

## Detection Logic

If a single source IP sends TCP SYN packets to multiple ports within a short time period, it may indicate possible port scanning or reconnaissance activity.

---

## Findings
- Observed SYN packet behavior
- Identified rapid port targeting patterns
- Understood reconnaissance detection concepts

---

## Screenshots
Add screenshots of:
- Nmap scan output
- Wireshark capture
- SYN packet filtering

---

## Learning Outcome
This project helped in understanding:
- TCP/IP networking
- Port scanning
- Packet analysis
- Reconnaissance detection
- SOC analyst fundamentals