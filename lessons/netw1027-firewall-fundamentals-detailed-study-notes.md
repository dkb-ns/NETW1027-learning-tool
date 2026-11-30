# NETW 1027 — Wireless Routers & Firewall Fundamentals | Detailed Study Notes

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NSCC · NETW 1027 · Student Study Guide

# Wireless Routers + Firewall Fundamentals

Detailed class notes from the corrected November 16, 2026 PowerPoint. Learn the principles behind the TP-Link router demonstration, firewall rule decisions and Windows 11 lab.

40-slide source12 study sectionsPacket & protocol diagramsWindows command examplesWorks offline

Start reading ↓Self-check questions

ContentsModule overview
TP-Link HX220 setup
Firewall layers
Packet fields & direction
TCP · UDP · ICMP
Common ports
Firewall policies
NAT & port forwarding
Windows 11 practical
Troubleshooting
Tuesday assignments
Review questions

01 / Orientation · slides 1–2

## What this module covers

This guide follows the **NETW 1027 Wireless Routers + Firewall Fundamentals** classroom presentation. It begins with the TP-Link HX220 router, then explains why firewalls exist, how they evaluate traffic, and how to test rules using the Windows 11 Jump Box and Staff PC virtual machines.

### Router demonstration

Factory reset the HX220, configure WAN and LAN, establish Wi-Fi and prove connectivity.

Slides 3–6

### Firewall theory

Edge, internal and host firewalls; protocols, ports, policies, stateful inspection and forwarding.

Slides 7–28

### Windows 11 practical

Check interfaces and profiles; allow/block ICMP, scope RDP, test TCP 8000 and troubleshoot.

Slides 29–39

**Focus of study:** Explain what traffic is doing and why a rule permits or blocks it. Memorizing which button was clicked is less important than understanding the source, destination, protocol, service and result.

### Terminology students should be able to use

**WAN** (wide area network) refers to the upstream-facing side of a router. **LAN** (local area network) refers to the network serving local devices. A **host firewall** runs on a computer; a **network firewall** protects traffic at a network boundary. **Port forwarding** maps an incoming service on a router to a device and service behind the router.

Presentation reference Slides 1–2 divide the class into a router demonstration, firewall fundamentals and a Windows 11 walkthrough. Tuesday’s students rotate between TP-Link configuration and Windows firewall testing.

02 / TP-Link HX220 · slides 3–6

## Understand and configure the wireless router

### Reboot versus factory reset

#### Reboot

Turns the device off and back on logically. Normal settings—SSID, administrator settings, DHCP configuration and port forwards—should remain.

#### Factory reset

Restores the device to factory defaults. Saved Wi-Fi credentials, LAN/WAN choices and forwarding rules may be erased. Students must configure the device again.

The two operations are not interchangeable. A reboot may clear a temporary fault, whereas a factory reset deliberately removes the current configuration.

### Example topology with two private networks

From classroom slide 4 — TP-Link router connects isolated upstream WAN to its private Wi-Fi LAN

isolated upstream  
**10.77.80.0/24****→**TP-Link HX220  
**Router mode + NAT****→**Wi-Fi LAN  
**192.168.50.0/24**

The router’s **WAN interface** acts as a DHCP *client*: the lab DHCP server provides its upstream address. Its **LAN interface** is typically `192.168.50.1/24` and acts as the gateway for Wi-Fi clients. On the LAN, the HX220 acts as a DHCP *server*, offering client IP addresses, a subnet mask, a default gateway and DNS configuration.

**Important addressing distinction:** `10.77.80.x` is a private RFC 1918 address. Although it is on the TP-Link’s *WAN side*, it is **not a public Internet IP**. A client elsewhere on the isolated upstream lab network may be able to reach it; an arbitrary Internet client cannot assume that it can.

### Configuration sequence

1

#### Connect and discover

Connect the router’s WAN port to the approved isolated lab uplink. Attach a local setup client through Ethernet or the initial Wi-Fi setup workflow.

2

#### Secure management

Set or update the router administrator credentials. Record them only in the approved private location. Do not put passwords in class screenshots or submissions.

3

#### Configure the networks

Select router mode, use DHCP for the upstream WAN connection, set the LAN subnet to the designated classroom example and check the LAN DHCP address pool.

4

#### Configure wireless

Configure the SSID, supported WPA2/WPA3 security and a strong passphrase. Check that the wireless client actually joins the intended SSID.

5

#### Verify and document

Check the WAN lease, LAN IP, DHCP-assigned client information, gateway, DNS and whether a permitted website can be loaded.

### How to verify the client connection

Windows CMD or PowerShellipconfig /all
ping 192.168.50.1
nslookup example.com

A valid Wi-Fi icon means the PC is associated with an access point; it does **not** prove the WAN, DNS or routing is operational. A laptop can connect to an SSID while the router has no valid upstream address.

| Test | What it shows | What failure suggests |
| --- | --- | --- |
| IPv4 address | Client got usable LAN addressing | DHCP or adapter configuration |
| Default gateway | Client knows where to send off-subnet traffic | Missing/incorrect DHCP option |
| `ping 192.168.50.1` | Router LAN reachability (if ICMP allowed) | Wireless isolation, routing or ICMP policy |
| `nslookup example.com` | DNS resolver response | DNS or upstream reachability |
| Permitted website | End-to-end browser/service access | DNS, upstream, firewall or service issue |

03 / Firewall foundations · slides 7–11

## What a firewall does—and where it lives

A firewall applies a security policy to network traffic. The essential actions are to **permit** allowed traffic and **block or reject** traffic that should not pass.

From classroom slide 8 — Firewall inspection, allow and block concepts

### Three layers of protection

From classroom slide 9 — Three firewall layers: edge, data centre and desktop

#### Edge / perimeter

Sits at a boundary between a protected network and an upstream WAN or the Internet. It filters traffic entering and leaving the organization. The classroom visual uses a Cisco Secure Firewall/Firepower example.

#### Data centre / internal

Filters traffic to critical server segments, applications and internal services. Can help restrict which subnets or VLANs may reach sensitive systems.

#### Desktop / host

Runs on Windows 11 or a server. It applies rules to traffic entering or leaving that individual device, even when routing between the two devices works.

Multiple firewall layers create stronger controls because an edge firewall alone cannot enforce every requirement inside an organization. An office PC may be allowed to browse the web, but an unknown system should not necessarily be able to initiate a connection to its file sharing, RDP or administrative services.

### Allow, block and reject

- **Allow / permit:** Matching traffic is accepted according to policy.
- **Block / drop:** Traffic is not admitted; often there is no helpful response to the sender.
- **Reject:** Traffic is refused, potentially with a rejection response. Exact actions vary by product.

Firewalls may run as physical appliances, virtual machines or operating-system software. Firewall responsibilities can also appear at different positions along the route—this is why “the firewall” is not always just one device.

**Example to remember:** A Windows Staff PC could reach the Internet for updates while refusing an unsolicited RDP connection. Those outcomes are not contradictory; the connections have different sources, directions, destinations and services.

04 / Reading network traffic · slides 12, 15–17

## Read a packet's “shipping label”

For basic firewall decisions, pay attention to **who sent the traffic**, **where it is going**, **which protocol is being used** and **which service or message type is requested**.

From classroom slide 12 — Packet shipping label: source IP, destination IP, protocol and destination port

#### The classroom TCP example

**Source:** Jump Box `192.168.50.21` → **Destination:** Staff PC `192.168.50.20` → **Protocol:** TCP → **Destination port:** 3389 (Remote Desktop).

A simplified firewall question is: *Does the rule permit a TCP connection from this source IP to this destination IP on TCP port 3389?*

### Source IP versus destination IP

The **source IP** identifies the device that sent the packet. The **destination IP** identifies the intended receiver. The same computer can be a source in one packet and a destination in the response. TCP and UDP also normally have **source ports**—usually temporary client-side ports—and destination ports identifying the service.

### Inbound and outbound depend on perspective

From classroom slide 16 — Inbound and outbound perspective including TCP and UDP

When the Jump Box initiates RDP to Staff PC, the outgoing request is **outbound from the Jump Box** and **inbound to Staff PC**. Direction always refers to the computer or firewall interface whose perspective you are using.

#### TCP example: Remote Desktop

`192.168.50.21 → 192.168.50.20`  
**TCP 3389**. Staff PC evaluates the incoming request using its applicable inbound rules.

#### UDP example: DNS

`192.168.50.21 → 8.8.8.8`  
**UDP 53**. A DNS client sends a question and normally receives a response using UDP.

### Five questions a rule answers

1. **Who?** What source device/address or subnet is matching the rule?
2. **To where?** What destination device/address or segment is targeted?
3. **Which protocol?** TCP, UDP, ICMP or another protocol?
4. **Which service or message?** Destination TCP/UDP port, or ICMP type?
5. **What action?** Permit/allow, block/drop or reject?

**Extra context:** Many real rules also depend on direction, interface, zone, network profile, application or identity. In Windows Defender Firewall, the active profile and the rule’s remote-address scope are particularly important.

05 / TCP, UDP and ICMP · slides 18–21

## The three protocols you'll use in this lab

### TCP — reliable, ordered transport

TCP establishes a connection and offers reliable, ordered delivery of a byte stream. The presentation summarizes it as **connect → transfer → acknowledge**. In practice, TCP uses acknowledgements and retransmission to deal with missing data. Typical examples include SSH on port 22, HTTP on 80, HTTPS on 443, and Remote Desktop on 3389.

1. Establish connection**→**2. Exchange application data**→**3. Acknowledge / retransmit

### UDP — send without a TCP-style connection setup

UDP sends datagrams without establishing a transport-layer connection like TCP does. UDP itself does not guarantee receipt, sequence or automatic retransmission. Applications may add their own reliability mechanisms where needed.

From classroom slide 20 — DNS uses UDP for typical requests and replies

**Classroom example:** A DNS client sends a query to a DNS server over **UDP 53** and receives a response. DNS can also use TCP 53. Another common UDP example is HTTP/3 using QUIC over UDP 443.

### ICMP — network control and diagnostic messages

From classroom slide 21 — ICMP Echo Request and Echo Reply

`ping` uses **ICMP Echo Request** and **Echo Reply** messages for IPv4 testing. ICMP is not a TCP or UDP service and therefore does **not** have a TCP/UDP destination port. ICMP firewall policy may instead match the message type and code.

**Crucial troubleshooting lesson:** A ping timeout does not prove that TCP 3389 (RDP) or TCP 8000 (test web service) is blocked. ICMP and TCP are different protocols, and the target computer might allow one while blocking the other.

| Protocol | Characteristics | Example | Rule typically matches |
| --- | --- | --- | --- |
| TCP | Connection-oriented, reliable and ordered | RDP, SSH, most HTTP/HTTPS | IP, protocol TCP, port |
| UDP | Datagrams without TCP-style setup or guarantee | DNS queries, QUIC | IP, protocol UDP, port |
| ICMP | Diagnostics and control | Ping Echo Request | IP, protocol ICMP, type/code |

06 / Recognizing services · slide 22

## Common ports and their purposes

A **port number** helps identify which application or service should receive TCP/UDP traffic on a host. Think of an IP address as the building and a port as a designated service entrance. Ports are *not* a security feature by themselves; policy determines who can reach the service.

From classroom slide 22 — Common TCP and UDP service ports

| Port | Protocol | Common service | Why students should recognize it |
| --- | --- | --- | --- |
| **20/21** | TCP | FTP | Legacy file transfer; 21 is control, 20 is associated with active-mode FTP data |
| **22** | TCP | SSH | Encrypted remote command-line administration |
| **23** | TCP | Telnet | Older unencrypted remote terminal protocol |
| **25** | TCP | SMTP | Mail transfer between servers |
| **53** | UDP/TCP | DNS | Name resolution and other DNS operations |
| **80** | TCP | HTTP | Ordinary web requests |
| **110** | TCP | POP3 | Traditional email retrieval |
| **139** | TCP | NetBIOS Session Service | Legacy Windows file sharing (not the same as direct SMB over TCP 445) |
| **143** | TCP | IMAP | Email retrieval and synchronization |
| **443** | TCP / UDP | HTTPS / HTTP/3 | Secure web traffic: TCP for classic HTTPS, UDP for QUIC/HTTP/3 |
| **445** | TCP | SMB | Modern Windows file-sharing protocol |
| **3389** | TCP / UDP | RDP | Microsoft Remote Desktop connection traffic |
| **8000** | TCP in our lab | Temporary Python web server | Teaching/test service, not a universal requirement for HTTP |

**About 18080 versus 8000:** The router demonstration uses `18080` as the *incoming WAN port*, translating to `8000` on the web server inside the LAN. You should know what each port represents; they do not have to be identical.

07 / Firewall rules and policy · slides 13–15, 23–25

## Write a firewall rule like a sentence

The same underlying rule logic appears in pfSense, Cisco Secure Firewall and Windows Defender Firewall. Their management screens differ, but a rule still asks which traffic to match and what decision to make.

### Stateful inspection

From classroom slide 23 — Stateful firewall and established return traffic

A **stateful firewall** tracks permitted conversations. For example, if a Windows computer initiates an allowed outbound HTTPS connection, the matching response traffic can generally return without requiring a broad separate inbound allow rule. A completely new, unrelated inbound RDP connection is not treated as a reply to that HTTPS session.

### Example: Cisco access-control policy

From classroom slide 14 — Cisco-style access control rule and DMZ explanation

In the presentation’s *schematic* Cisco example, an outside zone is allowed to reach a web server in the DMZ using TCP 443. The example represents common rule concepts and is **not a screenshot of an actual Cisco console**.

**DMZ (demilitarized zone):** A dedicated, controlled network segment for systems that must accept connections from less-trusted networks, often public-facing web servers. It separates those services from the internal employee LAN; a DMZ is not simply “turning off the firewall.” Connections between DMZ and internal network still need appropriate policies.

### Example firewall policy matrix

From classroom slide 24 — Sample inbound and outbound firewall policies

Read each row as a sentence. For example: **Allow inbound TCP traffic from Jump Box 192.168.50.21 to Staff PC 192.168.50.20 on destination port 3389.**

| Direction | Source | Destination | Protocol | Service / type | Decision |
| --- | --- | --- | --- | --- | --- |
| Inbound | `192.168.50.21` | `192.168.50.20` | TCP | 3389 / RDP | **Allow** |
| Inbound | Any | `192.168.50.20` | ICMPv4 | Echo Request | **Block** |
| Inbound | `192.168.50.30` | `192.168.50.20` | TCP | 8000 / web test | **Allow** |
| Outbound | `192.168.50.21` | `8.8.8.8` | UDP | 53 / DNS | **Allow** |

Instructor clarification The rows are examples, not changes already made in your VMs. The destination for an inbound Windows host-firewall rule is the host itself; the rule also needs to apply to the correct network profile. On an actual edge firewall, the location and direction of the rule may be expressed through zones or interfaces rather than “inbound to Windows.”

### Least privilege: specific beats “allow from anywhere”

#### Too broad

Allow inbound TCP 8000 from **any source** on all profiles. Anyone with network reachability can attempt the service.

#### Better

Allow inbound TCP 8000 only from the designated lab Jump Box or explicitly authorized IP range, using the correct network profile.

A precise allow rule can still be undermined by another broader rule. When testing source restrictions, check **all existing effective allow rules** that could also permit the traffic.

### pfSense versus Cisco versus Windows (conceptual comparison)

| Platform | Where policy normally appears | Extra detail to check |
| --- | --- | --- |
| pfSense | Firewall → Rules on selected interface | Interface direction, protocol, source, destination, port |
| Cisco Secure Firewall | Access-control policies | Zones, networks, ports, applications and inspection criteria |
| Windows 11 | `wf.msc` → Inbound/Outbound Rules | Network profiles, scope, protocol/port, action and enabled state |

08 / NAT and forwarding · slides 26–28

## NAT translates; a firewall decides

**Network Address Translation (NAT)** changes addressing or port information to let traffic traverse an address boundary. **Firewall rules** decide whether traffic is allowed. They are related features in a SOHO router but they are not interchangeable.

### Port forwarding: external TCP 18080 → internal TCP 8000

From classroom slide 27 — TP-Link TCP 18080 external port forwarding to internal port 8000

upstream-side client  
**10.77.80.x:18080****→**HX220 router  
**TCP 18080 → TCP 8000****→**Internal web server  
**192.168.50.10:8000**

The example web server listens on `192.168.50.10:8000`. A client on the reachable isolated upstream network uses the HX220's assigned WAN address with the external port `18080`. The router matches the forwarding rule and delivers the request to the LAN server on port `8000`.

#### Example request

`http://<lab-WAN-IP>:18080/`

Substitute the assigned address only in an authorized isolated lab. The client must be on a network that can route to that private WAN address.

### Four conditions for a successful forwarding test

1. **Correct WAN address:** Check the current lab-assigned `10.77.80.x` lease.
2. **Stable internal target:** Use the intended server IP, e.g. a reserved `192.168.50.10`.
3. **Listening application:** Confirm the web server is actually listening on TCP 8000.
4. **Matching policy and reachability:** The router forwards the request and the destination host firewall permits the intended source.

**Router mode only:** The HX220’s NAT and port forwarding are router-mode features. In access-point mode, it bridges traffic instead of providing the same WAN-to-LAN NAT translation.

Port forwarding exposes an internal service to an outside segment. A translation rule does not create the application, guarantee it is running or override every firewall. The goal in this classroom demonstration is to understand the flow—not to expose a service to the public Internet.

09 / Windows 11 Firewall · slides 29–36

## Hands-on Windows firewall investigation

Each student uses two standalone Windows 11 virtual machines in Proxmox: a **Jump Box** that initiates tests and a **Staff PC** that receives them. The sample IPs below are from the presentation. Confirm your own VM addresses before running any commands.

From classroom slide 31 — Jump Box and Staff PC lab connections

### Network profiles: Public, Private and Domain

From classroom slide 30 — Windows firewall network profiles

- **Public:** Intended for less-trusted networks. Usually a more restrictive choice.
- **Private:** A network designated trusted or private by the user or administrator.
- **Domain:** Applies automatically when Windows recognizes/authenticates the appropriate domain network; your standalone classroom VMs are *not domain-joined*.

View the current category with `Get-NetConnectionProfile`. A firewall rule that applies only to Private may not work on a machine currently using Public.

### Demo 1 — establish a baseline

From classroom slide 32 — Baseline Windows network checks

Jump Box PowerShellipconfig /all
Get-NetConnectionProfile
ping 192.168.50.20
Test-NetConnection 192.168.50.20 -Port 3389

Record results before changing any rule. A working ping does not establish that RDP is enabled or listening; a failed RDP test may reflect a stopped service, a blocked port, wrong addressing, or a profile/rule mismatch.

### Demo 2 — ICMP Echo Request: block, test, allow, retest

1

#### Baseline

From Jump Box run `ping <Staff-PC-IP>`; record success or timeout.

2

#### Inspect rule

On Staff PC open `wf.msc`, find inbound ICMPv4 Echo Request rules and inspect whether one matches the active profile.

3

#### Modify in a controlled way

Temporarily block or allow the matching ICMPv4 Echo Request traffic as instructed, without disabling the whole Windows firewall.

4

#### Retest and restore

Run the ping again, record what changed, and return the rule to its starting state.

**Why ping is a useful exercise:** It changes one clear variable—the ICMP Echo Request policy—and lets you observe how a firewall can affect diagnostics without necessarily affecting web or RDP traffic.

### Demo 3 — restrict RDP to one approved source

From classroom slide 34 — Restricting RDP to an approved source IP

On Staff PC, allow Remote Desktop only from the Jump Box IP listed in the rule scope. Test from the allowed Jump Box and, where the instructor authorizes it, from another source that is not in the permitted scope.

1

#### Verify service

Confirm that Remote Desktop is enabled on the Windows 11 Education target and the correct user is authorized to connect.

2

#### Inspect existing allow rules

In `wf.msc`, inspect the Remote Desktop inbound rules for enabled status, protocols and network profiles.

3

#### Scope the allowed remote IP

In rule **Properties → Scope**, use the approved Jump Box as the allowed remote address. Check that another broad RDP allow rule does not bypass that restriction.

4

#### Test and document

Use `Test-NetConnection <Staff-PC-IP> -Port 3389` from Jump Box and record the result. Restore any changes the instructor asks you to undo.

### Demo 4 — a firewall rule cannot create a web server

From classroom slide 35 — Test a temporary web server on TCP 8000

Start a temporary HTTP service on Staff PC, then test it from Jump Box. The service should listen on TCP 8000. Opening the firewall without starting the service will not create a listener.

Staff PC (PowerShell; Python installed)mkdir C:\FirewallLab -ErrorAction SilentlyContinue
Set-Location C:\FirewallLab
python -m http.server 8000

Jump Box (PowerShell)Test-NetConnection 192.168.50.20 -Port 8000

If Python is not installed or the intended command differs from the actual machine, use the instructor-approved equivalent listener. The important learning target is separating *service state* from *firewall policy*.

**Keep it a controlled classroom service:** Use an empty, approved lab directory—not a folder containing confidential files—and stop the temporary server when you finish.

### Demo 5 — authorized source versus other source

Configure a TCP 8000 allow rule whose remote-address scope includes one approved Jump Box but not another. From the approved source, the HTTP request should be permitted if the service is listening and the route is working. From another source, it should be blocked when no other matching allow rule exists.

#### Expected: approved source

Remote IP matches the scoped allow rule. The TCP test succeeds when the service and network path are functional.

#### Expected: other source

Remote IP is not listed. Default inbound policy blocks the traffic, assuming no broader allow rule applies.

**Keep the Windows firewall enabled.** Troubleshoot the matching rule rather than disabling host security to make a test work.

10 / Troubleshooting workflow · slide 37

## When traffic fails, follow the evidence

Work methodically from the basic facts outward: right IP → route → listening service → matching rule. Each test should answer a specific question.

#### 1. Right addresses?

Check the source and destination IPs, masks and gateways. On Windows, run `ipconfig /all`.

#### 2. Reachable path?

Confirm that the systems are on reachable subnets. Ping can help but a failed ping may only mean ICMP is blocked.

#### 3. Listening?

Check that the intended application is running on the correct port and address. A firewall exception alone is not enough.

#### 4. Rule match?

Review protocol, port, source scope, direction, enabled state, active network profile and any competing rules.

| Observation | Possible cause to investigate |
| --- | --- |
| Wireless connects but no website loads | WAN DHCP lease, DNS resolution, upstream connectivity or firewall |
| Ping fails but HTTPS works | ICMP blocked independently of TCP/UDP web access |
| TCP 3389 fails but ping works | RDP not enabled/listening, host firewall or user authorization |
| TCP 8000 fails after allow rule | No listener, wrong destination/port, mismatched scope/profile or another filter |
| Forwarding works on LAN but not WAN | Wrong WAN lease, external port mapping, reachable client network or firewall |

**Do not confuse outcomes:** Timeout, rejected/refused connection, failed DNS lookup and successful ICMP reply are different observations. Write down exactly what happened instead of diagnosing everything as “the firewall.”

11 / Tuesday practical · slide 38

## Practical review

Review router configuration, DHCP, wireless security, NAT, host firewall profiles, ICMP and TCP connectivity in an authorized isolated lab. See Brightspace for graded tasks.

12 / Review and self-check · slides 39–40

## Can you explain the traffic?

Use these questions to check your understanding. Select a question to reveal the explanation.

1. Why can HTTPS work while incoming RDP is blocked?

They are different services and usually different connection directions. A stateful firewall may allow an outbound HTTPS conversation and its matching return packets without accepting a new inbound RDP request on TCP 3389.

2. Why can ping time out while a website works?

Ping uses ICMP, whereas a typical website uses HTTP/HTTPS over TCP (and some HTTP/3 uses UDP). Firewall policy may block ICMP Echo Request while allowing web traffic.

3. Why might TCP 8000 fail even with an Allow rule?

The target application may not be running or listening, the address may be wrong, the profile or source scope may not match, or another network filter may be in the path.

4. Is 10.77.80.x a public Internet address?

No. It is private address space. In this fictional topology, it represents the TP-Link’s WAN-side address on the isolated upstream network.

5. What is the difference between router WAN DHCP and LAN DHCP?

On the WAN, the TP-Link acts as a DHCP client and requests configuration from the lab DHCP server. On the LAN, it serves DHCP leases to Wi-Fi clients.

6. What does “allow TCP 3389 from 192.168.50.21 to 192.168.50.20” mean?

A specific source, the Jump Box, may initiate TCP traffic to the Staff PC’s Remote Desktop service on destination port 3389, provided the rule matches the relevant profile/direction and the service is available.

7. What does a DMZ accomplish?

It places externally reachable services on a controlled, separate network segment instead of placing them directly on the protected internal LAN. Firewall policies still regulate traffic across boundaries.

8. Why does the forwarding demo use port 18080 and port 8000?

18080 is the port contacted on the TP-Link’s WAN interface. The router maps it to port 8000 on the internal web server at 192.168.50.10. The external and internal port numbers can differ.

9. Which three things must you confirm before blaming Windows Firewall?

Confirm correct addressing/path, a listening target service, and that you are testing the intended protocol/port. Then inspect the Windows firewall profile, scopes and effective matching rules.

10. What is the key difference between TCP, UDP and ICMP?

TCP provides a reliable ordered connection-oriented transport. UDP sends datagrams without TCP-style connection setup or delivery guarantees. ICMP supplies network diagnostic/control messages such as Echo Request, not TCP/UDP service ports.

### Official vendor documentation referenced in the presentation

- Netgate / pfSense — introduction to firewall rule lists
- Cisco — Secure Firewall / Firepower support materials
- Microsoft Learn — configure Windows Firewall

**Source and scope.** Prepared from the corrected 40-slide NETW 1027 PowerPoint (November 16, 2026). Images are taken from that deck. Explanations and lab walkthrough wording are expanded as study support; example firewall rules and sample IP addresses are teaching illustrations, not claims that these policies are currently configured. Screens on the Cisco and pfSense slides are schematic examples, not authentic vendor-UI captures.

↑ Back to top
