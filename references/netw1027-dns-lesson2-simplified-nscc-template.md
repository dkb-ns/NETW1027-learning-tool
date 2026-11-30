# DNS Lesson2 Simplified NSCC TEMPLATE

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

LESSON 2 • NETWORK SERVICES

DNS: Finding Things by Name

A support-focused introduction to name resolution and troubleshooting

CLIENT

SERVICE

EVIDENCE

FIX

AI generated, instructor reviewed

NETW 1027 • DNS

1

## Slide 2

Start with what DHCP already gave us

DNS makes sense once client configuration makes sense

AI generated, instructor reviewed

NETW 1027 • DNS

2

DHCP

Gives the client its network configuration — including a DNS server address.

DNS

Takes a hostname such as www.example.com and returns useful DNS records such as an IP address.

GATEWAY

Moves packets toward other networks after the client knows where it wants to go.

## Slide 3

Warm-up: you know the name — not the address

How does the computer find the server?

AI generated, instructor reviewed

NETW 1027 • DNS

3

www.example.com   →   ?   →   web server

CHAT / DISCUSSION

What piece of information must the computer learn before it can contact the server?

## Slide 4

DNS connects names to addresses

At this level: name → answer → connection

AI generated, instructor reviewed

NETW 1027 • DNS

4

## Slide 5

DNS ≠ DHCP ≠ default gateway

Three services/settings, three different jobs

AI generated, instructor reviewed

NETW 1027 • DNS

5

DHCP

Supplies configuration to the client.

DNS

Resolves hostnames to records such as IPv4/IPv6 addresses.

GATEWAY

Forwards packets beyond the local network.

## Slide 6

Only a few DNS records matter today

Recognize the idea; do not memorize the whole DNS universe

AI generated, instructor reviewed

NETW 1027 • DNS

6

A

Hostname → IPv4 address

Example idea:
www.example.com → IPv4

AAAA

Hostname → IPv6 address

Same naming job, IPv6 answer.

CNAME

Alias → another hostname

Awareness only for this course.

## Slide 7

A simplified DNS lookup

The client usually asks a resolver to do the research

AI generated, instructor reviewed

NETW 1027 • DNS

7

1  CLIENT

“What is the address for this name?”

2  DNS RESOLVER

Looks for/caches an answer.

3  ANSWER

Returns the DNS result to the client.

Root/TLD/authoritative servers exist behind the scenes — useful awareness, not a mastery target today.

## Slide 8

First troubleshooting question: which DNS server is configured?

Read the active adapter — do not change anything

AI generated, instructor reviewed

NETW 1027 • DNS

8

COMMAND PROMPT

C:\> ipconfig /all

LOOK FOR

Active adapter
IPv4 address
Default gateway
DNS Servers

IMPORTANT

Your default gateway and DNS server can be the same device on a home router — but they are still different jobs.

## Slide 9

nslookup: ask DNS directly

Use it to see which resolver answered and what came back

AI generated, instructor reviewed

NETW 1027 • DNS

9

COMMAND PROMPT

C:\> nslookup example.com
C:\> nslookup google.com

NOTICE

Which DNS server answered?
What hostname did you query?
What address/records came back?
Did the query time out or fail?

## Slide 10

Hands-on: DNS Detective

Use your Windows 11 VM — read-only investigation

AI generated, instructor reviewed

NETW 1027 • DNS

10

A  DISCOVER

Run ipconfig /all.

Record:
• IPv4 address
• gateway
• DNS server(s)

B  QUERY

Run:
nslookup example.com
nslookup google.com

Record the DNS server and answers.

C  EXPLAIN

In one sentence:

“What does DNS do for this client?”

## Slide 11

Optional extension: DNS stores more than web addresses

One example only — not an assessment target

AI generated, instructor reviewed

NETW 1027 • DNS

11

COMMAND PROMPT

C:\> nslookup -type=MX gmail.com

WHY SHOW THIS?

MX records help direct email.

The point: DNS is a distributed database of different record types — not just a “website IP lookup” service.

## Slide 12

Windows keeps a DNS cache

Caching makes repeated lookups faster

AI generated, instructor reviewed

NETW 1027 • DNS

12

COMMAND PROMPT

C:\> ipconfig /displaydns

SUPPORT IDEA

Cached answers can remain on the client for a period of time.

You only need to recognize that a local cache exists — not memorize TTL behaviour.

## Slide 13

DNS problem or network problem?

Compare direct IP connectivity with name resolution

AI generated, instructor reviewed

NETW 1027 • DNS

13

IP CONNECTIVITY WORKS

A known IP responds or another IP-based test succeeds.

But a hostname lookup fails.

→ Investigate DNS configuration/resolver.

IP CONNECTIVITY FAILS TOO

Do not assume DNS.

Check local addressing, gateway, link, routing, firewall or broader connectivity first.

## Slide 14

A simple DNS troubleshooting path

Evidence before changing DNS settings

AI generated, instructor reviewed

NETW 1027 • DNS

14

1  Check configuration

ipconfig /all

2  Test IP path

gateway / known IP as appropriate

3  Query DNS

nslookup hostname

4  Compare evidence

IP works + DNS fails?

## Slide 15

Mini-cases: where would you investigate first?

Decide before the reveal

AI generated, instructor reviewed

NETW 1027 • DNS

15

CASE A

IPv4 + gateway look normal.
Direct IP connectivity works.
nslookup example.com times out.

Where next?

CASE B

IPv4: 169.254.55.20
Gateway: blank
Names do not work.

DNS first?

CASE C

nslookup returns an address, but the website still does not open.

Does that prove DNS is broken?

## Slide 16

Mini-cases: reveal

DNS is only one part of the connection

AI generated, instructor reviewed

NETW 1027 • DNS

16

CASE A

Investigate DNS server configuration/reachability and the query failure.

CASE B

No. The APIPA address points to a DHCP/configuration problem first.

CASE C

No. DNS resolved the name. Investigate web/service/firewall/proxy/TLS/connectivity next.

## Slide 17

Exit ticket

Five questions before we leave DNS

AI generated, instructor reviewed

NETW 1027 • DNS

17

What does DNS do?
Which command shows your configured DNS server(s)?
What does an A record represent?
What does nslookup help you investigate?
If IP connectivity works but names fail, which service becomes a likely investigation target?

## Slide 18

Optional awareness: how resolvers find uncached answers

One slide only — not a mastery target

AI generated, instructor reviewed

NETW 1027 • DNS

18

CLIENT

asks resolver

RESOLVER

checks cache / researches

ROOT / TLD

points toward domain

AUTHORITATIVE

provides record data

Most students only need the support takeaway: the client asks a configured resolver and receives an answer.

## Slide 19

Sources & course alignment

Primary references used for this lesson

AI generated, instructor reviewed

NETW 1027 • DNS

19

NSCC NETW 1027 Course Curriculum — DNS, DHCP, gateway and client connectivity troubleshooting.
NSCC NETW 1027 Official Workplan 2026–27 — network services and troubleshooting sequence.
RFC 1034 — Domain Names: Concepts and Facilities.
RFC 1035 — Domain Names: Implementation and Specification.
Microsoft Learn — ipconfig and nslookup command documentation.
ICANN — DNS and root server system background (optional instructor reference).
GenAI visuals created with ChatGPT image generation and reviewed by instructor.
