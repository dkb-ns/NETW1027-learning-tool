# Week2 Remote Class NSCC AI

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

NETW 1027

Introduction to Networking & Security

Week 2 • Remote class • Course orientation + what is a network?

Client
phone / PC

Wi‑Fi /
Switch

Router /
Gateway

Internet
Service

Today is not “memorize all the networking terms.”
Today is: learn how to think like IT support when connectivity fails.

Ask questions in chat

React/poll often

Try commands live

1

## Slide 2

3-HOUR REMOTE PLAN

Today’s flow: short explanations, lots of checks

1

Course review

Outcomes, marks, Brightspace, expectations

2

What is a network?

Start with your phone/laptop and follow the path

3

Support mindset

What could be broken when “Internet is down”?

4

First tools

ipconfig, ping, gateway, DNS preview

5

Exit ticket

What made sense? What is still confusing?

Remote rule: every 15–20 minutes, students must do something — answer in chat, vote, draw, identify, or try a command.

2

## Slide 3

COURSE ORIENTATION

What this course is really about

Official focus

Supporting network‑connected devices, troubleshooting, and maintaining connectivity from a client perspective.

Plain English

By December, you should be able to answer: “Why can’t this device connect, and what should I check next?”

Not the goal today

• memorize every Cisco command
• become a network engineer in week 1
• configure voice VLANs or enterprise routing

Goal

Build a practical mental model you can use at a help desk, in a home office, or in a small business.

3

## Slide 4

COURSE ORIENTATION

Four outcomes, translated

1

Investigate local networks

Understand devices, IPs, services, and troubleshooting clues.

2

Build a SOHO network

Make a small wired/wireless network actually work.

3

Trace physical infrastructure

Follow the cable/signal from the device toward the network.

4

Apply basic security

Recognize threats and use practical mitigations.

Everything we do should connect back to these four outcomes.

4

## Slide 5

COURSE ORIENTATION

Marks: practical work matters most

Hands-on labs / practical assignments

40%

SOHO network project

20%

Midterm

20%

Final exam

20%

Class promise: tests will matter, but the course is built around doing, explaining, and troubleshooting.

5

## Slide 6

COURSE ORIENTATION

How we will use Brightspace

Brightspace = course home base

Each week will have:

• Start Here
• Learning goals
• Short resources/videos
• Activities and labs
• Check your understanding
• What to keep for later

PowerPoint = live class guide

During remote class, the slides keep us moving. Brightspace holds the details so you can review later.

Open Brightspace now

Find Week 2

Say “found it” in chat

6

## Slide 7

COURSE TRANSPARENCY

AI use disclosure

Powered by AI • Instructor reviewed

Some course materials, examples, summaries, activities, and slide drafts may be created or improved with AI support.

How students may use AI

Good uses:
• explain a confusing idea
• make practice questions
• summarize notes
• brainstorm troubleshooting steps

What AI cannot replace

You still need to understand, verify, cite when required, and be able to explain your work in your own words.

Class rule: AI is a learning support, not a shortcut around learning.

7

## Slide 8

INTERACTIVE PROMPT

Warm-up: how did you get here?

In chat: What device are you using for Teams today?

Laptop

Phone

Desktop

Tablet

Home / campus
network

Teams
service

Follow-up: wired, Wi‑Fi, or cellular?

8

## Slide 9

CORE IDEA

A network is a path for communication

Your
device

Wi‑Fi AP
or switch

Router /
default gateway

Internet /
ISP

Server /
cloud app

Computer Networking Explained | Cisco CCNA 200-301

Troubleshooting means finding where this path is broken.

9

## Slide 10

GROUP ACTIVITY

Scenario: “The Internet is down”

Question: What does “down” actually mean?

Can the device connect to Wi‑Fi?

Does it have an IP address?

Can it reach the gateway?

Can it reach a website by name?

Is everyone affected or just one user?

In chat: list one question you would ask the user before touching the keyboard.

10

## Slide 11

VOCABULARY WITHOUT OVERLOAD

Core components: who does what?

Client

The device asking for access or a service.

NIC

The network interface: Ethernet, Wi‑Fi, or cellular.

Switch

Connects devices inside the local network.

Router / gateway

Moves traffic between networks.

DNS

Turns names into IP addresses.

DHCP

Automatically gives clients network settings.

11

## Slide 12

NETWORK TYPES

LAN vs WAN: same idea, different scale

LAN
Local Area Network

Examples:
• classroom
• home Wi‑Fi
• small office

WAN
Wide Area Network

Examples:
• ISP network
• campus-to-campus
• Internet paths

Router / gateway is the boundary

Support question: is the problem inside our LAN, or beyond it?

12

## Slide 13

TROUBLESHOOTING MODEL

OSI/TCP-IP: not a memory test today

Use the video as a mental picture: data is prepared, addressed, packaged, and carried.

Today’s takeaway:

• Apps use network services
• Devices need addresses
• Traffic is packaged
• Physical/wireless media carries it
• Troubleshooting checks each layer of the path

Do not memorize layers today

Do understand the idea

13

## Slide 14

LIVE DEMO

First command: ipconfig

Demo only today: students do not need to understand every number yet.

C:\> ipconfig

IPv4 Address

“Who am I on this network?”

Subnet Mask

“What local network am I part of?”

Default Gateway

“Where do I send traffic outside my LAN?”

DNS Servers

“Who helps me translate names?”

Ask students to write down their own IPv4, gateway and DNS — no need to share publicly.

14

## Slide 15

LIVE DEMO

Second command: ping

Ping asks: “Can I reach this destination?”

1

ping 127.0.0.1

Can my network stack respond locally?

2

ping <default gateway>

Can I reach my router?

3

ping 8.8.8.8

Can I reach outside by IP?

4

ping google.ca

Can name resolution + outside reachability work?

Troubleshooting is not guessing. It is testing one part of the path at a time.

15

## Slide 16

INTERACTIVE ACTIVITY

Break/fix mini-case

Case: A student says Teams works on their phone, but their laptop cannot open any websites.

In small groups or chat, decide:

1. What questions would you ask?
2. What would you check first?
3. Which command would you try?
4. What would make this a Wi‑Fi problem?
5. What would make this a DNS problem?

Deliverable: one short troubleshooting plan, not a perfect answer.

5 minutes

Then share

16

## Slide 17

NEXT CLASS

Tuesday preview: touch the network

Identify
ports & NICs

Check
link lights

Run
ipconfig/ping

Draw a
small network

Bring curiosity. We are going to connect the diagram to the actual classroom equipment.

17

## Slide 18

BEFORE YOU LEAVE

Exit ticket

Answer in Brightspace or chat:

1. What is one thing you learned today?

2. What is one networking word that still feels fuzzy?

3. In one sentence: what does a default gateway do?

4. What should Tuesday’s hands-on class help you understand?

18

## Slide 19

WRAP-UP

Keep this mental model

Device

Local
network

Gateway /
Internet

Service

When something fails, ask: Where on the path did communication break?

Next: network fundamentals, devices, topologies, OSI/TCP-IP

19
