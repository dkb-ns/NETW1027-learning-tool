# W03 class2 Gateway First Tests

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

NETW 1027

Router/Gateway + First Connectivity Tests

Week 3 • Class continuation from “What happens at a router?”

Today’s focus: client connectivity evidence — not switch internals.

1

## Slide 2

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Today’s course-safe plan

Stay close to NETW 1027 outcomes: client connectivity, IP clues, gateway, and first tests.

8:30–8:40

Reset where we stopped: router/gateway in plain English

8:40–9:05

Gateway = path out of the local network

9:05–9:35

Client connectivity chain + quick path drawing activity

9:35–9:50

Break 1

9:50–10:30

ipconfig: read IPv4, subnet mask, gateway, DNS as clues

10:30–10:45

ping: closest-to-farthest reachability tests

10:45–11:00

Break 2

11:00–11:25

Mini-cases + evidence-first troubleshooting sequence

11:25–11:30

Exit ticket and next class bridge

Parking lot for later: MAC tables, VLANs, Cisco IOS, route tables, detailed Ethernet fields.

2

## Slide 3

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Where we stopped

A router/gateway connects your local network to other networks.

PC

Device

Wi‑Fi/Eth

Local
network

Router

Gateway

WAN

Internet

App

Service

The router/gateway is the boundary point. It receives traffic from your local network and forwards it toward another network when needed.

3

## Slide 4

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

What happens at a router/gateway?

Keep this at the support level: same destination, next network.

Local network

Your device, Wi‑Fi, switch, printer

Packet

source IP → destination IP

Router / Gateway

Decides where to send traffic next based on the destination IP.

Other network

Internet, cloud service, Brightspace

Packet

continues toward service

1. Receives traffic from local network

2. Checks destination IP

3. Forwards toward next network

4

## Slide 5

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

What we keep today — and what we park

A quick correction so the course stays aligned with NETW 1027.

Keep / practise now

IPv4 address as a device clue
Source and destination IP idea
Default gateway as path out
DNS as name lookup clue
ipconfig and ping as first tests

Park for later – second semester

OSI model
Switch forwarding internals
MAC address tables
VLANs and trunks
Route table configuration
Cisco command-line configuration

5

## Slide 6

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

The client connectivity chain

When a user says “the Internet is down,” follow the path.

PC

Device

Wi‑Fi/Eth

Local
network

Router

Gateway

WAN

Internet

App

Service

Support habit: test from close to far unless the symptom clearly points to one service.

Close = device, cable/Wi‑Fi, IP settings, gateway.  Far = Internet path, DNS name, service.

6

## Slide 7

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Activity: draw the path

Students create a simple support diagram — not a perfect network diagram.

Draw 5 boxes using the draw.io website

Your device
Local connection
Gateway/router
Internet path
Service/site

Then answer: “Where would I start if one student cannot browse?”

7

## Slide 8

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

First clue: IP settings

A client needs usable network settings before it can reach other networks.

What to notice first

IPv4 address

Who am I on this network?

Subnet mask

What local network am I part of?

Default gateway

Where do I send non-local traffic?

DNS servers

Who translates names into IP addresses?

8

## Slide 9

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Command demo: ipconfig

Observation only today — students do not change settings.

C:\> ipconfig

IPv4 Address . . . . . . . : 192.168.1.25
Subnet Mask . . . . . . . : 255.255.255.0
Default Gateway . . . . . : 192.168.1.1

C:\> ipconfig /all
DNS Servers . . . . . . . : 192.168.1.1

Ask after each field:

Does the device have an IPv4 address?
Is there a default gateway?
Is DNS listed?
Does anything look missing or obviously wrong?

9

## Slide 10

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Break 1 — 15 minutes

After break: students read their own IP settings privately.

Stretch • water • reset your eyes

Return question: Which field tells the client where to send traffic outside the local network?

10

## Slide 11

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Student exercise: read your own IP clues

Private observation — submit only what worked or failed.

1

Open Command Prompt or PowerShell.

2

Run ipconfig.

3

Privately identify your IPv4 address and default gateway.

4

If comfortable, run ipconfig /all and find DNS servers.

5

Submit only: “I found it” or “I need help.”

Post screenshots or full IP details in the Teams chat

11

## Slide 12

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Ping: can I reach the next place?

Ping is not the whole answer, but it is a useful first reachability test.

1

ping 127.0.0.1

Can my local network stack respond?

2

ping <default gateway>

Can I reach the router/gateway on my LAN?

3

ping 8.8.8.8

Can I reach outside by IP?

4

ping google.ca

Can I reach outside by name?

Test closest first. Move farther only after the closer test makes sense.

12

## Slide 13

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

What does the result suggest?

A matrix helps you choose the next reasonable test.

127.0.0.1 fails

→

local device/network stack issue

Gateway fails

→

local Wi‑Fi/Ethernet/gateway path issue

8.8.8.8 fails, gateway works

→

router/ISP/upstream issue

8.8.8.8 works, google.ca fails

→

DNS/name-resolution clue

Only one website fails

→

service/site-specific clue

Important: do not “fix” first. Observe, test, record evidence, then decide.

13

## Slide 14

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Mini-case: laptop cannot browse

Create a short troubleshooting plan, not a perfect fix.

“Teams works on my phone, but my laptop cannot open any websites.”

1. What questions would you ask first?

2. What would you check before running commands?

3. Which command gives IP/gateway/DNS clues?

4. What result would point toward DNS?

5. What result would point toward the local connection?

Pair time: 8 minutes • Debrief: 5 minutes

14

## Slide 15

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Break 2 — 15 minutes

After break: classroom connection points and documentation.

Return question:

What evidence would you record before changing anything?

Stretch • water • reset your eyes

15

## Slide 16

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Support checkpoints you can actually see

This prepares us for physical networking without switch internals.

Look for:

Is the Ethernet cable connected?
Is the Wi‑Fi connected to the expected network?
Is the gateway/router powered on?
Are link lights present?
Can another device on the same network connect?

Observe first. Then test.

16

## Slide 17

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Activity: choose the first test

For each symptom, pick the first reasonable check.

One wired PC has no link light.

Check cable/port/link light before commands.

Laptop has an IPv4 address but no default gateway.

Read IP settings; gateway clue.

Gateway ping works, but 8.8.8.8 fails.

Possible router/ISP/upstream issue.

8.8.8.8 works, but google.ca fails.

DNS/name lookup clue.

Only Brightspace is slow.

Service/site-specific clue.

Option: hide the answers and ask students to vote first.

17

## Slide 18

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Document evidence before changing settings

A useful support note shows what you tested and what happened.

Weak note

“Internet broken. Tried stuff. Still not working.”

Useful note

“One laptop affected. Wi‑Fi connected. ipconfig shows IPv4 and gateway. Gateway ping succeeds. 8.8.8.8 succeeds. google.ca fails. Suspect DNS/name resolution.”

Good troubleshooting is also good communication.

18

## Slide 19

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Capstone recap: one web request

Narrate the journey in plain English.

PC

Device

Wi‑Fi/Eth

Local
network

Router

Gateway

WAN

Internet

App

Service

IP address

identifies source/destination clues

Gateway

path out of the local network

DNS

name → IP address clue

Ping

reachability clue

Notes

record what happened

What we did NOT need today: switch MAC tables, VLANs, Cisco CLI, or router configuration.

19

## Slide 20

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Exit ticket

Answer before you leave.

1. What does a default gateway do in plain English?

2. Which command shows your IPv4 address and default gateway?

3. What does ping test?

4. What would you record before changing settings?

5. What still feels fuzzy?

20

## Slide 21

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Wrap-up: keep the client-support lens

Everything today supports “Why can’t this device connect?”

Today’s takeaways

A gateway connects your local network to other networks.
IP settings give clues before you change anything.
Ping tests reachability from close to far.
Evidence-first troubleshooting is the habit we are building.

Next class: keep building the physical/local-network picture — NICs, cables, Wi‑Fi, switches as connection points.

21
