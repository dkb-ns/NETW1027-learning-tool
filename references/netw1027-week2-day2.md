# Week2 Day2

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

nscc

NETW 1027

Day 2: Connectivity Troubleshooting

Resume from: Scenario — “The Internet is down”

Device

Local network

Gateway

Internet

Service

Powered by AI • instructor reviewed

## Slide 2

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

INSTRUCTOR PACING

This expanded deck is built for 3 hours

Two planned 15-minute breaks, plus one optional flex break if energy drops.

Time

Activity

8:30–8:40

Reset: where we stopped + today’s target

8:40–9:20

Scope the outage + core components/services

9:20–9:35

Student activity: classify likely failure points

9:35–9:50

Break 1

9:50–10:30

LAN/WAN, topology, OSI/TCP-IP as a troubleshooting map

10:30–10:45

Break 2

10:45–11:25

ipconfig + ping demo, student exercise, mini-case

11:25–11:30

Exit ticket + next week preview

## Slide 3

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

QUICK RESET

Where we stopped yesterday

Keep the same scenario. Now we make it testable.

User says:
“The Internet is down.”

Support goal:
turn vague complaint into clues

Before commands: find scope, ask questions, then test one part of the path.

## Slide 4

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

SUPPORT MINDSET

Start with scope, not guessing

A good first minute can save twenty wasted minutes.

One device only

Multiple devices

Everyone / whole site

• Check Wi‑Fi/Ethernet
• Check IP settings
• Check device symptoms

• Check access point/switch
• Check DHCP/DNS
• Check gateway

• Check router/ISP
• Check outage notice
• Check power/cabling

Question to ask: “Is this happening to just you, a few people, or everyone?”

## Slide 5

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

ACTIVITY

Make the complaint specific

Students answer in chat or on paper. You read three responses out loud.

For each report, write one clarifying question:

1. “Teams works on my phone, but my laptop has no websites.”
2. “The Wi‑Fi connects, but everything is slow.”
3. “Only one classroom PC cannot connect.”
4. “Nobody in the room can reach Brightspace.”

5 minutes

## Slide 6

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

MENTAL MODEL

Check the communication path

Troubleshooting means finding where the path breaks.

Client
PC / phone

NIC
Wi‑Fi/Ethernet

Switch
or AP

Router
Gateway

Internet
Service

• Client has to join the network
• Client needs correct settings
• Gateway carries traffic out
• DNS helps names become IP addresses

• Failure can be physical, wireless, addressing, name resolution, or service-side
• We test from closest to farthest

## Slide 7

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

VOCABULARY WITHOUT OVERLOAD

Core components: who does what?

Do not memorize every definition today; attach each word to a job.

Client

asks for access or services

NIC

connects the device to the network

Switch

connects devices inside the LAN

Access Point

provides Wi‑Fi access to the LAN

Router/Gateway

moves traffic between networks

Ask: which of these do you have at home?

## Slide 8

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

NETWORK SERVICES

DHCP, DNS, and gateway in plain English

These three words appear in many first-line troubleshooting tickets.

DHCP
“Here are your network settings.”

DNS
“What IP address matches this name?”

Gateway
“Send non-local traffic this way.”

First support clue: wrong or missing settings often explain why “the Internet is down.”

## Slide 9

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

HANDS-ON CHECK

Who is probably involved?

Students match symptoms to a likely starting point.

Match each symptom to a starting point: NIC / Wi‑Fi, DHCP, DNS, gateway, or service.

1. Laptop says connected, but has a 169.254.x.x address.
2. You can ping 8.8.8.8, but google.ca does not open.
3. Everyone in the room lost access at the same time.
4. One Ethernet PC has no link light.
5. Only Brightspace is slow; other websites work.

8–10 minutes

## Slide 10

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

BREAK

Break 1 — 15 minutes

Come back ready to separate LAN problems from Internet problems.

Stretch • water • reset your eyes

Restart topic: LAN vs WAN

## Slide 11

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

NETWORK TYPES

LAN vs WAN: inside vs outside

Same communication idea, different scale.

LAN
Local Area Network

classroom • home Wi‑Fi • office

WAN
Wide Area Network

ISP • campus links • Internet paths

Support question: is the problem inside our LAN, or beyond it?

## Slide 12

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

TOPOLOGIES

A simple topology is a map

We use diagrams so we can explain and troubleshoot.

Printer

PC 1

Laptop

Switch / AP

Router

Activity: draw a home or classroom network with 5 boxes.

## Slide 13

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

PHYSICAL LAYER PREVIEW

Sometimes the “network problem” is visible

Before deep troubleshooting, look at the obvious physical/wireless clues.

Ethernet cable
plugged in? damaged? correct port?

Link light
no light often means no physical link

Wi‑Fi signal
connected to the right SSID? weak signal?

Power
AP/switch/router actually on?

Support habit: observe first, then test.

## Slide 14

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

TROUBLESHOOTING MODEL

OSI/TCP-IP as a map, not a memory test

Today: use layers as a checklist. Memorization comes later.

Application

Website / Teams / Brightspace

Transport

service conversation

Network

IP + routing

Link

Ethernet / Wi‑Fi framing

Physical

cable / radio / power

Troubleshooting usually starts low/simple, then moves upward.

## Slide 15

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

VIDEO / DISCUSSION

Use the OSI video for the big idea only

Prompt students to listen for packaging, addressing, and movement.

Watch for:

• How data is prepared
• How devices know where to send it
• Why layers help troubleshooting

After video:

1. What part was clear?
2. What word was new?
3. Where would ping fit on the troubleshooting map?

## Slide 16

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

PACKET IDEA

Traffic has a source and destination

You do not need packet captures yet; just understand the envelope idea.

From
192.168.1.25

To
142.250.x.x

Data packet
addressed and carried

• If address/settings are wrong, traffic may not leave correctly.
• If DNS fails, the name may not become a destination address.
• If the service is down, the network path may still be fine.

## Slide 17

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

CHECKPOINT ACTIVITY

Pick the likely failure point

This is a low-stakes reasoning check before command demos.

1. Only one laptop cannot join Wi‑Fi, but phones work.
2. Laptop has Wi‑Fi, but no default gateway listed.
3. Laptop pings 8.8.8.8, but not google.ca.
4. Everyone can reach local printer, but no websites load.
5. Only one website fails; all other websites work.

Answer format: symptom → likely area → first test

## Slide 18

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

BREAK

Break 2 — 15 minutes

After break: Windows commands and a practical mini-case.

Next: test the path with commands

Local stack

Gateway

Internet IP

DNS name

## Slide 19

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

COMMAND DEMO SETUP

Privacy and safety before commands

Students can record their own settings, but do not post them publicly.

Do

Do not

• write your IPv4 privately
• identify gateway and DNS
• ask if unsure

• post full screenshots of IP settings
• change settings today
• panic about numbers

Today is observation, not configuration.

## Slide 20

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

COMMAND DEMO

ipconfig: what am I on this network?

Demo first. Students follow only after they see the fields.

C:\> ipconfig

IPv4 Address

Who am I on this network?

Subnet Mask

What local network am I part of?

Default Gateway

Where do I send traffic outside the LAN?

DNS Servers

Who helps translate names?

## Slide 21

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

IPCONFIG CLUES

What looks normal? What looks suspicious?

Early troubleshooting is pattern recognition.

Looks reasonable

Private IPv4, gateway present, DNS present

169.254.x.x

Possible DHCP problem / APIPA address

No gateway

May reach local network only, not outside

No DNS

Names may fail even if IP reachability works

Do not fix yet. First, describe what you see.

## Slide 22

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

COMMAND DEMO

ping: can I reach the next place?

Ping is a simple reachability test, not the whole answer.

1

ping 127.0.0.1

local TCP/IP stack responds

2

ping <default gateway>

can reach router on LAN

3

ping 8.8.8.8

can reach outside by IP

4

ping google.ca

outside reachability + DNS name works

Closest test first. Then move farther away.

## Slide 23

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

STUDENT EXERCISE

Run the first tests privately

Use your own device if appropriate. Do not change settings.

1. Open Command Prompt or PowerShell.
2. Run ipconfig and privately identify IPv4, default gateway, DNS.
3. Ping 127.0.0.1.
4. Ping your default gateway.
5. Ping 8.8.8.8 and then google.ca.

15 minutes

Submit only: which tests worked or failed — not your full IP details.

## Slide 24

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

DIAGNOSIS MATRIX

What does the result suggest?

This is not perfect, but it gives a useful first direction.

Result

Possible direction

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

## Slide 25

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

MINI-CASE

Teams works on phone, laptop cannot browse

Create a short troubleshooting plan, not a perfect fix.

Case

A student says Teams works on their phone, but their laptop cannot open any websites.

1. What questions would you ask?
2. What would you check first?
3. Which command would you try?
4. What would make this Wi‑Fi?
5. What would make this DNS?

10–15 minutes

## Slide 26

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

DEBRIEF

A good answer has a sequence

Praise clear reasoning more than perfect terminology.

Ask scope

Check connection

Read settings

Ping gateway

Ping IP/name

1. Is it one device or many?
2. Is laptop on Wi‑Fi/Ethernet and connected?
3. Does ipconfig show reasonable IP, gateway, DNS?
4. Can it reach the gateway?
5. Can it reach outside by IP? By name?

## Slide 27

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

OPTIONAL FLEX BREAK

Optional 15-minute break / stretch

Use only if the class is tired or running ahead.

Skip if behind. Use if needed.

Return with: final cheat sheet + exit ticket

## Slide 28

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

KEEP THIS

First troubleshooting cheat sheet

Use this same order whenever a user says connectivity is broken.

1. Clarify the symptom: what exactly fails?
2. Find scope: one user, a few users, or everyone?
3. Check connection: Wi‑Fi/Ethernet/link light/SSID.
4. Check settings: IP address, gateway, DNS.
5. Test close to far: local stack → gateway → outside IP → DNS name.
6. Document what you saw before changing anything.

## Slide 29

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

EXIT TICKET

Before you leave

Answer in Brightspace, Teams chat, or on paper.

1. What is one question you would ask when a user says “Internet is down”?
2. In one sentence, what does the default gateway do?
3. What is the difference between a DNS problem and an Internet problem?
4. Which command showed your IPv4, gateway, and DNS?
5. What still feels fuzzy?

5 minutes

## Slide 30

NETW 1027 • Week 2 Day 2

Powered by AI • instructor reviewed

WRAP-UP

You now have a first troubleshooting method

Next week: network fundamentals, devices, topologies, OSI/TCP-IP, and more practice.

Device

Local network

Gateway

Internet

Service

When communication fails, ask: where on the path did it break?

Instructor note: copy unclear exit-ticket terms into next class opening.
