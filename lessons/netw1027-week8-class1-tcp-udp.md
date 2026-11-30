# NETW 1027 | Week 8 Study Notes | Packet Flow, TCP/UDP, Ports & Tracert

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

Skip to study notes

NSCC training campus  |  NETW 1027  |  Week 8

# From Your PC to a Network Service

**Packet flow · IP addressing · TCP/UDP · Port numbers · Tracert**

Student study notes for the 3-hour remote lesson. Follow one network request from your computer to the service it needs.

Student study guideWindows command examplesPractice + answer key

**PART 01**Follow the packet

**PART 02**Find the service

**PART 03**See the path

Start here

## The big idea

When you type a website address, your computer has to determine **where** to send data, **how** to transport it, and **which service** should receive it. Routers then carry the traffic toward its destination.

1 · NAME**DNS**Hostname → IP

→

2 · ADDRESS**Destination IP**Where is it?

→

3 · ROUTE**Local / Gateway**What next hop?

→

4 · TRANSPORT**TCP / UDP**What behavior?

→

5 · SERVICE**Port**Which endpoint?

→

6 · PATH**Routers**Across networks

This is a learning model. In a real connection, transport information and port numbers are carried with the traffic; these are related decisions, not six separate user actions.

Part 01 · Follow the packet

## IP addresses tell us where data is coming from and going

Start by reviewing five familiar networking settings. They solve different problems, even though they are commonly shown together in Windows.

Identity

### IP address

Identifies your device on an IP network. Example: `192.168.1.25`.

Network boundary

### Subnet mask / prefix

Helps your computer decide what destinations are on the local network. Example: `/24` or `255.255.255.0`.

Exit path

### Default gateway

Usually a router that receives traffic headed for destinations outside your local network.

Name lookup

### DNS server

Answers questions such as “What IP address corresponds to `example.com`?”

Automatic setup

### DHCP

Can automatically supply an IP address and other configuration, often including a gateway and DNS servers.

### Reading a packet

At this course level, think of a packet as network data carrying source and destination address information.

Source PC192.168.1.25

→

IP packetFrom / To

→

Destination host203.0.113.10

- **Source IP address:** the host whose address appears as the sender in the IP packet.
- **Destination IP address:** the host the packet is trying to reach.

The `203.0.113.x` addresses used in examples are documentation addresses. They are illustrative rather than live websites to test.

### Local destination or remote destination?

Before sending IPv4 traffic, a computer determines whether the destination is on the local network or must be reached through another router.

Local

### Same subnet

PC→Switch→Printer

The computer can deliver on the local network. The default gateway is not needed for this destination.

Remote

### Different subnet

PC→Gateway→Remote host

The computer sends traffic toward its gateway so another network can be reached.

### Worked example: /24

Your computer is `192.168.10.25/24`. A destination of `192.168.10.80` is local. A destination of `192.168.20.80` is remote. For **these /24 examples**, the first three octets identify the network; different prefix lengths change the calculation.

### The gateway is not the destination website

192.168.1.25 → 192.168.1.1 → 203.0.113.10

The website still has its destination IP. The gateway at `192.168.1.1` is the **next hop** for leaving the local network. Beyond that gateway, traffic may cross additional routers. A home or campus router might also use **NAT** at the network edge, translating the private source address for Internet access.

### Check your understanding · Local or remote?

Assume every source uses a **/24** prefix. Decide whether the source should send locally or through the gateway.

1. `192.168.10.25 → 192.168.10.80`
2. `192.168.10.25 → 192.168.20.80`
3. `10.77.5.22 → 10.77.5.100`
4. `10.77.5.22 → 8.8.8.8`

Show the answers and reasoning

**A:** Local — both are on `192.168.10.0/24`.  
**B:** Remote — the destination is on a different /24 network.  
**C:** Local — both are on `10.77.5.0/24`.  
**D:** Remote — `8.8.8.8` is not in `10.77.5.0/24`.

Part 02 · Find the service

## IP identifies the host. A port identifies a service endpoint.

A single computer or server can provide several services using the same IP address. Ports allow an application to receive the traffic intended for it. Think of the IP address as a building address and the port as the service door. It is a useful analogy, although not a perfect one.

192.168.1.25:53142 → 203.0.113.10:443

### Source endpoint

`192.168.1.25:53142`  
Client IP plus a temporary source port chosen for this conversation.

### Destination endpoint

`203.0.113.10:443`  
Server IP plus the destination port associated with HTTPS.

### Remember the two different questions

**Destination IP:** Which host do we want?  
**Destination port:** Which service or application endpoint on that host do we want?

### Four common ports to recognize

Common service ports discussed in Week 8

| Port | Service | Typical purpose | Transport note |
| --- | --- | --- | --- |
| **22** | SSH | Secure remote administration | Commonly TCP |
| **53** | DNS | Hostname and IP-address lookups | Commonly UDP; TCP is also used |
| **80** | HTTP | Standard, normally unencrypted web traffic | Commonly TCP |
| **443** | HTTPS | Web traffic protected using TLS | TCP for classic HTTPS; HTTP/3 uses QUIC over UDP |

These are standard/default service ports. Applications can be configured to use different ports. Knowing a port number does not by itself prove which application created the traffic.

### TCP and UDP: two transport choices

TCP

### Reliable, ordered byte stream

- Connection-oriented transport.
- Uses mechanisms to recover from lost data.
- Delivers data to applications in order.
- Uses port numbers to distinguish flows.

**Examples:** SSH and classic HTTP/HTTPS.

UDP

### Lightweight datagram transport

- No TCP-style connection setup.
- No built-in guarantee that packets arrive or arrive in order.
- Applications can provide additional reliability if required.
- Also uses source and destination ports.

**Example:** many ordinary DNS lookups.

Comparison at an introductory networking level

| Characteristic | TCP | UDP |
| --- | --- | --- |
| Communication model | Connection-oriented | Connectionless datagrams |
| Delivery reliability | Built-in reliability mechanisms | No built-in delivery guarantee |
| Ordering | Reliable, in-order byte stream | No built-in ordering guarantee |
| Protocol machinery | More mechanisms for connection and reliability | Minimal transport mechanisms |
| Port numbers | Yes | Yes |

### Watch for these misconceptions

**“UDP always means faster”** is too simple. Performance depends on the application and network. **“One port means only one transport”** is also incorrect: DNS uses both UDP and TCP, and modern HTTPS can use HTTP/3 with QUIC over UDP.

### Practice · Decode a connection

10.0.0.55:61234 → 203.0.113.80:22

1. Which device is the source/client?
2. Which host is the destination?
3. Which number identifies the destination service?
4. What service normally uses that port?

Show the connection answer

The client is `10.0.0.55`, using temporary source port `61234`. The destination host is `203.0.113.80`, and its destination port is `22`, commonly used for **SSH**.

Part 03 · See the path

## Use Windows network utilities as evidence

Once you know which host and service you are trying to reach, tools can help you investigate network behavior. No single command explains every failure.

Reachability

### `ping`

Sends probes and reports replies and round-trip time. A successful reply is useful evidence. A failure does **not** automatically mean the host is down because ICMP traffic might be blocked.

Route observation

### `tracert`

Windows traces toward a destination by provoking responses from intermediate routers. It shows responding hops and timing. It does not necessarily reveal every router in the actual path.

### How `tracert` discovers hops

1. **Send:** start with a small hop limit, called TTL in IPv4.
2. **Expire:** a router may send a message when that limit runs out.
3. **Increase:** try again with a larger hop limit.
4. **Build a trace:** display responding hops until the destination is reached or the trace finishes.

Your PC

→

Hop 1Gateway

→

Hop 2Responds

→

Hop 3\* \* \*

→

Hop 4Responds

→

Destination

A non-responding intermediate hop does not automatically mean the route is broken if later hops or the destination respond.

### Useful commands for this lesson

Open **Command Prompt** on a Windows PC. These examples are observational; they do not change network settings.

```
tracert example.com
tracert google.ca
```

The lesson focuses on `tracert`. You have also encountered other network utilities in NETW 1027, including `ping`, `nslookup` and `netsh`. To reinforce troubleshooting, these optional read-only checks can help distinguish IP reachability from name resolution:

```
ping 8.8.8.8
nslookup example.com
```

### What does `* * *` mean?

One or more probes did not receive the expected response within the timeout. Possible explanations include filtering, rate limiting or a router not returning the reply. **Look at the full trace** before drawing a conclusion.

### A useful distinction

`ping` asks, “Am I receiving responses from this target?” `tracert` asks, “Which intermediate hops respond as I probe toward this target?” Neither command alone proves the precise cause of a connectivity issue.

Student activity · 15 minutes

## Windows `tracert` investigation

This activity matches the classroom exercise. You only need to report observations, not screenshots of your full configuration or private network details.

1. On a Windows PC, open Command Prompt.
2. Run `tracert example.com`.
3. Count how many hop lines were displayed.
4. Look for `* * *`. If one hop does not respond, do later hops respond?
5. Identify what hop 1 probably represents. On a typical home network, it is often the local router/default gateway.
6. If time permits, run `tracert google.ca` and compare what you observe. Routes may differ across students and times.

### Observation worksheet

| Question | Your observation |
| --- | --- |
| Destination traced | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| How many hops were displayed? | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| What is hop 1 likely to represent? | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Did any hop time out? | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| If yes, did any later hop respond? | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Did the destination respond during the trace? | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| What conclusion can you support with this evidence? | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |

Share only what the instructor requests. Avoid posting public screenshots that reveal your full local network configuration, private IP details, or personally identifying information.

Put it all together

## Troubleshooting scenarios and exit ticket

A good technician combines information about addresses, ports, services and the observed path instead of relying on one “magic” command.

### Scenario A · What service?

192.168.1.25:53000 → 203.0.113.10:443

What service is the client probably contacting? Is the destination local or remote, assuming the client is on `192.168.1.0/24`?

Show the answer

The destination service is probably **HTTPS** because the destination port is `443`. The destination is **remote**, so the client will normally use its default gateway. A port is a clue, not proof of the actual application.

### Scenario B · Network works, names fail

The default-gateway ping works, `ping 8.8.8.8` works, but `nslookup example.com` fails. Which service deserves attention next?

Show the answer

**DNS/name resolution** is a reasonable next investigation area. Check the configured DNS server, whether it is reachable, and whether it responds. These observations do not prove that every website or other application will work.

### Scenario C · A silent middle hop

`tracert` shows `* * *` at hop 5, but hops 6–11 and the destination respond. Does hop 5 prove a broken route?

Show the answer

**No.** The intermediate device may simply not answer those probes. The later responses show that packets or probes progressed beyond it at the time of this test. Use the pattern of the trace, not one silent line.

### Six-question exit ticket

1. What two IP address fields identify where a packet came from and where it is going?
2. When does a client use its default gateway?
3. What does a destination port number help identify?
4. Give one characteristic of TCP.
5. Give one characteristic of UDP.
6. What does `tracert` show that `ping` does not?

Show a brief exit-ticket answer key

1. Source IP and destination IP.
2. When traffic is headed outside the local network (assuming a suitable route through the gateway).
3. The requested service/application endpoint.
4. For example, connection-oriented transport or built-in reliable, in-order delivery.
5. For example, datagram transport without a built-in delivery guarantee.
6. Responding intermediate hops along a probed path toward a destination.

### What to focus on for Week 8

Understand **source/destination IPs, the local-versus-remote decision, the role of the gateway, source and destination ports, common service ports, TCP/UDP characteristics, and sensible interpretation of `tracert`**. Advanced TCP flags, detailed headers, routing protocols and Cisco CLI are not the focus of this lesson.

Reference

## Quick glossary

Packet
:   Unit of network data that carries addressing information.

Source IP
:   Address shown as the sender in an IP packet.

Destination IP
:   Address the packet is trying to reach.

Subnet prefix
:   Indicates which address bits identify a local network.

Default gateway
:   Router used to reach off-network destinations when applicable.

Hop
:   Intermediate routing step along a path.

Port number
:   Identifier for a transport-layer application endpoint.

Source port
:   Port used by the sending application; often temporary on a client.

Destination port
:   Port targeted at the receiving endpoint/service.

TCP
:   Connection-oriented, reliable, in-order byte-stream transport.

UDP
:   Datagram transport without built-in delivery or ordering guarantees.

DNS
:   Service commonly used to resolve hostnames into IP addresses.

NAT
:   Translation of network addresses, often at an Internet edge.

Ping
:   Utility that tests whether replies are received from a target.

Tracert
:   Windows utility for observing responding hops toward a destination.

Timeout
:   Expected probe reply did not arrive before the waiting period ended.

Further reading

## References

These sources are carried over from the Week 8 slide deck. The course documents are local NSCC teaching materials; the others are public technical references.

1. **NSCC NETW 1027 Course Curriculum** — course objectives on packet addressing, services, ports and diagnostic tools (local course document).
2. **NSCC NETW 1027 Official Workplan 2026–27** — Week 8 packet flow, transport protocols and port numbers (local course document).
3. Cisco — 200-301 CCNA certification and training — network fundamentals and host-to-host communication.
4. RFC 9293 — Transmission Control Protocol (TCP) — reliability, ordered delivery and ports.
5. RFC 768 — User Datagram Protocol (UDP) — datagrams and transport properties.
6. IANA — Service Name and Transport Protocol Port Number Registry — official service/port assignments.
7. Microsoft Learn — tracert — Windows command behavior and interpretation.

NETW 1027 · Week 8 · training campus  
**AI generated, instructor reviewed**  
Prepared as student study notes based on the Week 8 lecture slides. This guide supplements, rather than replaces, in-class demonstrations.
