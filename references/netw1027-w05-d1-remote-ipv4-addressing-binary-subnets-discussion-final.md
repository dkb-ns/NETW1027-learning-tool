# W05 D1 Remote IPv4 Addressing BINARY SUBNETS DISCUSSION FINAL

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

IPv4 Addressing for Client Support

Remote 3-hour class • Week 5

Today’s focus: read IP clues, not configure routers.

Deferred: hands-on physical tools lab until the donated tools arrive.

Powered by AI • instructor reviewed

## Slide 2

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Why this topic today?

Remote class + tool donation = move into the next course-safe objective.

training campus

Course alignment

NETW 1027 is focused on supporting network-connected devices from a client perspective: IPv4 address, mask, private ranges, APIPA, loopback and common utilities.

Remote-friendly

Students can safely observe their own IP settings, answer scenarios in chat, and practise reasoning from command output without touching lab cabling.

Physical lab parked

Cable testers, tone/probe and TDR are stronger with real tools, so we will return when the equipment arrives.

Boundaries for today: no OSI memorization, no Cisco configuration, no router login required.

## Slide 3

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Today’s 3-hour map

Two short breaks, several chat activities, and one remote command activity.

training campus

9:30–9:45

Reset: what IP clues are for

9:45–10:20

IPv4 anatomy + binary place values

10:20–10:40

Binary conversion + subnet mask/CIDR bridge

10:40–10:55

Break 1

10:00–10:35

Private, APIPA and loopback address clues

10:35–11:05

Private, APIPA and loopback clues

11:05–11:20

Break 2

11:20–12:05

Troubleshooting cases and exit ticket

Today’s 3-hour remote map

No physical tools lab today. We are moving into IPv4 addressing and support clues while the donated tools are on the way.

9:30–9:45

Reset: what IP clues are for

9:45–10:15

IPv4 anatomy: octets, 0–255, and why binary matters

10:15–10:40

Binary basics → subnet mask → CIDR /24 bridge

10:40–10:55

Break 1

10:55–11:25

Private, APIPA and loopback address clues

11:25–11:55

ipconfig evidence and remote troubleshooting flow

11:55–12:10

Break 2

12:10–12:25

Mini-cases + support note activity

12:25–12:30

Exit ticket

Instructor note: keep the focus on reading evidence — not advanced subnet design or device configuration.

## Slide 4

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

The support story

An IP address is a clue. It tells us where a device thinks it belongs.

training campus

When a user says “the Internet is down,” IP settings help answer:

1

Who am I on this network?

2

What local network am I part of?

3

Where do I send non-local traffic?

4

Who translates names into IP addresses?

Instructor framing

Today is about observation and interpretation. Students should not change home-router or adapter settings.

## Slide 5

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

IPv4 address anatomy

Four octets, 32 bits total, each octet ranges from 0 to 255.

training campus

## Slide 6

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Valid IPv4 address check

Quick chat poll: which examples are valid?

training campus

192.168.1.25

10.0.0.300

172.16.4.9

192.168.1

8.8.8.8

192.168.one.5

Chat poll: Which are valid IPv4 addresses? Explain one reason.

## Slide 7

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Valid IPv4 address check — reveal

Reveal: which examples are valid?

training campus

192.168.1.25

Valid

10.0.0.300

Invalid: 300 is too high

172.16.4.9

Valid

192.168.1

Invalid: only 3 octets

8.8.8.8

Valid

192.168.one.5

Invalid: text is not an octet

Rule: four numbers, separated by periods, each number 0–255.

## Slide 8

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Why does binary show up in IPv4?

We only need enough binary to understand octets, subnet masks and CIDR.

training campus

Computers store IPv4 addresses as bits — 0s and 1s.

128

bit 7

64

bit 6

32

bit 5

16

bit 4

8

bit 3

4

bit 2

2

bit 1

1

bit 0

One octet = 8 bits

These eight place values can represent every decimal number from 0 to 255.

128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255

Today: understand the pattern — not memorize long binary conversions.

## Slide 9

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Binary → decimal: one IPv4 octet

training campus

Class check: Which place values are ON?

## Slide 10

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Decimal → binary: work backward

Example: convert decimal 10 to an 8-bit IPv4 octet.

training campus

10 = 8 + 2

Choose the bit positions that add up to the decimal number.

128

0

64

0

32

0

16

0

8

1

4

0

2

1

1

0

00001010₂

=

10₁₀

Support goal: recognize what the bits mean — not become a binary calculator.

Class check: Which two place values make 10?

## Slide 11

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

nscc

training campus

Hands-on: binary and decimal practice

Students work in chat or on paper. Answers appear on the next slide.

Part A — binary → decimal
Convert each 8-bit octet to decimal:1) 000010102) 110000003) 101010004) 00011001

Part B — decimal → binary
Convert each decimal number to an 8-bit octet:1) 102) 253) 1924) 168

Method: use 128, 64, 32, 16, 8, 4, 2, 1. Turn ON the values you need.

## Slide 12

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

nscc

training campus

Hands-on answers: check your work

The goal is recognition, not speed.

Binary | Decimal | How it works

00001010 | 10 | 8 + 2

11000000 | 192 | 128 + 64

10101000 | 168 | 128 + 32 + 8

00011001 | 25 | 16 + 8 + 1

Decimal | Binary | How it works

10 | 00001010 | 8 + 2

25 | 00011001 | 16 + 8 + 1

192 | 11000000 | 128 + 64

168 | 10101000 | 128 + 32 + 8

Support takeaway
Binary explains why an IPv4 octet ranges from 0 to 255 and why 255 in a subnet mask means eight network bits.

## Slide 13

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Now the subnet mask makes more sense

Subnet masks are 32 bits too. Consecutive 1s mark the network portion.

training campus

Decimal mask

255

11111111

8 network bits

255

11111111

8 network bits

255

11111111

8 network bits

0

00000000

8 host bits

255 in decimal = 11111111 in binary

0 in decimal = 00000000 in binary

24 consecutive 1s

255.255.255.0  =  /24

That is the bridge: binary → subnet mask → CIDR.

## Slide 14

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

nscc

training campus

CIDR: network size and usable hosts

The prefix number controls how many host addresses fit in each subnet.

Pattern to remember
Bigger prefix number → smaller subnet → fewer hosts.  Smaller prefix number → larger subnet → more hosts.

CIDR | Subnet mask | Approx. usable hosts | Support interpretation

/16 | 255.255.0.0 | 65,534 | Large private network

/18 | 255.255.192.0 | 16,382 | Odd-looking mask; still valid

/24 | 255.255.255.0 | 254 | Common small LAN/home network

/26 | 255.255.255.192 | 62 | Smaller subnet

/28 | 255.255.255.240 | 14 | Very small subnet

Class check
If /24 has 254 usable hosts and /26 has 62, which one is the larger network?

## Slide 15

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Subnet mask: why another number?

The mask tells us which part identifies the network.

training campus

## Slide 16

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

CIDR notation without fear

CIDR is a shorter way to write the mask.

training campus

Example: 192.168.1.25 /24

/24

Means 24 network bits. In the common 255.255.255.0 mask, that usually means the first three octets identify the network.

Network

192.168.1.0/24 is the local network in this example. Devices on that network often share 192.168.1.x.

Host

The .25 portion identifies a specific interface within that local network.

Support-level goal: recognize what the mask is telling you — not advanced subnet design yet.

## Slide 17

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

nscc

training campus

Visualizing subnet size

Think of a subnet as the size of the local network bucket.

Class check: Which subnet has room for more devices: /24, /26 or /28?

## Slide 18

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Practice: same network or not?

Assume 192.168.1.25/24. Which devices look local?

training campus

Address

Your prediction

192.168.1.50

192.168.1.200

192.168.2.20

10.77.10.5

192.168.1.1

Chat prompt: what pattern do you notice?

## Slide 19

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Practice: same network or not? — reveal

Reveal: using /24, the first three octets must match.

training campus

Address

Support interpretation

192.168.1.50

Likely same local network

192.168.1.200

Likely same local network

192.168.2.20

Different /24 network

10.77.10.5

Different network

192.168.1.1

Likely local gateway/router

Chat prompt: what pattern do you notice?

## Slide 20

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Break 1 — 15 minutes

After break: private, APIPA and loopback address clues.

training campus

Stretch • Water • Rest your eyes

Return question: What does /24 tell us in 192.168.1.25/24?

## Slide 21

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Special IPv4 address clues

Some addresses immediately tell you where to investigate next.

training campus

## Slide 22

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Private IPv4 ranges

Internal networks commonly use addresses that are not routed on the public Internet.

training campus

10.0.0.0/8

Enterprise, campus, cloud, labs

172.16.0.0/12

172.16.x.x through 172.31.x.x only

192.168.0.0/16

Home/SOHO networks; very common

Important support habit

Do not assume every 172 address is private. The private range is 172.16.0.0 through 172.31.255.255.

Private does not mean insecure. It means the address is intended for internal networks and usually needs NAT to reach the Internet.

## Slide 23

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

APIPA: the “I did not get an address” clue

169.254.x.x usually points toward DHCP or local connection problems.

training campus

What it looks like

IPv4 Address: 169.254.34.91
Subnet Mask: 255.255.0.0
Default Gateway: blank or missing

What it suggests

The device self-assigned a link-local address because it did not receive a normal IPv4 address from DHCP.

What to check

Wi-Fi/Ethernet state
Router/DHCP availability
Correct network
Physical connection when in-person

Support rule: APIPA is evidence. It narrows the problem, but it is not the whole diagnosis.

## Slide 24

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Loopback: testing the local stack

127.0.0.1 is your own device talking to itself.

training campus

C:\> ping 127.0.0.1
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128

What it tests

Can the local TCP/IP stack respond on this computer?

What it does NOT test

It does not prove Wi-Fi, Ethernet, gateway, DNS or Internet connectivity.

Plain English

Loopback stays inside the device. It is useful as an early local test, but it is not a complete network test.

## Slide 25

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Remote activity: read your own IP clues

Observation only. Do not change settings. Do not post full screenshots.

training campus

Windows: open Command Prompt or PowerShell and run:

ipconfig
ipconfig /all  (only if needed for DNS/DHCP details)

Record privately

Active adapter
IPv4 address
Subnet mask
Default gateway
DNS server(s)
DHCP server if visible

Submit in chat only: “found it,” “need help,” or one anonymized clue such as “I see 192.168.x.x.”

## Slide 26

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

How to read ipconfig evidence

Read the fields in order. Each field answers a support question.

training campus

1

IPv4 address

Who am I on this network?

2

Subnet mask

What local network am I part of?

3

Default gateway

Where do I send traffic outside my local network?

4

DNS servers

Who resolves names like example.com?

5

DHCP server

Who gave me this address?

Troubleshooting habit: observe → record → test → decide.

## Slide 27

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Remote IPv4 troubleshooting flow

Use ipconfig to choose your first reasonable test.

training campus

## Slide 28

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Common masks to recognize

Not a subnetting boot camp — just enough to interpret client settings.

training campus

CIDR

Subnet mask

Support-level interpretation

/24

255.255.255.0

Very common small LAN/home/SOHO network pattern

/16

255.255.0.0

Larger local address block; also APIPA uses 169.254.0.0/16

/8

255.0.0.0

Very large private block such as 10.0.0.0/8

/32

255.255.255.255

One specific host/address

Goal: recognize patterns, ask better questions, and avoid guessing.

## Slide 29

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Break 2 — 15 minutes

After break: mini-cases and exit ticket.

training campus

Stretch • Water • Rest your eyes

Return question: What does 169.254.x.x suggest?

## Slide 30

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Mini-case 1: DHCP clue

Students answer in chat: what would you check first?

training campus

A student says: “My laptop connects to Wi‑Fi, but nothing opens.”

ipconfig shows:

IPv4 Address . . . . . . . : 169.254.44.101
Subnet Mask . . . . . . . : 255.255.0.0
Default Gateway . . . . . :

Discuss first

What clue do you see in the IPv4 address?

What would you check before blaming DNS or websites?

Chat prompt: What is your first reasonable question?

## Slide 31

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Mini-case 1: DHCP clue — reveal

Students answer in chat: what would you check first?

training campus

A student says: “My laptop connects to Wi‑Fi, but nothing opens.”

ipconfig shows:

IPv4 Address . . . . . . . : 169.254.44.101
Subnet Mask . . . . . . . : 255.255.0.0
Default Gateway . . . . . :

Likely clue

The device did not receive a normal address from DHCP. Start with connection/DHCP/router availability — not DNS or websites.

Chat prompt: What is your first reasonable question?

## Slide 32

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Mini-case 2: gateway clue

Students decide whether this is local or Internet-wide.

training campus

A PC has a normal-looking IPv4 address but no default gateway.

IPv4 Address . . . . . . . : 192.168.1.25
Subnet Mask . . . . . . . : 255.255.255.0
Default Gateway . . . . . :
DNS Servers . . . . . . . : 192.168.1.1

Discuss first

What does the missing gateway mean?

What can this device probably reach? What will likely fail?

Question: What can this device probably reach? What will likely fail?

## Slide 33

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Mini-case 2: gateway clue — reveal

Students decide whether this is local or Internet-wide.

training campus

A PC has a normal-looking IPv4 address but no default gateway.

IPv4 Address . . . . . . . : 192.168.1.25
Subnet Mask . . . . . . . : 255.255.255.0
Default Gateway . . . . . :
DNS Servers . . . . . . . : 192.168.1.1

Likely clue

The device may know its local network but lacks the route out to other networks. Gateway evidence matters before blaming a website.

Question: What can this device probably reach? What will likely fail?

## Slide 34

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Mini-case 3: DNS clue

IP works, names fail. What does that suggest?

training campus

The gateway ping works. Ping 8.8.8.8 works. Ping google.ca says “could not find host.”

Discuss first

Which evidence shows IP connectivity still works?

Discuss first

Which evidence points toward DNS/name resolution?

Discuss first

What would your next reasonable test be?

Chat prompt: Write one professional support note sentence.

## Slide 35

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Mini-case 3: DNS clue — reveal

IP works, names fail. What does that suggest?

training campus

The gateway ping works. Ping 8.8.8.8 works. Ping google.ca says “could not find host.”

What works

Local route and outside IP reachability appear to work.

What fails

Name lookup appears to fail when using a DNS name.

Next test

Check listed DNS servers and use nslookup later in the troubleshooting utilities unit.

Support language: “This suggests a DNS/name-resolution problem.”

## Slide 36

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

What we are not doing today

Keep the course focused and avoid overload.

training campus

Not today

Advanced subnetting
VLSM design
Advanced binary/subnetting drills
Cisco IOS
MAC tables
VLANs and trunks

Today

Read IPv4 settings
Recognize /24
Identify private ranges
Spot APIPA
Use loopback correctly
Explain evidence

Next

DHCP
DNS
Gateway
NAT
IPv6 basics
More utilities

This is first-semester client support, not a Cisco certification lecture.

What we are not doing today

Keep the course focused and avoid overload.

Not today

Advanced subnettingVLSM designAdvanced binary drillsCisco IOSMAC tablesVLANs and trunks

Today

Read IPv4 settingsRecognize /24Identify private rangesSpot APIPAUse loopback correctlyExplain evidence

Next

DHCPDNSGatewayNATIPv6 basicsMore utilities

This is first-semester client support, not a Cisco certification lecture.

## Slide 37

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Remote checkpoint activity

Students submit a short evidence note — no full screenshots required.

training campus

Use your own device or a provided sample. Write a support note with:

1

connection type

2

IPv4 address pattern only (for privacy)

3

subnet mask / CIDR if known

4

gateway present or missing

5

DNS present or missing

6

one sentence: what the evidence suggests

Example

“I see a 192.168.x.x address, /24 mask, gateway present, DNS present. No obvious addressing failure.”

## Slide 38

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Exit ticket

Answer before you leave.

training campus

1

What are the four parts of an IPv4 address called?

2

In plain English, what does a subnet mask do?

3

What does /24 mean at a support level?

4

Name the three private IPv4 ranges.

5

What does 169.254.x.x usually suggest?

6

What does 127.0.0.1 test?

Binary check: 11000000 = ?

Answer: 192

## Slide 39

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Sources

References used to align and ground today’s lesson.

training campus

NSCC NETW 1027 Course Outline and Course Curriculum — client-connectivity outcomes and IPv4 objectives.
NSCC NETW 1027 Official Workplan 2026–27 — Week 5 IPv4 addressing topic sequence.
RFC 1918 — Address Allocation for Private Internets.
RFC 3927 — Dynamic Configuration of IPv4 Link-Local Addresses.
RFC 4632 — Classless Inter-domain Routing (CIDR).
IANA IPv4 Special-Purpose Address Space Registry — loopback and special-use address blocks.
Microsoft Learn — ipconfig command documentation.
GenAI visuals created with ChatGPT image generation and instructor reviewed.

Course lens: support network-connected devices from a client perspective.

Interactive tool: Practical Networking — CIDRIP.com (https://cidrip.com/) — CIDR/subnet mask visualizer.

Binary/IP references: RFC 791 (IPv4) and RFC 4632 (CIDR).

Sources

References used to align and ground today’s lesson.

• NSCC NETW 1027 Course Outline and Course Curriculum — client-connectivity outcomes and IPv4 objectives.

• NSCC NETW 1027 Official Workplan 2026–27 — Week 5 IPv4 addressing topic sequence.

• RFC 791 — Internet Protocol (IPv4).

• RFC 1918 — Address Allocation for Private Internets.

• RFC 3927 — Dynamic Configuration of IPv4 Link-Local Addresses.

• RFC 4632 — Classless Inter-domain Routing (CIDR).

• IANA IPv4 Special-Purpose Address Space Registry — loopback and special-use address blocks.

• Microsoft Learn — ipconfig command documentation.

• GenAI visuals created with ChatGPT image generation and instructor reviewed.

Course lens: support network-connected devices from a client perspective. Detailed subnet design belongs later; today students learn to read IPv4 clues.
