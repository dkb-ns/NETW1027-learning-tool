# NETW 1027 Week 4 Day 2 — Physical Connection Lab, Bandwidth, Throughput & Latency

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Introduction to Networking and Security • Week 4 • Tuesday in-person class

# Physical Connection Lab + Bandwidth, Throughput & Latency

Today we connect the physical network path to the performance numbers students see every day: Mbps, Gbps, download rate, throughput, latency, jitter, and link speed.

Powered by AI • instructor reviewed

## Learning goals

**Trace the physical path**Follow a client connection through approved classroom/lab connection points.

**Read speed labels**Recognize Mbps and Gbps on adapters, switch ports, Internet plans, and speed tests.

**Explain performance**Distinguish bandwidth, throughput, latency, and jitter in plain language.

**Use evidence**Compare link speed, speed-test results, and visible physical clues before changing settings.

## 1. Speed units: Mbps and Gbps

Network performance is usually described as a **rate**: how much data can move per second.

### Mbps

**Megabits per second.** You may see this on Internet plans, Wi-Fi connections, older Ethernet links, and speed tests.

### Gbps

**Gigabits per second.** 1 Gbps is approximately 1000 Mbps. Modern wired LAN links commonly operate at 1 Gbps, with faster links also used in networks.

**Support takeaway:** a larger Mbps/Gbps number means greater potential capacity. It does not guarantee that every download will run at that rate.

## 2. Bandwidth: the possible capacity

**Bandwidth** is the maximum potential data-carrying capacity of a connection. Think of it as the size of a road or pipe.

- A 100 Mbps link has less capacity than a 1 Gbps link.
- A 1 Gbps Ethernet connection can carry more data per second than a 100 Mbps Ethernet connection.
- Your Internet plan, Wi-Fi connection, Ethernet port, router, or remote service can each become a limiting point.

GenAI visual: bandwidth describes capacity; throughput describes the actual data successfully moving.

## 3. Mbps versus MB: speed versus size

This is a common source of confusion, so pay attention to the capitalization.

| Network rate | File/storage size |
| --- | --- |
| **Mbps / Gbps** lowercase **b** = bits how fast data can move | **MB / GB** uppercase **B** = bytes how large a file or amount of stored data is |

**Key rule:** 8 bits = 1 byte. A 100 Mbps connection is therefore roughly 12.5 MB/s before protocol overhead and other real-world limitations.

GenAI visual: lowercase b means bits; uppercase B means bytes.

### Example: why 100 Mbps does not mean 100 MB/s

**Step 1**  
100 Mbps = 100 megabits per second.

**Step 2**  
Divide by 8 because 8 bits = 1 byte.

**Step 3**  
100 ÷ 8 ≈ **12.5 MB/s**.

Real downloads can be lower again because of Wi-Fi conditions, remote server limits, congestion, protocol overhead, and retransmissions.

## 4. Throughput: what actually gets through

**Throughput** is the real data rate you experience during a file transfer, stream, download, or speed test.

### Bandwidth

What the connection **could** carry under good conditions.

### Throughput

What the connection is **actually** delivering right now.

Throughput can be lower because of:

- Wi-Fi signal strength and interference
- other devices sharing the connection
- router/firewall processing
- ISP plan limits or congestion
- remote website/server load
- protocol overhead and retransmissions

GenAI visual: the end-to-end path determines real-world throughput; the slowest or busiest part can become the bottleneck.

## 5. Fast link does not always mean fast Internet

A PC can have a **1 Gbps local Ethernet link** and still receive much lower Internet throughput if another part of the path is slower.

Example: a 1 Gbps LAN does not guarantee a 1 Gbps Internet speed test.

**Question:** Which part of the path is the bottleneck?

## 6. Latency: delay, not bandwidth

**Latency** is the delay between sending something and receiving a response. It is commonly reported in **milliseconds (ms)**.

### Bandwidth

How much data could move per second.

### Latency / ping

How long it takes for a response to come back.

A connection can have high bandwidth but still feel sluggish if latency is high. Latency matters especially for interactive work such as voice/video calls, remote desktops, gaming, and other real-time applications.

### Jitter

**Jitter** is variation in latency over time. Even if average latency looks reasonable, large variation can make real-time communication feel inconsistent.

## 7. Activity: run and interpret a speed test

The goal is **not** to see who has the fastest connection. The goal is to understand what the measurements mean.

GenAI visual: a speed test reports more than Mbps — delay and consistency matter too.

1. Identify whether you are connected using Ethernet or Wi-Fi.
2. Run one instructor-approved Internet speed test.
3. Record **download speed, upload speed, latency/ping, and jitter**.
4. If available, check your Windows **link speed** and compare it to the speed-test result.
5. Write one evidence-based sentence explaining what the numbers suggest.

**Privacy:** do not post public IP addresses, Wi-Fi passwords, router credentials, or router/admin information in Teams or Brightspace.

## 8. Check link speed before blaming the Internet

The adapter link speed describes the connection between your device and the local network. It is not the same as an Internet speed-test result.

**Read-only examples:**  
Windows network status/details, Task Manager, PowerShell `Get-NetAdapter | Select Name, Status, LinkSpeed`, or `netsh wlan show interfaces` for Wi-Fi.

Do not change adapter settings during this exercise.

## 9. Physical connection lab

Start at one approved client device and trace the connection toward the network. Observe before touching or disconnecting anything.

- Identify whether the client is wired or wireless.
- Locate the NIC or wireless adapter.
- For wired connections, follow the patch cord to the wall jack or approved connection point.
- Identify the patch panel and switch where visible.
- Look for labels, link/activity lights, device power, cable condition, and cable category.

GenAI visual: patch panel = where structured building cabling terminates; switch = active LAN connection point.

## 10. Patch panel versus switch

### Patch panel

A passive termination and organization point for structured building cabling. It does not make forwarding decisions.

### Switch

An active powered network device that provides LAN connectivity. Patch cords commonly connect patch-panel ports to switch ports.

**Typical path:** PC → patch cord → wall jack → horizontal/building cable → patch panel → patch cord → switch.

## 11. Physical clues before commands

GenAI visual: visible physical evidence can narrow the problem before commands are used.

- No link light: check approved cable/port/power observations.
- Wrong Wi-Fi: confirm the expected SSID and connection state.
- Unexpected 100 Mbps link where 1 Gbps is expected: record the cable, port, adapter/dock, and link-speed evidence.
- Compare another known-good device, cable, or location when appropriate and approved.

## 12. Cable-testing tools

We may not have every tool in the classroom, but students should recognize what each tool helps prove.

GenAI visual: cable tester, tone/probe, TDR, and visual inspection answer different physical-layer questions.

| Tool | Support question |
| --- | --- |
| Cable tester | Is the cable wired correctly and are basic faults present? |
| Tone + probe | Where does this cable go? |
| TDR | Approximately how far away is a cable fault? |
| Physical observation | Are there visible clues before we test anything? |

## 13. Combine physical and IP evidence

| Evidence type | Examples |
| --- | --- |
| Physical | link light, cable, Wi-Fi state, power, cable label, link speed |
| IP configuration | IPv4 address, subnet mask, default gateway, DNS |
| Reachability | ping tests and other approved troubleshooting commands |
| Performance | download/upload throughput, latency, jitter, link speed |
| Documentation | what was observed, what was tested, result, and what was not changed |

## 14. Evidence-first support note

### Weak

“Internet slow. Tried stuff.”

### Useful

“One PC affected. Ethernet link speed shows 100 Mbps; expected 1 Gbps. Link light present. Same desk tested with another approved cable and link returned to 1 Gbps. No settings changed.”

**Good troubleshooting is also good communication.**

## Exit ticket

1. Define **bandwidth** and **throughput** in plain English.
2. What is the difference between **Mbps** and **MB**?
3. Why might a 1 Gbps Ethernet link not produce a 1 Gbps Internet speed test?
4. What does **latency** measure?
5. Name three physical clues you would check before running commands.
6. What is the difference between a patch panel and a switch?

## Sources and course alignment

- NSCC NETW 1027 Course Curriculum and Official Workplan 2026–27 — instructor-provided course documents.
- NIST Computer Security Resource Center Glossary — byte definition (8 bits).
- Ookla Speedtest Glossary — Internet speed, download/upload, ping/latency, and jitter terminology.
- Microsoft Learn — Windows network adapter information, `Get-NetAdapter`, and `netsh wlan`.
- Cloudflare Learning Center — bandwidth versus throughput concepts.
- IEEE 802.3 Ethernet standards family — Ethernet media and link speeds.
- Fiber Optic Association (FOA) Reference Guide — fibre basics and handling.
- Fluke Networks educational material — cable testing, tone/probe, and TDR concepts.
- GenAI visuals created with ChatGPT image generation and instructor reviewed for NETW 1027.

Course emphasis: practical client-support recognition and troubleshooting evidence, not certification-level device configuration.
