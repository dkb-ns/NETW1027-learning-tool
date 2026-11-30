# Week4 Class2 Physical Connection Lab Bandwidth Throughput Latency SPEEDTEST Mbps MB

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

NETW 1027

Physical Connection Lab + Bandwidth/Throughput

Week 4 • Tuesday in-person class • 3 hours

Client-support lens: observe the physical path, then test speed and connectivity evidence.

## Slide 2

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Today’s in-person lab plan

3-hour flow with two 15-minute breaks.

8:30–8:40

Safety, scope and quick physical-network recap

8:40–9:05

Bandwidth vs throughput mini-lesson; Mbps/Gbps; bottlenecks

9:05–9:25

Windows link-speed demo: Ethernet/Wi‑Fi link speed vs actual throughput

9:25–9:45

Instructor walkthrough: one client connection end-to-end

9:45–10:00

Break 1

10:00–10:35

Pair activity: trace a real connection and sketch the path

10:35–10:55

Cable/media station + staged physical troubleshooting symptoms

10:55–11:10

Break 2

11:10–11:25

Cable tester, tone/probe, TDR concepts + quick mini-cases

11:25–11:30

Exit ticket and next-week bridge

Course boundary: client connectivity and visible evidence — not Cisco switch configuration.

## Slide 3

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Lab safety and boundaries

Observe and document before touching equipment.

• Only disconnect/reconnect cables the instructor approves.
• Do not change switch, router, Wi‑Fi or IP configuration.
• Do not run campus-wide speed tests unless the instructor approves.
• Handle fibre carefully; do not look into fibre ends or transceivers.
• The goal is tracing and evidence — not “fix everything.”

Professional habit: ask → observe → document → change only when approved.

## Slide 4

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

The path we are looking for

Start at the client. Follow the path toward the network.

Today we add one more question: how fast is the connection supposed to be, and how fast is it actually performing?

## Slide 5

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Speed units: Mbps and Gbps

Students should recognize the labels they see on cables, ports and adapters.

Mbps

• Megabits per second
• Used for older Ethernet speeds, Wi‑Fi rates and many Internet plans
• 100 Mbps is slower than 1 Gbps

Gbps

• Gigabits per second
• 1 Gbps = 1000 Mbps
• Common modern wired LAN speeds include 1 Gbps and 10 Gbps

Shortcut: 1 Gbps ≈ 1000 Mbps. Higher number usually means more potential capacity.

## Slide 6

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Bandwidth vs throughput

Bandwidth is capacity. Throughput is what actually gets through.

High capacity does not always mean high real-world speed.

## Slide 7

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Video setup: bandwidth is capacity

Watch the video for one question: how much data can this connection potentially carry per second?

Bandwidth is usually expressed as a rate: Mbps or Gbps.

Mbps

megabits per second

Gbps

gigabits per second

1 Gbps

about 1000 Mbps

Listening prompt: when the video mentions cable categories or speed, connect it back to the physical media we identified Monday.

Sources used later in this section: Cloudflare Learning Center; Speedtest Glossary; Microsoft Support.

## Slide 8

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Bandwidth: how much data can move per second?

A network “speed” number is a capacity rate. It describes the maximum amount of data the connection could carry each second.

Think of bandwidth as pipe size

100 Mbps

500 Mbps

1 Gbps

More capacity means more data can potentially fit through at once.

Where students will see bandwidth numbers

• Internet plan: 300 Mbps / 50 Mbps
• Ethernet link speed: 1 Gbps
• Wi‑Fi link speed: 433 Mbps, 866 Mbps, etc.
• Speed test download result: 180 Mbps

Key idea: bandwidth is potential capacity, not a promise every download reaches that exact number.

Source: Cloudflare defines bandwidth as maximum data that can pass through a network at a given time.

## Slide 9

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Download speed vs file size

Internet speed is usually shown in bits per second. File size is usually shown in bytes.

The “b” matters

lowercase b = bit
uppercase B = byte
8 bits = 1 byte
Mbps = megabits per second
MB/s = megabytes per second

Example: a 400 Mbps connection is roughly 50 MB/s before overhead and real-world limits.

Discussion: when downloading a large file, what number are you actually watching?

Source: Speedtest Glossary distinguishes Mbps as an internet speed measure from MB as file size.

## Slide 10

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Mbps vs MB: speed vs size

Sources: NIST CSRC Glossary (byte = 8 bits); Speedtest Glossary for speed-test units. GenAI visual created with ChatGPT and instructor reviewed.

## Slide 11

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Why a 100 Mbps connection does not show 100 MB/s

Network speeds are usually advertised in bits per second; file downloads often show bytes per second.

Step 1
100 Mbps means100 megabits per second

Step 2
8 bits = 1 byteso divide by 8

Step 3
100 Mbps ÷ 8≈ 12.5 MB/s

What the student sees:  “My Internet is 100 Mbps, but my download says about 12 MB/s.”

That can be normal: Mbps and MB/s are different units.
Real downloads can be lower again because of Wi‑Fi, server limits, congestion and protocol overhead.

Support habit: check the units before deciding something is slow.

Sources: NIST CSRC Glossary (byte = 8 bits); conversion shown as teaching approximation before overhead and real-world limits.

## Slide 12

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Throughput: what actually gets through

Throughput is the real data rate you experience during a transfer or speed test.

Why lower than bandwidth?

• Wi‑Fi signal and interference
• Shared network use
• Router/firewall processing
• ISP plan or congestion
• Remote website/server limits
• Protocol overhead and retransmissions

Support habit: measure, compare, and look for the bottleneck.

Source: Cloudflare distinguishes bandwidth from throughput and notes throughput can be lower due to multiple factors.

## Slide 13

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Latency: delay, not speed

A connection can have high bandwidth and still feel slow if the delay is high.

Bandwidth

How much data could fit through per second.

Throughput

How much data actually gets through.

Latency / Ping

How long it takes to get a response.

Why students should care

Video calls, games, remote desktops and websites can feel laggy even when download speed is “good.” Latency is usually measured in milliseconds (ms). Lower is better.

Source: Cloudflare explains latency as the time it takes data to pass from one point on a network to another.

## Slide 14

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Speed test results: more than Mbps

For today’s class, students will run a speed test and interpret the evidence — not just chase the biggest number.

Record: connection type, download, upload, ping/latency, jitter, and one sentence explaining what the result means.

Source: Speedtest Glossary defines download/upload speed in Mbps, latency/ping in ms, and jitter as variation in ping over time.

## Slide 15

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Activity: run a speed test carefully

The goal is not to prove whose connection is best. The goal is to understand what the numbers mean.

Steps

1. Identify your connection: wired or Wi‑Fi.
2. Run one speed test. 
3. Record download, upload, ping/latency and jitter.
4. Compare with your Windows link speed if available.
5. Write one evidence-based support note.

Interpretation prompts

• Is download higher than upload?
• Is latency low enough for real-time work?
• Does Wi‑Fi vs Ethernet explain anything?
• Could another link be the bottleneck?
• What would you document before changing settings?

Privacy note: do not post public IP addresses or router/admin information in chat.

Sources: Microsoft Support provides Windows network status/link speed steps; Speedtest Glossary explains speed-test metrics.

## Slide 16

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Bandwidth: the possible capacity

Think of bandwidth as the size of the pipe, road, or link — not a promise of real speed.

training campus

Bandwidth = maximum potential data rate

Common units
Mbps = megabits per second
Gbps = gigabits per second
1 Gbps ≈ 1000 Mbps

Where students see it
Internet plan: 300 Mbps
Ethernet port: 1 Gbps
Switch uplink: 10 Gbps

What it implies
Higher capacity can support more data
It does not guarantee actual performance
The slowest link matters

Support-level takeaway: bandwidth tells us what the connection could handle under good conditions.

Quick question: If a cable is rated for 1 Gbps, does every download run at 1 Gbps?

## Slide 17

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Throughput: the real result

Throughput is what actually gets delivered successfully during a file copy, stream, download, or speed test.

training campus

Throughput = actual data moving successfully

Rated link

1 Gbps

Real transfer

420 Mbps

What changed?

Real-world conditions

Throughput can drop because of
overhead, congestion, retries, packet loss
Wi‑Fi signal/interference or old hardware

Throughput can also be limited by
ISP plan, router/firewall processing
remote website/server speed

Support habit: compare link speed, Internet speed test, and the user symptom.

## Slide 18

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Why throughput is often lower than bandwidth

Actual performance depends on the entire path, not just one cable or one port.

training campus

Question to ask: Which part of the path is the bottleneck today?

## Slide 19

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Mini-discussion: is slow Internet really the Internet?

Use evidence before blaming the ISP.

training campus

Scenario A
Ethernet link speed: 1 Gbps
Internet speed test: 250 Mbps
ISP plan: 300 Mbps
Likely normal

Scenario B
Ethernet link speed: 100 Mbps
Expected: 1 Gbps
Same desk, different cable: 1 Gbps
Suspect cable/port/dock

Scenario C
Wi‑Fi link speed: 72 Mbps
Signal: weak
Near AP: much faster
Suspect distance/interference

For each case, decide what evidence you would record before changing anything.

Physical clues

Link speed

IP settings

Reachability

User symptom

Key point: throughput is a result. Ask which part of the path explains it.

## Slide 20

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Fast link ≠ fast Internet

A 1 Gbps local link does not guarantee a 1 Gbps Internet speed test.

## Slide 21

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Check link speed before blaming the Internet

Link speed reflects the device-to-network connection; actual throughput is usually lower.

Read-only check: Windows Settings/Status, Task Manager, Get-NetAdapter, or netsh wlan show interfaces.

## Slide 22

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Student activity: link speed vs actual speed

Observation only — do not change adapter settings.

Option A: Windows GUI

• Open network status/details for the active adapter.
• Find Link speed or Speed.
• Record Ethernet/Wi‑Fi and the displayed speed.

Option B: Command line

PowerShell:  Get-NetAdapter | Select Name, Status, LinkSpeed
Wi‑Fi:       netsh wlan show interfaces

Answer in plain English

• What is your local link speed?
• Is it Ethernet or Wi‑Fi?
• Would this number necessarily match an Internet speed test?
• What physical issue could reduce the link speed?

Privacy: do not post MAC address, public IP, screenshots with personal details, or router credentials.

## Slide 23

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Instructor walkthrough: one client

Trace the path and discuss speed as one clue.

• Start at one classroom PC or laptop.
• Identify wired or wireless connection.
• Follow to the nearest connection point: wall jack, switch or AP.
• Look for link light, cable category, port label, AP status and power.
• If available, compare link speed to the physical connection you see.

Stop before configuration changes.

## Slide 24

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Pair activity: trace one connection

Sketch the path and record visible evidence.

1

Choose an approved client connection.

2

Record whether it is wired or wireless.

3

Identify visible components from client to switch/AP/gateway as far as practical.

4

Sketch the path on paper or draw.io.

5

Write one support note: “Observed evidence…”

Deliverable: one quick sketch + one support note. Perfection is not required; evidence is.

## Slide 25

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Patch panel + switch: what is the difference?

This is the standard structured-cabling path in many labs/offices.

Patch panel = building cable ends • Switch = active LAN connection point

## Slide 26

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Break 1 — 15 minutes

When we return: media handling and visible clues.

Stretch • water • reset your eyes

Return question: What is the difference between the patch panel and the switch?

## Slide 27

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Cable and media station

Recognize the connection hardware before troubleshooting.

• Identify RJ45 patch cable and Ethernet port.
• Identify fibre if available: cable, connector, transceiver or patch lead.
• Identify wireless AP or consumer router/AP as the radio connection point.
• Compare: mobility, short runs, longer links and reliability clues.

Support habit: visible clues first, commands second.

## Slide 28

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Lab station: speed clues from the physical path

What could explain a slow or limited connection?

Cable category

Cat5e / Cat6 / Cat6A label; damaged or low-quality cable can limit performance.

Port speed

A 1 Gbps PC connected to a 100 Mbps port will negotiate down.

Wi‑Fi signal

Distance, walls and interference can reduce actual throughput.

Bottleneck

The slowest link in the path often limits the experience.

Question to ask: Is this a connection failure, or a performance problem?

## Slide 29

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Physical clues before commands

Start with visible evidence before changing settings.

No link light • wrong Wi‑Fi • power • loose cable • compare another device/location

## Slide 30

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Staged symptom drill

For each symptom, observe first and test second.

• One wired PC has no link light.
• Laptop is connected to the wrong Wi‑Fi.
• Gateway/router appears powered off.
• One cable is loose or damaged.
• Ethernet link shows 100 Mbps where you expected 1 Gbps.

For each case, answer:

• What do you observe first?
• What evidence would you record?
• What command/test would you run second?
• What would you avoid changing?

The goal is a support plan, not a perfect fix.

## Slide 31

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Break 2 — 15 minutes

When we return: tools and documentation.

Stretch • water • reset your eyes

Return question: What does a cable tester help prove that ping does not?

## Slide 32

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Network cable testing tools: beginner view

Cable tester • tone/probe • TDR • observe first

## Slide 33

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Tool reality for this class

If we do not have the tool today, we still learn what it proves.

Tools help answer…

• Is the cable wired correctly?
• Where does this cable go?
• How far away is the fault?
• Is there physical evidence before IP testing?

Tools do not replace…

• Safe observation
• Labels and documentation
• Approved change control
• Clear support notes

## Slide 34

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Combine physical evidence with IP evidence

Use the right clue at the right stage.

Physical

link light • cable • Wi‑Fi • power • link speed

IP settings

IPv4 • subnet mask • gateway • DNS

Reachability

ping gateway • ping outside IP • ping name

Service

one site/service vs many services

This connects Monday’s physical lesson, today’s lab, and the home-network assignment.

## Slide 35

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

A useful support note includes speed clues

Good troubleshooting is good communication.

Weak note

“Internet slow. Tried stuff.”

Useful note

“One PC affected. Ethernet link speed shows 100 Mbps, expected 1 Gbps. Cable jacket says Cat5e, link light present. Same desk cable tested on another PC: 1 Gbps. Suspect NIC/dock/port issue; no settings changed.”

Record the evidence before deciding what to change.

## Slide 36

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Mini-cases: where do you start?

Physical observation, speed clue, IP evidence, or service evidence?

Only one desktop has no link light.

Start physical.

One laptop shows Wi‑Fi link speed 72 Mbps and poor signal.

Start Wi‑Fi/signal/location.

Ethernet link is 100 Mbps on a port that should be 1 Gbps.

Check cable, port and adapter evidence.

Gateway ping works, but speed test is much lower than the ISP plan.

Think bottleneck/congestion/path.

Only Brightspace is slow.

Service/site-specific clue.

Ask students to vote first, then explain the reasoning.

## Slide 37

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Exit ticket

Answer before you leave.

• Define bandwidth and throughput in plain English.
• Why might a 1 Gbps Ethernet link not give a 1 Gbps Internet speed test?
• Name three physical clues you would check before commands.
• What is the difference between a patch panel and a switch?
• What still feels fuzzy?

## Slide 38

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

Next: IPv4 addressing week

Now that the physical path is clearer, we can study IP addressing properly.

• IPv4 address, subnet mask and CIDR at a support level.
• Private addressing, APIPA and loopback.
• How IP settings connect to DHCP, DNS and the default gateway.
• The home-network assignment reinforces real client evidence.

Physical evidence + IP evidence = stronger troubleshooting.

## Slide 39

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

References / sources

Used to support technical accuracy and course alignment.

• NSCC NETW 1027 Course Curriculum and Official Workplan 2026–27 (instructor-provided).
• Microsoft Learn: Get-NetAdapter — basic network adapter properties.
• Cisco: bandwidth most often signifies digital bandwidth; throughput is actual measured bandwidth and can be lower due to medium, distance, noise and protocols.
• TechTarget: bandwidth describes capacity; throughput describes actual transmitted/processed data.
• Microsoft Learn: netsh wlan — Windows wireless management/troubleshooting command.
• IEEE 802.3 Ethernet standards family — Ethernet media and speeds.
• Fiber Optic Association (FOA) Reference Guide — fibre basics and handling.
• Fluke Networks cable testing material — wire map, tone/probe and TDR context.
• GenAI visuals created with ChatGPT image generation; instructor reviewed and adapted for NETW 1027.
• NIST CSRC Glossary: byte is a sequence of eight bits; used to support Mbps vs MB/s conversion explanation.

Instructor note: Students are expected to recognize practical support clues, not memorize certification-level standards.
