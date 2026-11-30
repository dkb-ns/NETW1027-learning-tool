# Week4 class1 Physical Networking Remote

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

training campus

NETW 1027

Physical Networking: How a Client Connects

Week 4 • Monday remote class • 3 hours

Powered by AI • instructor reviewed

## Slide 2

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Today’s remote class plan

training campus

3-hour flow with two breaks

9:30

Reconnect: client path and why physical evidence matters

9:45

NICs, ports, link lights and client adapters

10:15

Copper Ethernet: patch cables, wall jacks and short runs

10:35

Break 1

10:50

Switches and APs as connection points

11:20

Copper, fibre and wireless: when each makes sense

12:00

Break 2

12:15

Physical symptoms + remote diagram activity

12:50

Exit ticket and Tuesday lab preparation

Course boundary: client connectivity and visible physical evidence - not Cisco switch configuration.

## Slide 3

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Course-safe focus for Week 4

training campus

We are staying inside NETW 1027: client connectivity and physical infrastructure.

We identify components and evidence: NIC, cable, Wi-Fi, switch/AP, router/gateway.

We do not teach MAC tables, VLANs, Cisco IOS, routing tables or OSI memorization.

Goal: students can follow and describe a client’s physical path to the network.

## Slide 4

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

The client connection path

training campus

Device → local connection → switch/AP → gateway → Internet

## Slide 5

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

What is a network interface?

training campus

A network interface is how the device joins the network.

Ethernet interface: a physical RJ45 port or USB adapter.

Wi‑Fi interface: a wireless radio built into the device or added by USB.

Support question: is the interface present, enabled and connected?

## Slide 6

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

NIC, RJ45, link light and Wi‑Fi adapter

training campus

Start with visible clues before changing settings.

## Slide 7

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Copper Ethernet: the common short run

training campus

Copper Ethernet is common for desks, labs, printers and local patching.

The connector students usually see is RJ45.

A normal workstation path may be PC → patch cable → wall jack → patch panel → switch.

Practical clue: link/activity lights often show whether the local physical connection is alive.

## Slide 8

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Copper Ethernet categories

Students should recognize common cable categories and what they imply.

training campus

Speed words

Mbps = megabits per second
Gbps = gigabits per second
1 Gbps = 1000 Mbps

Support takeaway

Cable category affects supported speed, distance and reliability — it is not just the colour of the cable.

Recognition goal: Cat5e, Cat6 and Cat6A imply different capability.

## Slide 9

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

The 100-metre channel rule

What “up to 100 m” means in a real building.

training campus

100 m is the common Ethernet channel maximum.
The channel includes patch cords at both ends.
Path: PC → patch cord → wall jack → horizontal cable → patch panel → patch cord → switch.
A too-long, damaged or poorly terminated run can cause slow or unreliable connections.
No pin-colour memorization today: focus on recognizing path and symptoms.

PC

→

Patch
cord

→

Wall
jack

→

Horiz.
cable

→

Patch
panel

→

Switch

Question to ask: where could the physical problem be hiding?

Examples of physical faults

loose patch cable
bad wall jack or port
damaged cable
wrong patch-panel connection
no link light

## Slide 10

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Quick check: what can you tell from a cable?

training campus

ACTIVITY

1. Look at the plug: is it seated fully?
2. Look at the port: are link/activity lights present?
3. Look at the cable: damaged jacket, sharp bends, pulled latch?
4. Look at the device: is Ethernet or Wi‑Fi the active connection?
5. Write one sentence: “Before commands, I would check…”

## Slide 11

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Break 1

training campus

15 minutes

When we return: switches and APs as connection points.

Stretch • water • reset your eyes

## Slide 12

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Switches: connection points for the LAN

training campus

At this level, a switch is where wired LAN devices connect.

It gives many devices a place to plug into the same local network.

Support clues: power, link lights, correct port, patching, and whether other devices work.

Leave switch forwarding, MAC tables and VLANs for the next networking course.

## Slide 13

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Patch panel and switch as classroom/lab connection points

training campus

Patch panel

Building cable ends here.

Switch

LAN devices connect here.

## Slide 14

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Wireless: the cable is replaced by radio

training campus

Wi‑Fi is still a network connection, but the client-to-AP link is wireless.

The access point usually connects back to the wired network.

Support clues: correct SSID, signal strength, connected/not connected, and authentication.

Full wireless configuration will come later with the TP‑Link lab.

## Slide 15

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Access point connects wireless clients to the wired network

training campus

Client → Wi‑Fi radio → AP → wired network → gateway/Internet

## Slide 16

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Fibre: why organizations use it

training campus

Fibre uses light instead of electrical signals.

Often used for backbones, long runs, high bandwidth or areas with electrical interference.

Students only need recognition and purpose today, not fibre termination or standards.

Support clue: fibre links require the correct transceiver, cable type and careful handling.

## Slide 17

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Multimode vs single-mode fibre

training campus

Rule of thumb: multimode = shorter building/campus links; single-mode = longer backbone, ISP and building-to-building links.

## Slide 18

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

What students should recognize in the rack

Use the labels and connector types to ask better troubleshooting questions.

training campus

RJ45 copper ports

Patch cables to PCs, printers, phones, APs or wall jacks. Check link lights and labels.

Patch panel

Where building cabling terminates before short patch leads go to the switch.

SFP / SFP+ slots

Modular ports for fibre or copper transceivers, often used for uplinks or longer runs.

LC/SC fibre connectors

Common fibre connector types. Protect ends from dust and never stare into fibre.

Check labels before unplugging anything.
Do not assume “no Internet” is an IP problem if the link light is off.
If fibre is involved, cleanliness, correct transceiver type and matching link type matter.
For NETW 1027, the goal is recognition and safe observation — not configuring uplinks.

Professional habit: observe → document → ask before changing.

## Slide 19

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Copper, fibre and wireless compared

training campus

Copper = short local runs • Fibre = longer/high bandwidth • Wireless = mobility

## Slide 20

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Break 2

training campus

15 minutes

When we return: physical symptoms and a diagram activity.

Stretch • water • reset your eyes

## Slide 21

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Physical symptoms: quick checks

training campus

Observe first: link light, correct Wi‑Fi, power, loose cable, works here?

## Slide 22

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Remote activity: draw the path

training campus

ACTIVITY

1. Open draw.io or sketch on paper.
2. Draw five boxes: Device, Local connection, Switch/AP, Gateway, Internet/service.
3. Add one wired path and one wireless path.
4. Label one place where a physical problem could occur.
5. Submit the image or answer the exit question in Brightspace/Teams.

## Slide 23

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Tuesday preview: follow the real connection

training campus

In person, we will physically trace client connections.

We will identify NICs, cables, wall jacks, switches, APs and routers/gateways.

We will observe before testing or changing anything.

Bring: laptop, curiosity, and your Week 3 client-support mindset.

## Slide 24

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

Exit ticket

training campus

ACTIVITY

1. What is one physical thing you would check before running ipconfig?
2. What is the difference between a switch and an access point at a support level?
3. Why might an organization use fibre instead of copper?
4. What still feels fuzzy before the in-person lab?

## Slide 25

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

References / Sources

training campus

NSCC NETW 1027 Course Curriculum and Official Workplan 2026-27 (instructor-provided).

IEEE Technology Navigator. “Ethernet.” technav.ieee.org/topic/ethernet/

Cisco. “What is Ethernet?” and “What is an Ethernet Switch?” cisco.com

Microsoft Learn. “ipconfig” and “ping” Windows command references. learn.microsoft.com

Fluke Networks. LinkIQ Cable+Network Tester product information, cable testing, wire map, toning, TDR and switch diagnostics. flukenetworks.com / fluke.com

Fiber Optic Association. FOA Reference Guide to Fiber Optics. thefoa.org

Cisco. Wireless LAN/SSID reference material. cisco.com

GenAI visuals created with ChatGPT image generation; instructor reviewed and adapted for NETW 1027.

## Slide 26

NETW 1027 • Introduction to Networking and Security

Powered by AI • instructor reviewed

References / Sources continued

Copper and fibre standards references used for this update.

training campus

• IEEE 802.3 Ethernet standards family — Ethernet media and speeds.
• FS.com copper cabling guide — Cat5e/Cat6/Cat6A performance summary and 10G distance notes.
• Cisco transceiver data sheets — 10GBASE-SR/LR reach examples for multimode and single-mode fibre.
• Fiber Optic Association (FOA) Reference Guide — fibre basics, multimode/single-mode concepts and safe handling.
• Fluke Networks cable testing material — cable testing, wire map and TDR tool context.

Instructor note: Students are expected to recognize media types and practical support clues, not memorize detailed cable-certification standards.
