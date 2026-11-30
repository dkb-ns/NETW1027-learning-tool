# Week3 class1 IP Packets Frames OSI

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

NETW 1027

IP addresses, packets, frames, and OSI/TCP-IP

Visual lesson • starts before the OSI/TCP-IP model

Today’s question: what actually moves when a device reaches a service?

Powered by AI • instructor reviewed

## Slide 2

3-HOUR PLAN

Today’s flow

Concrete objects first; OSI/TCP-IP second; commands third.

9:30–9:45

Resume: what problem are we trying to explain?

9:45–10:25

IP address anatomy + source/destination

10:25–10:50

IP packets, frames, and routers

10:50–11:05

Break 1

11:05–11:35

OSI/TCP-IP as a map

11:35–12:00

ipconfig + ping demo

12:00–12:15

Break 2

12:15–12:30

Student exercise + exit ticket

Lesson design choice: if students understand IP address → packet → frame, the OSI/TCP-IP model becomes much less abstract.

Avoid today: subnet math, binary conversion, header fields, VLANs, route tables, APIPA detail.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

2

## Slide 3

RESUME POINT

From support complaint to network objects

We already scoped the outage. Now we explain what is moving.

Device

Local network

Gateway

Internet

Service

When the user says “Internet is down,” data is supposed to travel from a source device to a destination service. Today we name the pieces inside that journey.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

3

## Slide 4

FOUNDATION

What is an IP address?

A logical address used so devices can send data to the right place.

Plain English

An IP address is like a network mailing address. It helps identify where traffic starts and where it is going.

Today’s depth

We only need the big idea: four numbers, source/destination, and routing. Subnetting comes later.

Support use

When a device cannot connect, IP address, gateway, and DNS settings provide important clues.

192.168.1.25

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

4

## Slide 5

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

5

## Slide 6

SOURCE AND DESTINATION

Every IP packet has a “from” and a “to”

This is the core idea students need before OSI/TCP-IP.

Source IP

The IP address of the device sending the traffic.

Destination IP

The IP address of the device or server receiving the traffic.

IP packet travels toward the destination

Laptop: 192.168.1.25

Website: 203.0.113.14

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

6

## Slide 7

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

7

## Slide 8

IP PACKET

What is an IP packet?

A Layer 3 package that carries data and IP addressing information.

Source IP

192.168.1.25

Destination IP

203.0.113.14

Data

website request

Routers mainly care about the destination IP so they can forward the packet toward the next network.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

8

## Slide 9

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

9

## Slide 10

FRAME

What is a frame?

A Layer 2 wrapper that carries the IP packet across the current local link.

Layer 2 Frame

Local source/destination
MAC addresses

IP packet inside the frame

Error check
for local delivery

Plain English: the frame is the local delivery envelope. Ethernet and Wi‑Fi use frames.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

10

## Slide 11

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

11

## Slide 12

COMPARE

Packet vs frame — don’t mix them up

They work together, but they are not the same thing.

IP packet

Layer 3 / Network
Uses IP addresses
Helps move data between networks
Think: source-to-destination direction

Frame

Layer 2 / Data Link
Uses local-link delivery information
Carries the packet across Ethernet/Wi‑Fi
Think: next local hop

Support question: does the evidence point to the local link, IP/routing, or the service?

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

12

## Slide 13

ROUTER HANDOFF

What happens at a router?

Same IP packet; new frame for the next network.

1. Old frame in

The router receives a local frame from the LAN.

2. Packet examined

The router looks at the destination IP address.

3. New frame out

The same IP packet is wrapped in a new frame for the next link.

This is why a gateway/router is so important: it is the boundary between your local network and another network.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

13

## Slide 14

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

14

## Slide 15

BRIDGE TO OSI

Now OSI/TCP-IP has something to attach to

The model organizes the objects we just learned.

Physical

Cable, radio, power, signals

Data Link

Frame moves across local Ethernet/Wi‑Fi link

Network

IP packet uses IP addressing and routing

Application

Website, Teams, Brightspace, DNS service

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

15

## Slide 16

HIGH-LEVEL CONCEPT

What is the OSI model?

A reference model that breaks network communication into layers.

Not a device

You do not install “OSI.” It is a way to describe what is happening.

Not a memory test today

The goal is the big idea, not perfect recall of seven layer names.

A troubleshooting map

Layers help you ask: is this physical, local link, IP/routing, transport, or application?

Plain English: OSI helps us turn one vague complaint — “the Internet is down” — into smaller pieces we can test.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

16

## Slide 17

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

17

## Slide 18

SIMPLIFIED MAP

Use these layers for troubleshooting today

Start with evidence, not guessing.

Application

Website / Teams / Brightspace / DNS

Transport

TCP/UDP service conversation — preview only

Network

IP address, IP packet, routing/gateway

Data Link

Ethernet/Wi‑Fi frame on the local link

Physical

Cable, radio signal, link light, power

Troubleshooting usually starts low/simple, then moves upward — unless the symptom clearly points to one service.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

18

## Slide 19

ACTIVITY

Place the symptom on the map

Students answer: physical/link, network/IP, or application/service?

1

No link light on one wired PC

Physical / Data Link

2

Laptop has no default gateway

Network/IP settings

3

Can ping 8.8.8.8 but not google.ca

DNS / application service clue

4

Only Brightspace is slow

Service / application

5

Wi‑Fi shows connected but no IP address

Link may exist; IP configuration failed

Hide/defer the answer column if you want a real check for understanding.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

19

## Slide 20

BREAK

Break 1 — 15 minutes

After break: commands that reveal IP clues.

When we return, we will use ipconfig and ping to test the path from closest to farthest.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

20

## Slide 21

BEFORE COMMANDS

Privacy and safety

Today is observation, not configuration.

Do

Record your own IPv4, gateway and DNS privately
Ask questions if unsure
Describe what you see

Do not

Post full screenshots publicly
Change network settings today
Panic about unfamiliar numbers

The skill today is reading clues, not fixing every possible problem.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

21

## Slide 22

COMMAND DEMO

ipconfig: what am I on this network?

Demo first; students follow after they see the fields.

C:\> ipconfig

IPv4 Address . . . . . . . : 192.168.1.25
Subnet Mask . . . . . . . : 255.255.255.0
Default Gateway . . . . . : 192.168.1.1

IPv4 Address

Who am I on this network?

Subnet Mask

What local network am I part of?

Default Gateway

Where do I send traffic outside the LAN?

DNS Servers

Who helps translate names?

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

22

## Slide 23

IPCONFIG CLUES

What looks normal? What looks suspicious?

Early troubleshooting is pattern recognition.

Looks reasonable

Private IPv4 address, gateway present, DNS present.

169.254.x.x

Possible DHCP problem / APIPA address.

No gateway

May reach local network only, not outside.

No DNS

Names may fail even if IP reachability works.

Wrong network

Device may be on the wrong Wi‑Fi/VLAN/network.

Do not fix yet. First, describe the evidence.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

23

## Slide 24

COMMAND DEMO

ping: can I reach the next place?

Closest test first. Then move farther away.

1

127.0.0.1
local TCP/IP stack

2

<default gateway>
router on LAN

3

8.8.8.8
outside by IP

4

google.ca
outside + DNS name

Ping is a reachability test, not the whole answer. Some networks block ping.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

24

## Slide 25

STUDENT EXERCISE

Run the first tests privately

Submit only what worked or failed — not full IP details.

1

Open Command Prompt or PowerShell.

2

Run ipconfig and privately identify IPv4, gateway, DNS.

3

Ping 127.0.0.1.

4

Ping your default gateway.

5

Ping 8.8.8.8, then google.ca.

Time: 12–15 minutes. Pair up if needed.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

25

## Slide 26

BREAK

Break 2 — 15 minutes

After break: use the model and commands in a mini-case.

Return ready to answer: what would you check first, and why?

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

26

## Slide 27

DIAGNOSIS MATRIX

What does the result suggest?

Not perfect, but useful first direction.

127.0.0.1 fails

local network stack/device issue

Gateway fails

local connection, Wi‑Fi/Ethernet, VLAN, gateway issue

8.8.8.8 fails, gateway works

router/ISP/upstream issue

8.8.8.8 works, google.ca fails

DNS/name resolution issue

Only one website fails

service/site-specific issue

A matrix is not a script. It helps you decide the next reasonable test.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

27

## Slide 28

MINI-CASE

Teams works on phone; laptop cannot browse

Create a short troubleshooting plan, not a perfect fix.

Case

A student says Teams works on their phone, but their laptop cannot open any websites.

1. What questions would you ask?

2. What would you check first?

3. Which command would you try?

4. What would make this Wi‑Fi/link?

5. What would make this DNS?

Pair/small group time: 10 minutes. Debrief: 5 minutes.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

28

## Slide 29

DEBRIEF

A good answer has a sequence

Clear reasoning matters more than perfect vocabulary.

Ask scope

Check connection

Read settings

Ping gateway

Ping IP/name

Document before changing

• Is it one device or many?
• Is the laptop on Wi‑Fi/Ethernet and connected?
• Does ipconfig show reasonable IP, gateway, DNS?
• Can it reach the gateway? Can it reach outside by IP? By name?

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

29

## Slide 30

CAPSTONE DRAWING

Follow one web request

Say what happens at each stage in plain English.

Laptop

source IP

Frame

local link

IP packet

routing

Router

new frame

Service

destination

Question: where would a cable problem show up? Where would a DNS/service problem show up?

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

30

## Slide 31

EXIT TICKET

Before you leave

Answer in Brightspace, Teams chat, or on paper.

1

What is an IP address in plain English?

2

What is the difference between an IP packet and a frame?

3

Why does a router replace the frame?

4

Which command shows your IPv4 address and gateway?

5

What still feels fuzzy?

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

31

## Slide 32

WRAP-UP

Keep the map and the wrappers

Today’s takeaways become the foundation for IPv4, DNS, DHCP, gateways and troubleshooting.

IP address

Logical address used as source/destination.

IP packet

Layer 3 object that carries source/destination IP and data.

Frame

Layer 2 wrapper for the current local link.

OSI/TCP-IP

Map for organizing and troubleshooting the communication process.

Next: we keep using this map while we study network devices, topologies, addressing, DNS, DHCP and gateway troubleshooting.

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

32
