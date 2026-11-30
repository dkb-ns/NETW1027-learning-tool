# DHCP 60min REMOTE OwnPC NSCC TEMPLATE

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

LESSON 1 • NETWORK SERVICES

DHCP: Getting Your Network Settings

How clients receive an IPv4 address, mask, gateway and DNS server

CLIENT

SERVICE

EVIDENCE

FIX

AI generated, instructor reviewed

NETW 1027 • DHCP

1

## Slide 2

Today: one service, one clear job

A focused 60-minute remote lesson

AI generated, instructor reviewed

NETW 1027 • DHCP

2

RECALL

5 min
What settings does a client need?

UNDERSTAND

15 min
What DHCP supplies and why

OBSERVE

10 min
Read DHCP evidence safely

INVESTIGATE

15 min
Your own PC: inspect DHCP

TROUBLESHOOT

15 min
APIPA + cases + exit ticket

## Slide 3

A client needs more than an IP address

Four values you already know

AI generated, instructor reviewed

NETW 1027 • DHCP

3

IPv4 address

Who am I?

Example: 192.168.10.25

Subnet mask

Who is local?

Example: 255.255.255.0

Default gateway

How do I reach other networks?

Example: 192.168.10.1

DNS server

Who resolves names?

Example: 192.168.10.1

## Slide 4

DHCP automates client configuration

Dynamic Host Configuration Protocol

AI generated, instructor reviewed

NETW 1027 • DHCP

4

WITHOUT DHCP

Someone manually enters IP, mask, gateway and DNS.

This can work — but it does not scale well.

WITH DHCP

The client asks for configuration and a DHCP server supplies it automatically.

SUPPORT VIEW

Your job is usually not to memorize DHCP internals.

Your job is to recognize whether the client received sensible settings.

## Slide 5

What DHCP commonly gives a client

Think configuration bundle, not just an address

AI generated, instructor reviewed

NETW 1027 • DHCP

5

01  IPv4 address

A usable address for the local network.

02  Subnet mask

Defines the client’s local network.

03  Default gateway

Where off-network traffic is sent.

04  DNS server

Where hostname lookups are sent.

## Slide 6

Behind the scenes: DORA

Useful memory aid — not a packet-analysis exercise

AI generated, instructor reviewed

NETW 1027 • DHCP

6

## Slide 7

DHCP addresses are usually leased

Temporary ownership, automatically managed

AI generated, instructor reviewed

NETW 1027 • DHCP

7

LEASE

A DHCP client normally receives an address for a period of time — a lease.

RENEW

Before the lease expires, the client normally attempts to renew it automatically.

SUPPORT CLUE

You usually inspect lease/DHCP information with ipconfig /all rather than manually changing it.

## Slide 8

DHCP vs static addressing

Both are valid — context matters

AI generated, instructor reviewed

NETW 1027 • DHCP

8

 | DHCP | Static

Who enters settings? | Automatically supplied | Administrator/user

Common clients | Laptops, phones, desktops | Servers, appliances, infrastructure

Main support clue | Check what was received | Check what was manually entered

Common mistake | Wrong/failed lease | Typing error / wrong gateway

## Slide 9

APIPA connects directly to DHCP troubleshooting

169.254.x.x is a clue, not a normal answer

AI generated, instructor reviewed

NETW 1027 • DHCP

9

EXPECTED

A client on a normal DHCP-enabled LAN receives an address appropriate for that network.

CLUE

169.254.x.x

Windows IPv4 link-local / APIPA.

ASK NEXT

Is the correct network connected?
Is DHCP available?
Did other clients get normal settings?

## Slide 10

Windows: inspect DHCP evidence safely

Use your own Windows PC. Read only — do not change network settings.

AI generated, instructor reviewed

NETW 1027 • DHCP

10

COMMAND PROMPT

C:\> ipconfig /all

LOOK FOR

Active adapter
IPv4 address + subnet mask
Default gateway
DHCP Enabled
DHCP Server
DNS Servers

Remote-class note: use the Windows PC you are attending class from. Find the adapter that is actually connected to your home/current network (usually Wi-Fi or Ethernet). Ignore disconnected adapters, VMware adapters, VPN adapters, Bluetooth, and other virtual interfaces for this activity.

## Slide 11

Commands you may encounter

Awareness only — do not run blindly on production or class VMs

AI generated, instructor reviewed

NETW 1027 • DHCP

11

COMMAND PROMPT

C:\> ipconfig /release
C:\> ipconfig /renew

WHAT THEY DO

release gives up a DHCP IPv4 lease.

renew asks DHCP for configuration again.

These commands make sense only when the adapter is using DHCP.

## Slide 12

Hands-on: investigate DHCP on your own PC

Use Windows evidence — no configuration changes

AI generated, instructor reviewed

NETW 1027 • DHCP

12

1  OPEN

Open Command Prompt.

Run:

ipconfig /all

2  FIND

Find the adapter you are actually using:

• Wi-Fi or Ethernet
• Media State = connected
• Has an IPv4 address

3  RECORD

Write down only:

• DHCP Enabled
• IPv4 address
• Subnet mask
• Default gateway
• DHCP Server
• DNS Server(s)

4  INTERPRET

Is your IPv4 address private?
Is DHCP enabled?
Is the DHCP server the same device as your default gateway?
What settings did DHCP provide?

## Slide 13

Your PC tells a story about your network

Compare what you found — values will differ from student to student

AI generated, instructor reviewed

NETW 1027 • DHCP

13

Setting | What to look for | What it tells you

IPv4 address | 192.168.x.x / 10.x.x.x / 172.16–31.x.x | Likely a private address

DHCP Enabled | Yes or No | Automatic vs manual configuration

Default gateway | Often your router | Path to other networks / Internet

DHCP Server | Often your router | Device that supplied the lease

DISCUSS

Did everyone get the same kind of address? Does your DHCP server match your default gateway? It often does on a home network — but DHCP does not have to run on the router.

## Slide 14

DHCP troubleshooting: evidence before changes

A simple support decision path

AI generated, instructor reviewed

NETW 1027 • DHCP

14

1  Correct adapter?

Inspect the connected Wi-Fi or Ethernet adapter.

2  DHCP?

Is DHCP Enabled: Yes or No?

3  Address?

Normal private address or 169.254.x.x?

4  Evidence

Check gateway, DHCP Server, DNS, then compare with another device if needed.

## Slide 15

Mini-cases: DHCP problem or not?

Decide before the answer slide

AI generated, instructor reviewed

NETW 1027 • DHCP

15

CASE A

IPv4: 169.254.28.10
Gateway: blank

User: “My Wi-Fi says connected, but I cannot reach anything.”

What is your first suspicion?

CASE B

Wi-Fi:
IPv4: 192.168.1.27
DHCP Enabled: Yes
Gateway: 192.168.1.1

Websites still will not open.

Does this prove DHCP is broken?

CASE C

ipconfig /all shows Wi-Fi, Ethernet, VMware, Bluetooth and VPN adapters.

Which adapter should you investigate first?

## Slide 16

Mini-cases: reveal

Use the evidence, not assumptions

AI generated, instructor reviewed

NETW 1027 • DHCP

16

CASE A

Likely DHCP/configuration trouble. A 169.254.x.x APIPA address means the client did not receive a normal IPv4 configuration.

CASE B

No. The client has a plausible DHCP configuration. Continue troubleshooting DNS, gateway reachability, Wi-Fi/ISP, firewall, or the destination service.

CASE C

Start with the adapter that is connected and carrying your current network connection — normally Wi-Fi or Ethernet. Ignore unrelated virtual/disconnected adapters.

## Slide 17

Exit ticket

Five questions before we leave DHCP

AI generated, instructor reviewed

NETW 1027 • DHCP

17

What does DHCP stand for?
Name four settings DHCP commonly provides.
What does 169.254.x.x usually suggest?
Which Windows command shows the DHCP server?
On your own PC, was DHCP enabled on the adapter you are using?

## Slide 18

Sources & course alignment

Primary references used for this lesson

AI generated, instructor reviewed

NETW 1027 • DHCP

18

NSCC NETW 1027 Course Curriculum — DHCP, DNS, gateway, SOHO NAT/DHCP, client troubleshooting.
NSCC NETW 1027 Official Workplan 2026–27 — network services and troubleshooting sequence.
RFC 2131 — Dynamic Host Configuration Protocol.
RFC 3927 — IPv4 Link-Local Addressing (APIPA / 169.254.0.0/16).
Microsoft Learn — ipconfig command documentation.
Remote Windows client investigation activity — read-only observation of the student's own active adapter.
GenAI visuals created with ChatGPT image generation and reviewed by instructor.
