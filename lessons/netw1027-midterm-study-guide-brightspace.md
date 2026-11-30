# NETW 1027 Midterm Study Guide

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Midterm Review

# Midterm Study Guide

What the midterm will focus on, what you should be able to recognize or explain, and what you do **not** need to study.

**Midterm focus:** This is a client-support networking course. Expect multiple-choice questions that ask you to recognize concepts, interpret simple Windows/network evidence, and choose the most reasonable explanation or troubleshooting direction.

## 1. Networking fundamentals

Study

- What a network is and why devices need connectivity.
- LAN vs WAN — local network compared with networks beyond the LAN.
- Basic star-style topology: several devices connect back to a central switch/AP/router.
- Client, NIC, switch, access point, router/default gateway, DHCP and DNS — know each job in plain English.
- Local vs remote destination: local traffic stays on the LAN; remote traffic normally goes toward the default gateway.
- Basic packet idea: traffic has a source IP and a destination IP.

## 2. Windows network information and first tests

High priority

Know what these commands are for and what their results can suggest:

- `ipconfig` / `ipconfig /all` — identify IPv4 address, subnet mask, default gateway, DNS server and DHCP information.
- `ping 127.0.0.1` — basic loopback/local TCP/IP test.
- `ping <default gateway>` — tests reachability toward the local router/gateway.
- `ping 8.8.8.8` or another known IP — evidence of IP reachability beyond the local network.
- `ping google.ca` or another hostname — combines IP reachability with name resolution.
- `nslookup hostname` — queries DNS for a name.

**Think in evidence:** If the gateway works, a known Internet IP works, but a hostname fails, DNS/name resolution becomes a likely area to investigate.

## 3. Physical networking

### Media and connection points

- Wired Ethernet, fibre and wireless — basic purpose and common use.
- NIC / network adapter.
- Link/activity lights as physical clues.
- Patch cord, wall jack and building/horizontal cable.
- Patch panel vs switch.

### Follow the path

**PC → patch cord → wall jack → building cable → patch panel → patch cord → switch**

A patch panel is passive. A switch is a powered device that provides LAN connectivity.

### Cabling and connectors — basic recognition

- Cat5e, Cat6 and Cat6A — recognize them as twisted-pair Ethernet cabling categories.
- UTP vs shielded twisted-pair at a basic level.
- RJ45-style Ethernet plug / keystone jack — know their purpose.
- T568A/T568B — know that they are wiring standards; you do **not** need to memorize the colour order.
- Fibre connector names LC, SC, ST and FC — basic purpose/recognition only.
- Single-mode vs multimode fibre — basic distinction only.

### Common tools — awareness level

| Tool | What you should know |
| --- | --- |
| Cable / wiremap tester | Checks conductor connections and common wiring faults. |
| Tone generator + probe | Helps trace or locate an unknown isolated cable. |
| TDR-capable tester | Can estimate cable length or distance to certain faults. |
| Crimper | Attaches a compatible modular plug to cable. |
| Punchdown tool | Seats conductors into jacks or patch-panel terminations. |
| Certification tester | Tests whether installed cabling meets a cabling performance standard; a simple continuity PASS is not the same as certification. |

## 4. Bandwidth, throughput and performance

- **Bandwidth** = potential capacity of a connection.
- **Throughput** = actual data successfully moving.
- **Latency** = delay, usually measured in milliseconds (ms).
- **Jitter** = variation in latency over time.
- Link speed is not the same thing as an Internet speed-test result.
- Mbps/Gbps use bits; MB/GB use bytes.
- **8 bits = 1 byte.** Example: 100 Mbps is roughly 12.5 MB/s before overhead and real-world limits.
- A 1 Gbps local Ethernet link does not guarantee 1 Gbps Internet throughput.

## 5. IPv4 addressing

High priority

- An IPv4 address has four octets.
- Each octet ranges from 0 to 255.
- Basic binary place-value idea used in class.
- Understand the bridge between `255.255.255.0` and `/24`.
- At a support level, understand what the subnet mask/CIDR prefix helps the client determine.
- Recognize whether an address is private, public, APIPA/link-local or loopback.

### Private IPv4 ranges — know these

| Range | Meaning |
| --- | --- |
| `10.0.0.0/8` | Private IPv4 |
| `172.16.0.0 – 172.31.255.255` | Private IPv4 |
| `192.168.0.0/16` | Private IPv4 |
| `169.254.x.x` | APIPA / IPv4 link-local clue |
| `127.0.0.1` | Loopback / local device |

**Common trap:** Not every 172.x.x.x address is private. Only 172.16.x.x through 172.31.x.x are in the private range.

### NAT — support-level understanding

- Your client can use a private IPv4 address on the LAN while the Internet sees a public IPv4 address.
- NAT commonly occurs at the router/firewall boundary between the private LAN and another network.
- You do not need to configure NAT on the midterm.

## 6. DHCP

- DHCP = Dynamic Host Configuration Protocol.
- DHCP automatically supplies client network configuration.
- Common values: IPv4 address, subnet mask, default gateway and DNS server.
- Dynamic configuration vs static/manual configuration.
- Lease concept — the address is normally assigned for a period of time.
- DORA at a recognition level: Discover, Offer, Request, Acknowledge.
- `ipconfig /all` can show whether DHCP is enabled and which DHCP server supplied the settings.
- An APIPA address can be a clue that a client did not receive a normal DHCP configuration.

## 7. DNS

- DNS = Domain Name System.
- Main idea: DNS helps turn hostnames into address information.
- DNS, DHCP and the default gateway are different jobs.
- A record = IPv4 address.
- AAAA record = IPv6 address.
- CNAME = alias; awareness level only.
- A client normally asks a DNS resolver for an answer.
- `nslookup` queries DNS.
- `ipconfig /displaydns` shows cached DNS information; know the idea of caching, not detailed cache analysis.
- If IP connectivity works but names fail, DNS becomes a likely area to investigate.

## 8. What is NOT on the midterm

**Do not spend study time memorizing these:**

- OSI layer names/numbers or TCP/IP layer memorization.
- Cisco IOS commands.
- VLANs, trunks, switch MAC-address tables or routing protocols.
- Advanced subnetting, VLSM or subnet-design calculations.
- Packet-capture analysis.
- Detailed DNS hierarchy (root/TLD/authoritative server mastery).
- MX, NS, PTR and TXT record memorization.
- T568A/T568B colour-order memorization.
- Professional cable-certification measurements/specifications.
- Packet Tracer configuration tasks.
- IPv6 configuration or calculations unless separately announced by the instructor.

## 9. What the questions will look like

Expect a mix of straightforward knowledge questions and short support scenarios.

Example style: device role

Which device normally moves traffic between your LAN and another network?

You should know the job of the router/default gateway.

Example style: address clue

A Windows PC has an address beginning with 169.254. What is the most reasonable interpretation?

You should recognize APIPA as a clue that normal IPv4 configuration was not received.

Example style: troubleshooting evidence

A PC can reach 8.8.8.8 but cannot resolve a website hostname. Which service should be investigated?

You should connect this evidence with DNS/name resolution.

Example style: physical networking

Which component is passive: a patch panel or a network switch?

You should understand the physical path and the role of each component.

Example style: performance

What is the difference between bandwidth and throughput, or between Mbps and MB/s?

## 10. Best way to study

### Review your course materials

- Review the Brightspace pages and PowerPoints from the beginning of the course through DHCP and DNS.
- Pay special attention to recap slides, tables, diagrams and troubleshooting examples.
- Review the physical-network and cabling diagrams.

### Practise reading evidence

- Run `ipconfig /all` and identify the active adapter.
- Identify IPv4, mask, gateway, DHCP server and DNS server.
- Practise the ping sequence and explain what each test is checking.
- Run `nslookup` and identify whether a DNS answer was returned.

**If you can explain the “why” behind the evidence, you are in good shape.** The midterm is not intended to test advanced network engineering. It tests whether you understand the basic network path and can recognize common client-connectivity clues.

NETW 1027 • training campus • AI-generated learning material, instructor reviewed
