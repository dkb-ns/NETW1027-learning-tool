# NETW 1027 Week 2 Day 2 - Connectivity Troubleshooting

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

nscctraining campus

Powered by AI • instructor reviewed

NETW 1027 • Week 2 • Day 2

# Connectivity Troubleshooting

Today we resume from yesterday’s scenario: **“The Internet is down.”** The goal is to turn a vague complaint into clear troubleshooting steps.

## Start Here

Yesterday we reviewed the course and started the big idea that a network is a communication path. Today we slow that idea down and practise how an IT support person investigates a connection problem.

Big idea: troubleshooting is not guessing. It is testing one part of the path at a time.

**Have ready:** Teams chat, this Brightspace page, and a Windows device where you can open Command Prompt or Terminal.

## AI Disclosure

**Powered by AI • instructor reviewed.** Some materials, examples, summaries, activities and slide drafts may be created or improved with AI support.

AI is being used transparently as a teaching and learning support. Students are still responsible for understanding, checking and explaining their own work.

## Learning Goals for Today

By the end of today’s class, you should be able to:

- Explain why “the Internet is down” is not specific enough for troubleshooting.
- Separate a one-device problem from a room-wide or site-wide problem.
- Identify the role of client, NIC, switch, wireless access point, router/default gateway, DHCP and DNS.
- Describe the difference between a LAN problem, an Internet/WAN problem, and a service problem.
- Use `ipconfig` and `ping` as first-look troubleshooting commands.
- Create a short troubleshooting sequence based on symptoms.

Today supports course outcome 1: investigating local area networks to support client connectivity.

## 3-Hour Class Plan

| Approx. Time | Class Activity | Student Action |
| --- | --- | --- |
| 8:30–8:40 | Reset: where we stopped yesterday | Answer quick chat prompt |
| 8:40–9:20 | Scope the outage, core components, DHCP/DNS/gateway | Classify likely failure points |
| 9:20–9:35 | Activity: make vague complaints specific | Write clarifying questions |
| 9:35–9:50 | **Break 1** | Return on time |
| 9:50–10:30 | LAN vs WAN, topology, physical clues, OSI/TCP-IP as a troubleshooting map | Sketch and discuss the network path |
| 10:30–10:45 | **Break 2** | Return on time |
| 10:45–11:25 | Command demo: `ipconfig`, `ping`, diagnosis matrix and mini-case | Run private checks and build a troubleshooting plan |
| 11:25–11:30 | Exit ticket and next week preview | Submit responses |

Optional flex break: use a third 15-minute stretch break if the class needs it, then shorten the final mini-case or debrief.

## Reset: “The Internet Is Down”

A user reports: **“The Internet is down.”**

Before touching the keyboard, ask questions that turn the report into testable symptoms.

1. Is it one device, several devices, or everyone?
2. Is the device using Wi-Fi or Ethernet?
3. Can the device connect to the local network?
4. Does the device have an IP address?
5. Can it reach the default gateway?
6. Can it reach outside IP addresses?
7. Can it reach websites by name?

Chat prompt: list one question you would ask the user before touching the keyboard.

## The Communication Path

Client  
PC / phone

NIC  
Wi-Fi / Ethernet

Switch  
or Access Point

Router  
Default Gateway

Internet  
Service

When something fails, we check the path from closest to farthest.

Support question: where on this path did communication break?

## Core Components: Who Does What?

| Term | Plain-language job | First troubleshooting clue |
| --- | --- | --- |
| **Client** | The device asking for access or a service. | Is the problem only on this device? |
| **NIC** | The network interface: Ethernet, Wi-Fi or cellular. | Is Wi-Fi connected? Is there a link light? |
| **Switch** | Connects devices inside the local network. | Are other wired devices affected? |
| **Access Point** | Provides Wi-Fi access to the local network. | Can wireless devices join the SSID? |
| **Router / Gateway** | Moves traffic between networks. | Can the client ping the gateway? |
| **DHCP** | Automatically gives clients network settings. | Does the device have a proper IP address? |
| **DNS** | Turns names like google.ca into IP addresses. | Can it reach IP addresses but not names? |

## Activity: Who Is Probably Involved?

Match each symptom to a likely starting point: NIC / Wi-FiDHCPDNSGatewayService

1. Laptop says connected, but has a `169.254.x.x` address.
2. You can ping `8.8.8.8`, but `google.ca` does not open.
3. Everyone in the room lost access at the same time.
4. One Ethernet PC has no link light.
5. Only Brightspace is slow; other websites work.

Deliverable: one likely starting point for each symptom. The goal is reasoning, not perfect wording.

## LAN vs WAN

| LAN | WAN / Internet |
| --- | --- |
| **Local Area Network** Home Wi-Fi, classroom network, small office network. | **Wide Area Network** ISP network, campus-to-campus links, Internet paths. |
| Support clue: local printing or local file access may still work. | Support clue: local network works, but outside services do not. |

Support question: is the problem inside our LAN, beyond our gateway, or with a specific service?

## Topology: A Simple Network Map

A topology does not need to be fancy. It is a map that helps us explain connections and troubleshoot.

- What devices are involved?
- How are they connected?
- Where is the gateway?
- What is wired and what is wireless?
- Where would you test first?

Sketch activity: draw a simple home or classroom network path using boxes and arrows.

## A Troubleshooting Map

Today is not a memory test on layers. Use the model as a way to organize symptoms.

| Question | Example clue |
| --- | --- |
| Is the physical or wireless connection working? | Cable unplugged, no link light, wrong Wi-Fi SSID. |
| Does the device have network settings? | Missing IP address, APIPA address, wrong gateway. |
| Can it reach the next hop? | Gateway ping succeeds or fails. |
| Can it resolve names? | IP works, website name fails. |
| Is the service itself down? | Only one website or app is affected. |

## Command Demo: `ipconfig`

`ipconfig` gives a first look at the client’s network settings.

| Field | Question it helps answer |
| --- | --- |
| **IPv4 Address** | Who am I on this network? |
| **Subnet Mask** | What local network am I part of? |
| **Default Gateway** | Where do I send traffic outside my LAN? |
| **DNS Servers** | Who helps me translate names? |

Privacy note: write your own IP, gateway and DNS privately. Do not post private network details publicly unless asked for a safe example.

## Command Demo: `ping`

`ping` asks: “Can I reach this destination?”

| Command | What it tests |
| --- | --- |
| `ping 127.0.0.1` | Can the local TCP/IP stack respond? |
| `ping <default gateway>` | Can the device reach the router on the local network? |
| `ping 8.8.8.8` | Can the device reach an outside IP address? |
| `ping google.ca` | Can the device reach outside and resolve a name? |

A failed ping is a clue, not always the final answer. Some networks block ping, but it is still a useful first learning tool.

## Student Exercise: First Tests

1. Open Command Prompt or Windows Terminal.
2. Run `ipconfig`.
3. Privately identify your IPv4 address, default gateway and DNS.
4. Run `ping 127.0.0.1`.
5. Run `ping <your default gateway>`.
6. Run `ping 8.8.8.8`.
7. Run `ping google.ca`.

Submit only a summary, not your private IP details: “all worked,” “gateway failed,” “outside IP failed,” or “name failed.”

## Diagnosis Matrix

| Result | Possible meaning | Next question |
| --- | --- | --- |
| No IP or `169.254.x.x` | DHCP/settings problem | Can the device reach DHCP? Is Wi-Fi/Ethernet connected? |
| Gateway ping fails | Local connection problem | Wrong Wi-Fi, cable, switch/AP, or gateway issue? |
| Gateway works, outside IP fails | Gateway/ISP/WAN problem | Are other devices affected? |
| Outside IP works, name fails | DNS problem | What DNS server is configured? |
| Only one service fails | Service or browser/app problem | Do other websites/apps work? |

## Mini-Case: Teams Works on Phone, Laptop Cannot Browse

Build a short troubleshooting plan. Do not jump to a perfect answer.

1. Ask whether the phone is using Wi-Fi or cellular.
2. Check whether the laptop is connected by Wi-Fi or Ethernet.
3. Run `ipconfig` and check IPv4, gateway and DNS.
4. Ping loopback, gateway, outside IP, then website name.
5. Use the results to decide whether the issue is Wi-Fi/NIC, DHCP, gateway, DNS or service-related.

A good answer has a sequence: scope → observe → test local → test gateway → test Internet → test name/service.

## Keep This: First Troubleshooting Cheat Sheet

1. **Scope:** one device, several devices, or everyone?
2. **Media:** Wi-Fi, Ethernet or cellular?
3. **Settings:** IP address, gateway and DNS?
4. **Local test:** can it reach the gateway?
5. **Internet test:** can it reach an outside IP?
6. **Name test:** can it reach a website by name?
7. **Service test:** is only one app or website affected?

## Exit Ticket

Answer before you leave:

1. What is one thing you understand better after today?
2. What word still feels unclear: DHCP, DNS, gateway, LAN, WAN, NIC, or something else?
3. In one sentence, what does a default gateway do?
4. If `ping 8.8.8.8` works but `ping google.ca` fails, what is one likely area to check?
5. What should next week’s network fundamentals class help you practise?

## Next Week Preview

Next week we continue with network fundamentals: LAN/WAN, devices, topologies, OSI and TCP/IP models. We will keep returning to the same troubleshooting path and add more detail each time.

Keep the mental model: device → local network → gateway → Internet → service.

NETW 1027 • Week 2 Day 2 • Powered by AI • instructor reviewed
