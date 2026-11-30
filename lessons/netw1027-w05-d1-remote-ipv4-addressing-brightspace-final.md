# NETW 1027 Week 5 Day 1 — IPv4 Addressing for Client Support

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Introduction to Networking and Security • Week 5 • Remote class

# IPv4 Addressing for Client Support

Today we learn to read IPv4 information as troubleshooting evidence: address structure, basic binary, subnet masks, CIDR, subnet size, private ranges, APIPA, loopback, and what `ipconfig` can tell us.

Powered by AI • instructor reviewed

## Why this topic now?

The physical-tools lab is being deferred until the donated tools arrive. Today moves into the next Week 5 objective: IPv4 addressing and interpreting client-side network settings.

**Course focus**Support network-connected devices from the client perspective.

**Today**Read clues before changing settings.

## Three-hour class map

| Approx. time | Focus |
| --- | --- |
| 0:00–0:35 | IPv4 anatomy, valid addresses, why binary matters |
| 0:35–1:05 | Binary ↔ decimal practice |
| 1:05–1:20 | Subnet masks, CIDR and subnet size |
| 1:20–1:35 | Break |
| 1:35–2:10 | Private ranges, APIPA, loopback |
| 2:10–2:35 | Read your own `ipconfig` evidence |
| 2:35–2:50 | Break |
| 2:50–3:00+ | Mini-cases, checkpoint and exit ticket |

## 1. IPv4 address anatomy

An IPv4 address contains **32 bits**, written for people as **four decimal numbers** separated by periods. Each number is an **octet** containing 8 bits, so each octet can range from **0 to 255**.

GenAI visual: one IPv4 address = four 8-bit octets = 32 bits.

### Quick poll — valid IPv4 address or not?

Decide before reading the answer key.

| Address | Your prediction |
| --- | --- |
| `192.168.1.25` |  |
| `10.0.0.300` |  |
| `172.16.4.9` |  |
| `192.168.1` |  |
| `8.8.8.8` |  |
| `192.168.one.5` |  |

**Answer key:** Valid: `192.168.1.25`, `172.16.4.9`, `8.8.8.8`. Invalid: `10.0.0.300` (300 is above 255), `192.168.1` (only three octets), `192.168.one.5` (text is not an octet).

## 2. Why binary shows up in IPv4

Computers work with bits: **0** and **1**. We only need enough binary today to understand why octets range from 0–255, why subnet masks contain values such as 255, and why CIDR uses numbers such as `/24`.

**Place values for one 8-bit octet:**  
128   64   32   16   8   4   2   1

GenAI visual: a 1 means that place value is ON; a 0 means it is OFF.

**Example:** `11000000` turns on 128 and 64. Therefore **128 + 64 = 192**.

## 3. Hands-on binary ↔ decimal practice

### Part A — binary to decimal

Use the place values **128, 64, 32, 16, 8, 4, 2, 1**. Add only the values where the bit is 1.

| Binary octet | Your decimal answer |
| --- | --- |
| `00001010` |  |
| `11000000` |  |
| `10101000` |  |
| `00011001` |  |

**Answers:** 10, 192, 168, 25.

GenAI visual: work backward by choosing the bit values that add up to the decimal number.

### Part B — decimal to binary

Choose the place values that add up to the decimal number. Write all 8 bits.

| Decimal | Your 8-bit binary answer |
| --- | --- |
| 10 |  |
| 25 |  |
| 192 |  |
| 168 |  |

**Answers:** 10 = `00001010`; 25 = `00011001`; 192 = `11000000`; 168 = `10101000`.

**Support goal:** recognize what the bits mean. You do not need to become a binary calculator.

## 4. Subnet masks: the bridge from binary to CIDR

A subnet mask is also 32 bits. In a basic mask, consecutive 1s identify the **network portion** and the remaining 0s identify the **host portion**.

GenAI visual: `255.255.255.0` contains 24 network bits, so it can be written as `/24`.

**The key bridge:**  
`255` = `11111111`  
`0` = `00000000`  
  
So `255.255.255.0` contains **24 consecutive 1s** → **/24**.

## 5. Visualizing subnet size

Think of a subnet as the **size of a local network bucket**. The prefix length controls how many host addresses fit inside that subnet.

GenAI visual: a bigger prefix number means fewer host bits and therefore a smaller subnet.

**Bigger prefix number**  
`/24 → /26 → /28`  
smaller subnet, fewer hosts per subnet.

**Smaller prefix number**  
`/28 → /24 → /18`  
larger subnet, more hosts per subnet.

### Common subnet sizes

The number of separate networks depends on the starting block. The last column below uses a **/16 as the starting block** only to make the subdivision pattern visible.

| CIDR | Subnet mask | Host bits | Total addresses | Typical usable hosts\* | How many fit inside one /16 |
| --- | --- | --- | --- | --- | --- |
| **/16** | 255.255.0.0 | 16 | 65,536 | 65,534 | 1 |
| **/18** | 255.255.192.0 | 14 | 16,384 | 16,382 | 4 |
| **/20** | 255.255.240.0 | 12 | 4,096 | 4,094 | 16 |
| **/24** | 255.255.255.0 | 8 | 256 | 254 | 256 |
| **/26** | 255.255.255.192 | 6 | 64 | 62 | 1,024 |
| **/28** | 255.255.255.240 | 4 | 16 | 14 | 4,096 |

\*Traditional IPv4 subnet counting for ordinary subnets. /31 and /32 have special uses and are outside today's scope.

**Pattern to remember:** every time the prefix grows by 1, the subnet has half as many total addresses.

## 6. Same local network or not?

Assume your device is `192.168.1.25/24`. Predict which addresses are on the same local /24 network.

| Address | Your prediction |
| --- | --- |
| `192.168.1.50` |  |
| `192.168.1.200` |  |
| `192.168.2.20` |  |
| `10.77.10.5` |  |
| `192.168.1.1` |  |

**Answer key:**  
`192.168.1.50` — same /24  
`192.168.1.200` — same /24  
`192.168.2.20` — different /24  
`10.77.10.5` — different network  
`192.168.1.1` — same /24 and commonly used as a gateway/router address in examples

## 7. Special IPv4 address clues

GenAI visual: some address patterns immediately suggest where to investigate next.

### Private IPv4 ranges

| Private block | What you commonly see |
| --- | --- |
| `10.0.0.0/8` | Enterprise, campus, cloud and labs |
| `172.16.0.0/12` | Only 172.16.x.x through 172.31.x.x are private |
| `192.168.0.0/16` | Very common home/SOHO addressing |

### APIPA

`169.254.x.x` commonly suggests the device did not receive a normal IPv4 address from DHCP. Check the local connection, expected network, router/DHCP availability, and physical connection when in person.

### Loopback

`127.0.0.1` tests the TCP/IP stack on the local device. A successful loopback test does **not** prove Wi-Fi, Ethernet, DNS, gateway or Internet connectivity.

## 8. Remote activity: read your own IP clues

**Observation only.** Do not change settings. Do not post your full `ipconfig /all` output or full screenshots.

Open Command Prompt or PowerShell and run:

```
ipconfig
```

Use `ipconfig /all` only if you need DNS or DHCP details.

1. Find the adapter you are actually using: Wi-Fi or Ethernet.
2. Record your IPv4 address privately.
3. Record the subnet mask.
4. Record the default gateway.
5. Find DNS server(s).
6. If visible, record the DHCP server.

In class chat, share only something safe such as **“found it”**, **“need help”**, or an anonymized clue such as `192.168.x.x`.

## 9. How to read `ipconfig` evidence

| Field | Support question it answers |
| --- | --- |
| IPv4 address | Who am I on this network? |
| Subnet mask | What local network am I part of? |
| Default gateway | Where do I send traffic for another network? |
| DNS servers | Who resolves names such as `example.com`? |
| DHCP server | Who supplied my address automatically? |

GenAI visual: use the address information to choose the next reasonable troubleshooting question.

## 10. Mini-cases

### Mini-case 1 — DHCP clue

A student says: *“My laptop connects to Wi-Fi, but nothing opens.”*

```
IPv4 Address . . . . . . . : 169.254.44.101
Subnet Mask  . . . . . . . : 255.255.0.0
Default Gateway . . . . .  :
```

**Discuss first:** What clue do you see? What would you check before blaming DNS or websites?

**Reveal:** The device did not receive a normal IPv4 address from DHCP. Start with the connection, expected Wi-Fi/network, router/DHCP availability, and physical connectivity when appropriate.

### Mini-case 2 — gateway clue

```
IPv4 Address . . . . . . . : 192.168.1.25
Subnet Mask  . . . . . . . : 255.255.255.0
Default Gateway . . . . .  :
DNS Servers  . . . . . . . : 192.168.1.1
```

**Discuss first:** What can this device probably reach? What will likely fail?

**Reveal:** The device may know its local network but has no route to other networks. The missing gateway is the important clue.

### Mini-case 3 — DNS clue

The gateway ping works. `ping 8.8.8.8` works. `ping google.ca` reports *“could not find host.”*

**Discuss first:** Which evidence suggests IP connectivity works? What evidence suggests name resolution is failing?

**Reveal:** This suggests a DNS/name-resolution problem. A reasonable next step is to inspect the listed DNS servers and later use `nslookup` in the troubleshooting utilities unit.

## 11. Remote checkpoint

Write a short support note. Do not submit a full screenshot.

- connection type
- IPv4 address pattern only
- subnet mask / CIDR if known
- gateway present or missing
- DNS present or missing
- one sentence describing what the evidence suggests

**Example:** “I see a 192.168.x.x address, /24 mask, gateway present and DNS present. No obvious addressing failure.”

## Exit ticket

1. What are the four parts of an IPv4 address called?
2. Why can one octet range from 0 to 255?
3. Convert `11000000` to decimal.
4. Convert decimal 25 to an 8-bit binary value.
5. In plain English, what does a subnet mask do?
6. What does `/24` mean at a support level?
7. Which has room for more hosts: /18 or /24?
8. Name the three private IPv4 ranges.
9. What does `169.254.x.x` usually suggest?
10. What does `127.0.0.1` test?

**Binary answers:** `11000000` = 192; decimal 25 = `00011001`.

## Sources

- NSCC NETW 1027 Course Outline and Course Curriculum — IPv4 and client-connectivity outcomes.
- NSCC NETW 1027 Official Workplan 2026–27 — Week 5 IPv4 addressing sequence.
- RFC 791 — Internet Protocol (IPv4).
- RFC 1918 — Address Allocation for Private Internets.
- RFC 3927 — Dynamic Configuration of IPv4 Link-Local Addresses.
- RFC 4632 — Classless Inter-domain Routing (CIDR).
- IANA IPv4 Special-Purpose Address Space Registry.
- Microsoft Learn — `ipconfig` command documentation.
- GenAI visuals created with ChatGPT image generation and instructor reviewed.

Course lens: read IPv4 clues and support client connectivity. Advanced subnet design is outside today's scope.
