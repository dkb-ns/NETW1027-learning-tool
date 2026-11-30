# Network Cabling Connectors Informational NSCC v2

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

NETW 1027  ·  INTRODUCTION TO NETWORKS

NETWORK

CABLING

& CONNECTORS

See it. Understand it. Connect it.

Media • structured cabling • connectors • common cabling tools

NETW 1027   •   AI generated, instructor reviewed

01

## Slide 2

START HERE

Network cabling: the physical side of networking

By the end, you should be able to:

01

IDENTIFY

Recognize common copper, fibre and coax media and connectors.

02

EXPLAIN

Explain the physical path from a workstation to a switch.

03

DESCRIBE

Describe patch panels, keystone jacks and terminations.

04

RECOGNIZE

Recognize common cabling tools and what each tool is designed to do.

NETW 1027   •   AI generated, instructor reviewed

02

## Slide 3

THE CLASSROOM

Where does this Ethernet cable go?

A real network connection passes through several physical components before it reaches the switch.

WORKSTATION

→

WALL JACK

→

PATCH PANEL

→

SWITCH

The physical path exists underneath the IP configuration you see in Windows.

This is structured cabling: permanent building cable plus shorter patch cords.

NETW 1027   •   AI generated, instructor reviewed

03

## Slide 4

NETWORK MEDIA

Three ways to carry a signal

Different physical media, different installation requirements.

Electrical

TWISTED-PAIR

Ethernet to desktops, printers and access points

Light

FIBRE OPTIC

Uplinks, backbone connections and longer distances

Electrical / RF

COAXIAL

Cable broadband, RF and some legacy connections

NETW 1027   •   AI generated, instructor reviewed

04

▶ VIDEO 1  Network Connectors Explained

## Slide 5

COPPER ETHERNET

Four twisted pairs. Eight conductors.

Twisting helps limit interference between signals.

ORANGE PAIR

Pins 1–2 in T568B

GREEN PAIR

Pins 3 and 6 in T568B

BLUE PAIR

Pins 4–5

BROWN PAIR

Pins 7–8

NETW 1027   •   AI generated, instructor reviewed

05

▶ VIDEO 2  Ethernet Cables – UTP vs STP, CAT5/6/7/8

## Slide 6

CATEGORY RATINGS

Cat5e, Cat6 and Cat6A

What students will most often encounter in the field.

CAT5e

Common installed cabling

1 Gb/s

Up to 100 m channel

CAT6

Modern copper installations

1 Gb/s

100 m; 10 Gb/s at shorter runs*

CAT6A

High-performance structured cabling

10 Gb/s

Up to 100 m channel

*Cat6 10GBASE-T distance depends on cable performance and installation conditions; often cited up to 55 m.

NETW 1027   •   AI generated, instructor reviewed

06

Cat7/Cat8 may appear in videos and products; NETW 1027 focuses mainly on Cat5e, Cat6 and Cat6A.

## Slide 7

CONNECTOR CLOSE-UP

The 8P8C modular plug

Usually called an “RJ45” connector in everyday networking.

1

8 contacts

Each conductor terminates at a metal contact.

2

Latch

Secures the plug in the socket.

3

Strain relief

Reduces mechanical stress on the termination.

4

Cable jacket

Use the correct plug for the cable type.

NETW 1027   •   AI generated, instructor reviewed

07

## Slide 8

PINOUT DIAGRAM

T568B: read the colour order

View looking at the plug contacts; orientation matters.

1

White/orange

2

Orange

3

White/green

4

Blue

5

White/blue

6

Green

7

White/brown

8

Brown

Use a printed reference when terminating cable. Understanding the pattern matters more than memorizing it.

NETW 1027   •   AI generated, instructor reviewed

08

## Slide 9

WIRING SCHEMES

T568A and T568B

The blue and brown pairs stay in place; orange and green exchange positions.

T568A

1

2

3

4

5

6

7

8

T568B

1

2

3

4

5

6

7

8

T568A and T568B are both accepted schemes. For this course, use a reference card rather than memorizing the pin order.

NETW 1027   •   AI generated, instructor reviewed

09

## Slide 10

INSIDE THE BUILDING

Plugs, jacks and patch panels

Three hardware pieces with different jobs.

MODULAR PLUG

Used at the ends of many patch cords.

KEYSTONE JACK

Terminates in a wall plate or modular panel.

PATCH PANEL

Makes fixed building cables accessible and organized.

NETW 1027   •   AI generated, instructor reviewed

10

▶ VIDEO 3  What is a Patch Panel?

## Slide 11

FOLLOW THE SIGNAL

From workstation to switch

A channel combines permanent building cable with patch cords at each end.

PC

PATCH

WALL

JACK

HORIZONTAL

CABLE

PATCH

PANEL

PATCH

CORD

SWITCH

PORT

PERMANENT LINK

Typically up to 90 m fixed cable + up to 10 m combined patch cords = 100 m channel.

NETW 1027   •   AI generated, instructor reviewed

11

## Slide 12

FIBRE OPTICS

LC, SC, ST and FC: what are they for?

They all do the same basic job: align optical fibres precisely. The differences are mainly size, locking style and where the connector is commonly used.

Visual examples: LC • SC • ST • FC

Connector shape identifies the mechanical interface — not the network speed.

LC

Small + latch

Modern switches, SFP/SFP+ optics and high-density fibre panels.

SC

Square + push/pull

Building fibre, telecom and patch panels where a larger connector is easy to handle.

ST

Round + twist-lock

Older campus, industrial and lab installations; often seen in legacy multimode fibre.

FC

Round + screw-on

Secure, stable connections in test equipment, precision optics and some telecom systems.

KEY IDEA

LC/SC/ST/FC describe the connector style. They do not by themselves tell you single-mode vs multimode. Check the cable label, transceiver and fibre specifications.

SAFETY

Never look into a fibre connector or optical port.

NETW 1027   •   AI generated, instructor reviewed

12

## Slide 13

OTHER CONNECTIONS

Coax, console and optics

Students may see these in network closets and telecom rooms.

COAXIAL

F-type / BNC in cable, RF and legacy systems.

CONSOLE

Device-management cable; may use USB or RJ45-style console connectors.

TRANSCEIVER

An SFP/SFP+ module accepts the appropriate fibre or copper interface.

What matters: identify the connector AND its purpose.

NETW 1027   •   AI generated, instructor reviewed

13

## Slide 14

STRUCTURED CABLING

Keystone jack: what happens behind the wall plate

A keystone jack provides a fixed termination point for the building cable.

▶ VIDEO 4  How to Wire a Keystone Jack

1  BUILDING CABLE

Solid-conductor horizontal cable arrives from the telecommunications room.

2  TERMINATION

Each conductor is pressed into an IDC slot that matches the printed colour code.

3  WALL PLATE

The keystone snaps into a wall plate or modular panel.

4  PATCH CORD

A short patch cord connects the user device to the jack.

Key idea: the jack is passive hardware. It does not switch, route or assign IP addresses.

NETW 1027   •   AI generated, instructor reviewed

14

## Slide 15

STRUCTURED CABLING

Patch panel: an organized termination point

Patch panels keep permanent building cable organized and make each run accessible at the rack.

▶ VIDEO 5  How to Punch Down a Patch Panel

BACK OF THE PANEL

Permanent horizontal cables are terminated into IDC contacts. Labels and cable management keep runs organized.

FRONT OF THE PANEL

RJ45-style ports expose those permanent runs so short patch cords can connect them to a switch.

PATCH PANEL ≠ SWITCH

A patch panel is passive. A switch is an active network device that forwards Ethernet traffic.

NETW 1027   •   AI generated, instructor reviewed

15

## Slide 16

CABLING TOOLS

Common tools you may see around network cabling

Different tools are used for preparing, terminating, identifying and testing cables.

▶ VIDEO 6  Networking Tools – Hardware

STRIPPER / CUTTER

Removes the cable jacket and trims conductors before termination.

CRIMPER

Attaches a modular plug to a patch cable.

PUNCHDOWN TOOL

Seats conductors into IDC terminals on jacks and patch panels.

CABLE TESTER

Checks conductor mapping and may report faults or cable length, depending on the model.

TONER + PROBE

Places a signal on a cable so the cable can be located or traced.

CERTIFICATION TESTER

Measures whether an installed cabling link meets a performance standard.

You do not need every tool to understand what each category of tool is designed to do.

NETW 1027   •   AI generated, instructor reviewed

16

## Slide 17

CABLE TESTING

Basic Ethernet cable tester: what it can show

A basic wiremap tester checks how the eight conductors connect from one end of the cable to the other.

▶ VIDEO 7  How to Use an Ethernet Cable Tester

MAIN TESTER

REMOTE

1

1

2

2

3

3

4

4

5

5

6

6

7

7

8

8

A straight-through cable normally maps 1→1, 2→2 … 8→8.

Depending on the model, the tester may also show opens, shorts, miswires, split pairs, cable ID or approximate length.

NETW 1027   •   AI generated, instructor reviewed

17

## Slide 18

CABLE IDENTIFICATION

Tone generator + probe: locating a cable

A toner puts an audible/electrical trace signal onto a cable; the probe detects that signal nearby.

▶ VIDEO 8  How to Use a Tone and Probe Set

1

TONE

The tone generator places a trace signal on an isolated cable or pair.

2

PROBE

The handheld probe senses the signal as you move near candidate cables.

3

NARROW DOWN

Signal strength helps locate the most likely cable or termination point.

4

CONFIRM

A separate identification or wiremap test can confirm the cable afterward.

Important: tone-and-probe sets are for cable identification. Exact capabilities and safe connection methods depend on the specific model and circuit.

NETW 1027   •   AI generated, instructor reviewed

18

## Slide 19

TEST EQUIPMENT

Not every “cable tester” does the same job

The name on the box matters less than understanding what the instrument actually measures.

WIREMAP / VERIFIER

Checks conductor-to-conductor mapping. Often reports open, short and miswire conditions. Some models add length or remote IDs.

TDR / LENGTH

Uses signal reflections to estimate cable length or the distance to a change in impedance. Capabilities vary by tester.

LINK / PoE TESTER

May identify live link speed, switch port information, PoE presence or other active-network details.

CERTIFIER

Measures performance parameters to determine whether installed cabling meets a category/channel standard.

A simple continuity PASS does not automatically mean the installed link is “certified Cat6.”

NETW 1027   •   AI generated, instructor reviewed

19

## Slide 20

SAFETY + GOOD HABITS

Before using cabling tools

Tool manuals, equipment ratings and local procedures always take priority.

01

IDENTIFY THE CABLE

Know what you are working on before disconnecting anything.

02

CHECK FOR POWER / PoE

Do not assume a network cable is electrically inactive. Use only tools rated for the situation.

03

FIBRE SAFETY

Never look into fibre connectors or optical transceivers.

04

LABEL + DOCUMENT

Good labels and documentation are part of good cabling practice.

NETW 1027   •   AI generated, instructor reviewed

20

## Slide 21

RECAP

The physical network in six ideas

1

Twisted-pair copper contains four pairs / eight conductors.

2

Cat5e, Cat6 and Cat6A are common Ethernet cabling categories.

3

T568A and T568B are two accepted termination colour schemes.

4

Keystone jacks and patch panels terminate permanent building cable.

5

Patch cords connect devices and switch ports to that permanent cabling.

6

Cabling tools prepare, terminate, identify or test cable—different tools do different jobs.

You should be able to look at a cable, connector, jack or tool and explain its basic purpose.

NETW 1027   •   AI generated, instructor reviewed

21

## Slide 22

REFERENCES + CLASS VIDEOS

Videos and technical references

The videos provide demonstrations and visual context; the slides define the NETW 1027 learning focus.

VIDEOS

1. Network Connectors Explained

2. Ethernet Cables – UTP vs STP, CAT5/6/7/8

3. What is a Patch Panel?

4. How to Wire a Keystone Jack

5. How to Punch Down a Patch Panel

6. Networking Tools – Hardware

7. How to Use an Ethernet Cable Tester

8. How to Use a Tone and Probe Set

TECHNICAL REFERENCES

• TIA-568 structured cabling series — categories, pinouts and channel concepts

• IEEE 802.3 Ethernet standards — media and link-speed requirements

• Klein Tools / Fluke Networks product documentation — examples of cabling tools and testers

• NSCC NETW 1027 course curriculum — physical media, cabling and testing concepts

• Instructor-provided classroom photos and equipment examples

Course scope: recognition and understanding of cabling concepts—not professional installer or certification training.

NETW 1027   •   AI generated, instructor reviewed

22
