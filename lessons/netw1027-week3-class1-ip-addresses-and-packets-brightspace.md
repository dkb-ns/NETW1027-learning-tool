# NETW 1027 | IP Addresses, Packets, and Basic Troubleshooting

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Introduction to Networking and Security • Week 3, Class 1

# IP Addresses, Packets, and Basic Troubleshooting

**Starting point:** when someone says “the Internet is down,” a technician needs evidence before making changes. Today we learn what an IP address is, what an IP packet carries, and how a few Windows commands help us investigate network problems.

**Today’s big question:** How does a computer know where to send data, and how can we tell whether it reached its destination?

**Scope:** this is an introduction, not a complete IPv4-addressing unit. Detailed subnetting, CIDR calculations, private address ranges, APIPA, and binary conversion come later.

## 1. Start with an IP address

An **IP address** is a logical address that networked devices use to identify where network traffic comes from and where it is headed. For now, think of it as a mailing address for network communication.

### IPv4 is 32 bits

It is commonly written as four decimal numbers separated by dots.

### Four octets

Example: `192.168.1.25`. Each number ranges from 0 to 255.

### Network identity

An IP address helps devices send data toward another device or service.

192.168.1.25

Four numbers, called **octets**, make up this IPv4 address.

Learn to recognize an IPv4 address. Calculating network boundaries comes in a later lesson.

## 2. Source and destination IP addresses

A network request usually has a **source IP address** (where it starts) and a **destination IP address** (where it is going).

### Source IP

The address of the sending device, such as a laptop.

### Destination IP

The address used to direct the traffic toward a server or another device.

**Laptop**Source IP  
`192.168.1.25`

→

**Router**Forwards traffic toward another network

→

**Server**Destination IP  
`203.0.113.10`

Simplified example using a documentation-only server address. Real Internet connections can involve additional routers and address translation.

**Troubleshooting connection:** incorrect or missing IP settings can stop a computer from communicating successfully.

## 3. What is an IP packet?

An **IP packet** is a unit of information transmitted across IP networks. At this introductory level, focus on three parts: the **source IP**, the **destination IP**, and the **data it carries**.

Source IP address**192.168.1.25**

Destination IP address**203.0.113.10**

Data being carried**Part of a network request or response**

Conceptual packet illustration; real IP packets also contain additional header fields.

**Plain English:** an IP packet is like a labelled package. The addresses tell network devices where the information came from and where it needs to go.

Large exchanges often require multiple packets. They move through the network and are processed by the receiving devices.

## 4. What does a router do?

A **router** connects different IP networks. It checks a packet’s destination IP address and uses its routing information to decide where the packet should go next.

1. **The computer creates traffic** destined for another IP address.
2. **The computer sends traffic to its default gateway** when the destination is outside its local network.
3. **The router examines the destination IP** and determines a suitable next step.
4. **The packet continues toward the destination.** Multiple routers may be involved before it reaches the target network.

**Key idea:** a default gateway is the router address that a device normally uses to reach destinations beyond its local network.

On some networks, features such as address translation can modify addressing along the way. For this class, concentrate on the router’s forwarding decision.

## 5. Quick checkpoint: where would you investigate?

Read each symptom and decide what you would check *first*. You do not have enough evidence to reach a final conclusion yet.

1. One wired computer shows no network connection.
2. A laptop has no default gateway listed.
3. A computer can ping `8.8.8.8`, but `google.ca` does not resolve.
4. Only Brightspace is slow; other websites load normally.
5. A computer shows a Wi-Fi connection but has no usable IPv4 address.

**Check your reasoning**

- No network connection → inspect cable, Wi-Fi connection, adapter status, and related hardware.
- No gateway → inspect IP configuration and whether a gateway has been assigned.
- IP test succeeds but name resolution fails → investigate DNS.
- Only one website is slow → investigate that service, its path, and related application issues.
- Wi-Fi connected but no usable IP → investigate address assignment and IP configuration.

## 6. First Windows tool: `ipconfig`

Use `ipconfig` in Command Prompt or PowerShell to view a Windows computer’s basic IP settings.

```
C:\> ipconfig

IPv4 Address . . . . . . . . . : 192.168.1.25
Subnet Mask  . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . : 192.168.1.1
```

| Field | Question it helps answer |
| --- | --- |
| IPv4 Address | What IP address does this computer have? |
| Subnet Mask | Which destinations are considered local? We will explore the details later. |
| Default Gateway | Which router will I normally use to reach other networks? |
| DNS Servers | Which servers help resolve names such as `google.ca` into IP addresses? Use `ipconfig /all` to view them. |

**Observe first:** do not change the settings for this exercise. Record the values you see and describe anything that appears incomplete.

## 7. Second Windows tool: `ping`

`ping` sends a reachability test to an IP address or hostname. Try a nearby target first, then a more distant target.

| Test | What are we trying to learn? |
| --- | --- |
| `ping 127.0.0.1` | Does the local computer respond through its own IP software? |
| `ping <gateway-IP>` | Can the computer reach its default gateway? |
| `ping 8.8.8.8` | Is an external IP address reachable? |
| `ping google.ca` | Can the hostname resolve, and does the target answer the test? |

A failed ping is not proof that a device or website is down: firewalls and network settings may block ping responses. A successful ping does not prove a website is functioning.

## 8. Student exercise: gather evidence

1. Open Command Prompt or PowerShell.
2. Run `ipconfig`. Find your IPv4 address and default gateway.
3. Run `ipconfig /all` to identify your DNS server(s).
4. Run `ping 127.0.0.1`.
5. Ping your default gateway using its actual address.
6. Run `ping 8.8.8.8`.
7. Run `ping google.ca`.
8. Record which tests succeeded, failed, or timed out. Explain what each result suggests. Do not share your full network configuration publicly.

## 9. Use test results carefully

| Observation | Reasonable first investigation |
| --- | --- |
| `127.0.0.1` does not respond | Check the local computer’s IP software and network settings. |
| The gateway does not respond | Check the local connection, configuration, and gateway; the gateway may also block ping. |
| The gateway responds but `8.8.8.8` does not | Investigate routes, upstream connectivity, or blocked test traffic. |
| `8.8.8.8` responds but `google.ca` cannot be resolved | Investigate DNS and name resolution. |
| Only one website fails | Investigate the website, browser, and service-specific factors. |

## 10. Mini-case: a student cannot open websites

**Case:** Teams works on a student’s phone, but their laptop cannot open any websites.

Develop a short troubleshooting plan. What would you do first, and why?

1. What two clarifying questions would you ask?
2. What would you look for in `ipconfig`?
3. Which ping test would you run first?
4. What results would suggest a local connection problem?
5. What results would suggest a DNS problem?

## 11. Put the request in order

Use the terms from today to explain how a laptop reaches a website. This is a simplified overview.

**Laptop**Creates a request with a destination IP

→

**IP packet**Contains addressing information and data

→

**Gateway/router**Forwards traffic toward the destination

→

**Destination**Receives the network traffic

Think about where a missing IP address, unavailable gateway, or unreachable service would interrupt this journey.

## 12. What to remember

### IP address

Identifies the source or destination for IP communication.

### IP packet

Carries addressing information and network data.

### Router / gateway

Helps traffic move from one IP network toward another.

### `ipconfig` and `ping`

Provide clues about addressing and reachability.

## Exit ticket

1. Explain an IP address in plain English.
2. What three main pieces of information did we identify in an IP packet?
3. What is the purpose of a default gateway?
4. Which Windows command shows your IPv4 address?
5. If you can reach an IP address but not resolve a hostname, what would you investigate?

**Powered by AI • instructor reviewed.** AI-assisted explanations, diagrams, examples, and lesson structure are used as learning supports. Students are responsible for understanding, verifying, and explaining their own work.
