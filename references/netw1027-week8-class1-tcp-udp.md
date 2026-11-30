# Week8 class1 TCP UDP

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

AI generated, instructor reviewed

## Slide 2

3-HOUR LESSON MAP

Follow one connection end to end

Three connected ideas • two short breaks • one Windows investigation

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

2

01

FOLLOW THE PACKET

Source / destination IP
Local vs remote • Gateway

02

FIND THE SERVICE

Source / destination ports
TCP vs UDP

03

SEE THE PATH

tracert • Hops • Timeouts
Integrated scenarios

REMOTE RHYTHM

Explain  →  poll  →  demo  →  observe  →  debrief     |     Breaks ~75 and 150 min

## Slide 3

CURRICULUM ALIGNMENT

What you’ll be able to do

Week 8 learning goals are explicitly part of NETW 1027 and align with CCNA foundations.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

3

01

Identify common ports

Recognize SSH 22, DNS 53, HTTP 80 and HTTPS 443

02

Read packet addresses

Distinguish source and destination IP

03

Use Windows utilities

Ping • tracert • netsh • nslookup

04

Explain services

Connect ports, transport and application needs

COURSE SOURCES  •  NETW 1027 curriculum + 2026–27 workplan; Cisco CCNA network fundamentals

## Slide 4

WARM-UP

You type https://example.com

DNS has already returned an IP address. What must happen next?

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

4

https://example.com

DNS RESOLVED

1

WHERE?

What is the destination IP?

2

LOCAL?

Same LAN or through the gateway?

3

HOW?

TCP or UDP characteristics?

4

SERVICE?

What destination port?

TODAY’S GOAL  •  Connect network settings to an actual website request.

## Slide 5

30-SECOND RECAP

The five network settings

Each answers a different troubleshooting question.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

5

IP ADDRESS

Who am I on this network?

SUBNET MASK / PREFIX

What counts as local?

DEFAULT GATEWAY

Where do I send off-network traffic?

DNS SERVER

Who looks up a hostname?

DHCP

Who can supply these settings?

## Slide 6

PACKET ANATOMY

A packet needs a “from” and a “to”

At this level, think of a packet as network data carrying addressing information.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

6

SOURCE CLIENT

DESTINATION HOST

IP PACKET

Source: 192.168.1.25

Dest: 203.0.113.10

FIRST QUESTION: “Where is it going?”    THEN: “Which application or service?”

## Slide 7

SOURCE + DESTINATION

Read the address fields first

The same two fields tell a useful troubleshooting story.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

7

SOURCE IP

Where the packet came from.
Example: 192.168.1.25, a private address on a home LAN.

DESTINATION IP

Where the packet intends to go.
It could be a printer, a DNS server, a local PC, or an Internet host.

NEXT DECISION  •  Is that destination local, or should traffic go to the gateway?

## Slide 8

TWO PATHS

Local destination or remote?

The client checks whether the destination is local before it chooses a next hop.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

8

LOCAL PATH

PC

SWITCH

PRINTER

REMOTE PATH

PC

↔

GATEWAY

REMOTE HOST

## Slide 9

QUICK POLL

Local or remote?

Assume every example uses a /24 subnet mask. Decide before the reveal.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

9

A

192.168.10.25 → 192.168.10.80

B

192.168.10.25 → 192.168.20.80

C

10.77.5.22 → 10.77.5.100

D

10.77.5.22 → 8.8.8.8

ASK: Does the PC send directly on the LAN, or to its default gateway?

## Slide 10

CHECK THE REASONING

Local vs remote — reveal

With a /24, these examples use the first three octets to identify the network.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

10

A

LOCAL

192.168.10.25 → 192.168.10.80

Same 192.168.10.0/24

B

REMOTE

192.168.10.25 → 192.168.20.80

Different /24 → gateway

C

LOCAL

10.77.5.22 → 10.77.5.100

Same 10.77.5.0/24

D

REMOTE

10.77.5.22 → 8.8.8.8

Off-network → gateway

## Slide 11

REMOTE DESTINATIONS

The default gateway is the exit door

Non-local traffic is sent to a router as its next hop.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

11

CLIENT

192.168.1.25

↔

GATEWAY

192.168.1.1

REMOTE HOST

203.0.113.10

The gateway is NOT the destination website. It is the next place the client sends remote traffic.

## Slide 12

PACKET JOURNEY

Across several networks

Remote traffic may cross multiple routers before reaching the destination.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

12

CLIENT

LAN

↔

ROUTER 1

↔

ROUTER 2

↔

ROUTER 3

SERVICE

NAT REMINDER

At the network edge, a private source IP may be translated before Internet traffic continues.

## Slide 13

BREAK 1

15

MINUTES

COMING UP

The IP got us to a host.
Which service receives the traffic?

PORTS  +  TCP / UDP

NETW 1027   •   AI generated, instructor reviewed

## Slide 14

NEW QUESTION

IP gets us to the right device…

One server may run several network services at the same IP address.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

14

SERVER

WEB

PORT 80 / 443

SSH

PORT 22

DNS

PORT 53

OTHER

PORT …

IP = host    •    PORT = service

## Slide 15

PORT NUMBERS

Ports are like service doors

Not a perfect analogy, but useful for understanding how applications share one IP.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

15

203.0.113.10

22

80

443

IP ADDRESS

Building address

PORT NUMBER

Service entrance

APPLICATION

Who is inside

## Slide 16

COMMON SERVICES

Four ports worth knowing now

Focus on high-value defaults — not an endless memorization list.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

16

22

SSH

Secure remote administration

53

DNS

Name resolution

80

HTTP

Unencrypted web traffic

443

HTTPS

Web traffic protected by TLS

Reference  •  IANA port registry     |     Curriculum specifically includes SSH, HTTP and HTTPS.

## Slide 17

ADDRESS + SERVICE

A connection has two IP:port endpoints

The client typically selects a temporary source port; the server receives traffic at a service port.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

17

CLIENT

WEB SERVER

192.168.1.25

: 53142

Temporary source port

203.0.113.10

: 443

HTTPS destination port

IP gets us to the host. The port identifies the service endpoint.

## Slide 18

QUICK POLL

Decode this connection

Read the endpoint pair left to right.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

18

10.0.0.55 : 61234    →    203.0.113.80 : 22

1

Which side is the client?

2

Which side is the destination host?

3

Which port identifies the service?

4

What service uses port 22?

## Slide 19

CONNECTION ANATOMY

Reveal: read the endpoint pair

One line tells you where traffic comes from and what it seeks.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

19

SOURCE

10.0.0.55 : 61234

Client, temporary source port

DESTINATION

203.0.113.80 : 22

Remote host, destination port

SERVICE

22 = SSH

Secure remote administration

## Slide 20

TCP VS UDP

Two ways to transport application data

TCP and UDP provide different services to applications.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

20

TCP

UDP

Reliable + ordered

Minimal transport

1

2

3

1

2

3

Order, acknowledgment and retransmission mechanisms

Datagrams without built-in delivery or ordering promises

## Slide 21

TCP

Reliability is built into TCP

Conceptual service characteristics — not a lecture on TCP header flags.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

21

CONNECTION

Establish a connection between endpoints.

RELIABLE

Detect loss and retransmit when needed.

IN ORDER

Deliver a reliable, in-order byte stream.

PORTS

Identify applications and separate flows.

COMMON EXAMPLES: SSH and traditional HTTP/HTTPS commonly use TCP.     Source: RFC 9293.

## Slide 22

UDP

UDP is a minimal transport

UDP sends datagrams without TCP-style connection establishment.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

22

NO SETUP

No TCP-style connection setup.

NO GUARANTEE

UDP itself does not guarantee delivery.

APPLICATION CHOICE

An application may implement its own reliability.

USES PORTS

UDP also identifies application endpoints by port.

DNS commonly uses UDP for ordinary queries, but DNS can also use TCP.    Source: RFC 768 / IANA.

## Slide 23

SIDE-BY-SIDE

TCP vs UDP — compare characteristics

Do not reduce this to “TCP slow / UDP fast.”

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

23

CHARACTERISTIC

TCP

UDP

CONVERSATION

Connection-oriented

Datagrams / connectionless

DELIVERY

Reliable mechanisms

No built-in guarantee

ORDER

In-order byte stream

No built-in guarantee

OVERHEAD

More protocol machinery

Minimal mechanism

EXAMPLES HERE

SSH, HTTP/HTTPS

Ordinary DNS queries

TAKEAWAY   •   The best transport depends on what the application needs.

## Slide 24

REALITY CHECK

A service is not the transport protocol

Do not memorize “one port always means one transport” as an absolute rule.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

24

DNS  •  PORT 53

UDP + TCP

Ordinary queries often use UDP; TCP also plays a role in DNS.

HTTPS  •  PORT 443

TCP + QUIC / UDP

Traditional HTTPS often uses TCP; HTTP/3 uses QUIC over UDP.

COURSE TARGET: Understand ports and compare TCP/UDP characteristics, not every modern protocol variation.

## Slide 25

BREAK 2

15

MINUTES

COMING UP

We’ll make the route visible
with Windows tracert.

HOPS  +  TIMEOUTS  +  LIVE DEMO

NETW 1027   •   AI generated, instructor reviewed

## Slide 26

WINDOWS UTILITY

Ping asks “reachable?” • tracert asks “which path?”

Both provide evidence — neither one alone proves the root cause.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

26

PING

Check reachability and round-trip response time.
Failed ping is not definite proof of failure because ICMP may be filtered.

TRACERT

Trace a path toward a destination and list intermediate hops that return expected control messages.

Use both commands as clues — interpret what the output actually shows.

## Slide 27

BEHIND THE COMMAND

How tracert discovers hops

Windows sends probes with increasing hop limits and builds a path from responding routers.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

27

1

SEND

Start with a small hop limit.

2

EXPIRE

Router returns a time-exceeded message.

3

INCREASE

Send the next probe with a larger limit.

4

BUILD PATH

Continue until reached or the trace ends.

The output displays responding hops and round-trip timing for the probes.   Source: Microsoft Learn.

## Slide 28

VISUAL MODEL

A route is a chain of hops

A non-responding router can still forward packets to later hops.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

28

↔

HOP 1

↔

HOP 2

↔

HOP 3

↔

HOP 4

↔

HOP 5

Responds

Responds

*  *  *

Responds

Responds

A silent intermediate hop does NOT automatically mean the path is broken.

## Slide 29

WINDOWS ACTIVITY

Live demo: trace from your own PC

Read-only commands — no changes to network configuration.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

29

Windows Command Prompt

C:\> tracert google.ca

C:\> tracert example.com

OBSERVE

How many hops?

What is hop 1?

Any  * * *  timeouts?

Did the destination appear?

Are both routes identical?

Privacy: share your observations, not your full network configuration.

## Slide 30

DO NOT PANIC

What does * * * mean in tracert?

The probe did not receive the expected reply before its timeout.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

30

Tracing route to example.net

1    2 ms     2 ms     1 ms    gateway

2   14 ms    13 ms    15 ms    router-2

3     *        *        *      Request timed out.

4   22 ms    23 ms    21 ms    router-4

5   27 ms    25 ms    26 ms    destination

INTERPRET THE WHOLE TRACE

A missing reply at one hop can be due to filtering, rate limiting or silence.

If later hops and the destination reply, the route may still be working.

## Slide 31

STUDENT ACTIVITY

15-minute traceroute investigation

Run one trace, record observations, then compare in the class chat.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

31

1

RUN

tracert example.com

2

COUNT

How many hops are displayed?

3

NOTICE

Are there * * * lines? Do later hops respond?

4

EXPLAIN

What does hop 1 probably represent?

Share observations; you do not need to submit screenshots of private network settings.

## Slide 32

END-TO-END

Put the whole journey together

One website request connects the major Week 8 ideas.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

32

01

DNS

Name → IP

02

DESTINATION

Local or remote?

03

GATEWAY

Forward off-network

04

TRANSPORT

TCP / UDP needs

05

PORT

Which service?

06

PATH

Routers onward

WHERE?  →  LOCAL OR REMOTE?  →  NEXT HOP?  →  WHICH SERVICE?

## Slide 33

CLASS DISCUSSION

Three integrated troubleshooting scenarios

Use evidence from the whole course rather than one “magic” command.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

33

A

192.168.1.25:53000 → 203.0.113.10:443

Which service? Local or remote?

B

Gateway ping works; 8.8.8.8 works; nslookup fails.

Which service should you investigate?

C

tracert shows * * * at hop 5; hops 6–11 and destination reply.

Does hop 5 prove the route is broken?

## Slide 34

CHECK YOURSELF

Exit ticket

Answer briefly before leaving the remote session.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

34

1

Which two IP fields identify “from” and “to”?

2

When does the client use its default gateway?

3

What does a port number help identify?

4

Name one key TCP characteristic.

5

Name one key UDP characteristic.

6

What does tracert show that ping does not?

NOT TODAY   •   OSI memorization • TCP flags • Cisco CLI • Routing protocols • Advanced packet analysis

## Slide 35

REFERENCES

Sources & instructor review

Original course references retained. Network illustrations are AI generated and conceptually reviewed.

AI generated, instructor reviewed

NETW 1027  •  WEEK 8  •  PACKET FLOW

35

NSCC NETW 1027 Course Curriculum

Objectives: packets, source/destination IP, ports and network utilities.

NETW 1027 Official Workplan 2026–27

Week 8: packet flow, TCP/UDP, ports and addressing.

Cisco CCNA Exam / Official Training

Network fundamentals and host-to-host communication.

RFC 9293  •  TCP

https://www.rfc-editor.org/rfc/rfc9293.html

RFC 768  •  UDP

https://www.rfc-editor.org/rfc/rfc768.html

IANA  •  Service / Port Registry

https://www.iana.org/assignments/service-names-port-numbers/

Microsoft Learn  •  tracert

https://learn.microsoft.com/windows-server/administration/windows-commands/tracert
