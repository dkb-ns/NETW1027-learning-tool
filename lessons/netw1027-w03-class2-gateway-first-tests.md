# NETW 1027 — Router/Gateway + First Connectivity Tests

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Introduction to Networking and Security

# Router/Gateway + First Connectivity Tests

**Week 3 continuation:** We are continuing from “What happens at a router?” with a client-support focus: the gateway, the client connectivity path, IP clues, `ipconfig`, `ping`, and evidence-first troubleshooting.

**Powered by AI • instructor reviewed.** Some explanations and visuals were created with AI support and reviewed by the instructor. Course expectations are based on the instructor’s lesson and official NETW 1027 outcomes.

## Today’s course-safe plan

We are staying close to NETW 1027: client connectivity, IP clues, the default gateway, visible connection points, and first troubleshooting tests.

| Time | Focus |
| --- | --- |
| 8:30–8:40 | Reset where we stopped: router/gateway in plain English |
| 8:40–9:05 | Gateway = path out of the local network |
| 9:05–9:35 | Client connectivity chain + quick draw.io path activity |
| 9:35–9:50 | Break 1 |
| 9:50–10:30 | `ipconfig`: read IPv4, subnet mask, gateway and DNS as clues |
| 10:30–10:45 | `ping`: closest-to-farthest reachability tests |
| 10:45–11:00 | Break 2 |
| 11:00–11:25 | Mini-cases + evidence-first troubleshooting |
| 11:25–11:30 | Exit ticket + next-class bridge |

## 1. Where we stopped: router / gateway

A router or default gateway connects the local network to other networks. For this course, keep the idea practical:

Device

→

Local network

→

Router / Gateway

→

Internet

→

Service

**Support-level explanation:** the gateway receives traffic from the local network, checks the destination IP address, and forwards the traffic toward another network when needed.

## 2. What we keep today — and what we park

### Keep / practise now

- IPv4 address as a device clue
- Source and destination IP idea
- Default gateway as the path out
- DNS as a name-lookup clue
- `ipconfig` and `ping` as first tests

### Park for later / second semester

- OSI model
- Switch forwarding internals
- MAC address tables
- VLANs and trunks
- Route-table configuration
- Cisco command-line configuration

## 3. The client connectivity chain

When a user says “the Internet is down,” follow the path instead of guessing.

PC / Device

→

Wi‑Fi / Ethernet

→

Local network

→

Gateway

→

Internet path

→

Service

**Support habit:** test from close to far unless the symptom clearly points to one service. “Close” means the device, cable/Wi‑Fi, IP settings and gateway. “Far” means the Internet path, DNS name and service.

Visual reference: identify the client, local connection point, gateway/router, and path toward the Internet.

## 4. Activity: draw the path in draw.io

Create a **simple support diagram**. The goal is not a perfect network diagram.

1. Open the draw.io website.
2. Draw five boxes: **Your device**, **Local connection**, **Gateway/router**, **Internet path**, and **Service/site**.
3. Connect the boxes with arrows.
4. Answer: *“Where would I start if one student cannot browse?”*

## 5. First clue: IP settings

A client needs usable network settings before it can reach other networks.

| Field | Question it helps answer |
| --- | --- |
| **IPv4 address** | Who am I on this network? |
| **Subnet mask** | What local network am I part of? |
| **Default gateway** | Where do I send non-local traffic? |
| **DNS servers** | Who translates names into IP addresses? |

IPv4 visual review. Today we use the address as a troubleshooting clue; subnetting depth comes later.

## 6. Command demo: ipconfig

**Observation only today.** Do not change network settings.

```
C:\> ipconfig

IPv4 Address . . . . . . . : 192.168.1.25
Subnet Mask  . . . . . . . : 255.255.255.0
Default Gateway . . . . .  : 192.168.1.1

C:\> ipconfig /all
DNS Servers . . . . . . .  : 192.168.1.1
```

Ask after each field: Does the device have an IPv4 address? Is there a default gateway? Is DNS listed? Does anything look missing or obviously wrong?

### Student exercise: read your own IP clues

1. Open Command Prompt or PowerShell.
2. Run `ipconfig`.
3. Privately identify your IPv4 address and default gateway.
4. If comfortable, run `ipconfig /all` and find the DNS servers.
5. Submit only: **“I found it”** or **“I need help.”**

Do not post screenshots or full IP details in public chat.

## 7. Ping: can I reach the next place?

`ping` is not the whole answer, but it is a useful reachability test.

| Test | What are we asking? |
| --- | --- |
| `ping 127.0.0.1` | Can my local network stack respond? |
| `ping <default gateway>` | Can I reach the router/gateway on my LAN? |
| `ping 8.8.8.8` | Can I reach outside by IP? |
| `ping google.ca` | Can I reach outside by name? |

**Test closest first.** Move farther only after the closer test makes sense. Some networks block ping, so a result is evidence rather than absolute proof.

## 8. What does the result suggest?

| Observation | Possible clue |
| --- | --- |
| 127.0.0.1 fails | Local device/network-stack issue |
| Gateway fails | Local Wi‑Fi/Ethernet/gateway-path issue |
| 8.8.8.8 fails, but gateway works | Router/ISP/upstream clue |
| 8.8.8.8 works, but google.ca fails | DNS/name-resolution clue |
| Only one website fails | Service/site-specific clue |

**Evidence first:** do not “fix” first. Observe, test, record what happened, then decide on the next reasonable step.

## 9. Mini-case: laptop cannot browse

**Case:** “Teams works on my phone, but my laptop cannot open any websites.”

1. What questions would you ask first?
2. What would you check before running commands?
3. Which command gives IP/gateway/DNS clues?
4. What result would point toward DNS?
5. What result would point toward the local connection?

**Pair time:** 8 minutes • **Debrief:** 5 minutes

## 10. Support checkpoints you can actually see

This prepares us for physical networking without getting into switch internals.

- Is the Ethernet cable connected?
- Is the Wi‑Fi connected to the expected network?
- Is the gateway/router powered on?
- Are link lights present?
- Can another device on the same network connect?

**Observe first. Then test.**

## 11. Activity: choose the first reasonable test

| Symptom | First reasonable check / clue |
| --- | --- |
| One wired PC has no link light. | Check cable, port and link light before commands. |
| Laptop has an IPv4 address but no default gateway. | Read IP settings; gateway clue. |
| Gateway ping works, but 8.8.8.8 fails. | Possible router/ISP/upstream issue. |
| 8.8.8.8 works, but google.ca fails. | DNS/name-lookup clue. |
| Only Brightspace is slow. | Service/site-specific clue. |

## 12. Document evidence before changing settings

### Weak note

“Internet broken. Tried stuff. Still not working.”

### Useful note

“One laptop affected. Wi‑Fi connected. ipconfig shows IPv4 and gateway. Gateway ping succeeds. 8.8.8.8 succeeds. google.ca fails. Suspect DNS/name resolution.”

**Good troubleshooting is also good communication.**

## 13. Capstone recap: one web request

PC

→

Wi‑Fi / Ethernet

→

Local network

→

Gateway

→

Internet

→

Service

IP address = source/destination clueGateway = path outDNS = name → IP cluePing = reachability clueNotes = record evidence

**Not needed today:** switch MAC tables, VLANs, Cisco CLI, or router configuration.

## Exit ticket

1. What does a default gateway do in plain English?
2. Which command shows your IPv4 address and default gateway?
3. What does `ping` test?
4. What would you record before changing settings?
5. What still feels fuzzy?

## Next class

We keep building the physical/local-network picture: **NICs, cables, Wi‑Fi, and switches as connection points**. The client-support question remains: *“Why can’t this device connect?”*

**Powered by AI • instructor reviewed.** Use the page as a study reference, but follow the instructor’s in-class explanations, demonstrations and current course directions.
