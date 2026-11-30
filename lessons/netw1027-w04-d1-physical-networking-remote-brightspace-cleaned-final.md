# NETW 1027 Week 4 Monday — Physical Networking

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

# NETW 1027 — Week 4 Monday: Physical Networking

Remote class • 3 hours • How a client physically connects to the network

**Course lens:** NETW 1027 is about supporting client connectivity. Today we identify physical components, trace the path, observe evidence, and document before changing settings. We are not teaching OSI, MAC tables, VLANs, Cisco IOS, or switch-forwarding internals.

## 1. The client connection path

Before troubleshooting with commands, first understand how the client physically reaches the network.

Device→Local connection→Switch / AP→Gateway→Internet / service

## 2. Monday's 3-hour plan

|  |  |
| --- | --- |
| 9:30 | Reconnect: client path and why physical evidence matters. |
| 9:45 | NICs, Ethernet ports, Wi-Fi adapters, link/activity lights and visible clues. |
| 10:15 | Copper Ethernet: patch cables, RJ45, cable categories and the 100-metre channel rule. |
| 10:35 | Break 1. |
| 10:50 | Switches, patch panels and access points as connection points. |
| 11:20 | Copper, fibre and wireless; multimode versus single-mode fibre. |
| 12:00 | Break 2. |
| 12:15 | Physical symptoms, diagram activity and Tuesday lab preparation. |
| 12:50 | Exit ticket. |

## 3. NIC, RJ45, link light and Wi-Fi adapter

A **network interface** is how a device joins a network. It might be a built-in Ethernet port, a USB Ethernet adapter, built-in Wi-Fi, or a USB Wi-Fi adapter.

**Support habit:** start with visible clues. Is the interface present? Is the cable seated? Is Wi-Fi connected? Are there link/activity lights?

## 4. Copper Ethernet categories

Students should recognize common cable categories and understand what the speed labels mean.

**Mbps**megabits per second

**Gbps**gigabits per second

**1 Gbps**1000 Mbps

### Cat5e

Common gigabit cabling. Often used for 1 Gbps Ethernet up to the normal 100 m channel limit.

### Cat6

Improved cable performance. Commonly supports 1 Gbps to 100 m and 10 Gbps over shorter runs.

### Cat6A

Designed to support 10 Gbps over a full 100 m Ethernet channel.

**Recognition goal:** cable category affects supported speed, distance and reliability. It is not simply the colour of the cable.

Sources: IEEE 802.3 Ethernet standards family; Cisco Ethernet references; industry structured-cabling references listed below.

## 5. The 100-metre channel rule

The common planning limit for copper Ethernet is a **100 m channel**, including patch cords at both ends.

PC→Patch cord→Wall jack→Horizontal cable→Patch panel→Switch

### Why this matters

- Too-long runs can be unreliable.
- Damaged cable can create intermittent problems.
- Poor termination can cause link or speed problems.
- A bad wall jack or patch connection can look like an IP problem.

### Do not overteach today

Students do not need to memorize T568A/T568B pin colours. The goal is to recognize the path and identify places where a physical fault could hide.

## 6. Patch panel and switch

A standard structured-cabling path usually separates the permanent building cabling from the active network switch.

### Patch panel

The permanent building cabling terminates here. Short patch leads connect patch-panel ports to switch ports.

### Switch

The switch is the active LAN connection point that connects wired devices to the local network.

**Troubleshooting clue:** when tracing a wired connection, the problem might be at the workstation cable, wall jack, horizontal cable, patch panel, patch lead, or switch port.

## 7. Wireless and access points

With Wi-Fi, the client-to-access-point portion of the path uses radio instead of a copper cable. The access point normally connects back to the wired network.

- Check the expected SSID.
- Check connected/not-connected state and signal.
- Check whether other wireless clients work.
- Full wireless configuration will come later with the TP-Link lab.

## 8. Copper, fibre and wireless

### Copper

Common for workstation drops, printers, labs and local patching.

### Fibre

Useful for longer runs, high bandwidth, backbones and environments where electrical interference matters.

### Wireless

Provides mobility. The wireless client still ultimately reaches the wired network through an access point.

## 9. Fibre: multimode versus single-mode

At NETW 1027 level, the goal is recognition, purpose and common use cases — not optical engineering.

### Multimode

- Larger core.
- Common for shorter building, campus and data-room links.
- Common labels include OM3 and OM4.
- Often paired with short-range optics.

### Single-mode

- Smaller core.
- Common for longer backbone, building-to-building, metro and ISP links.
- Common label: OS2.
- Often paired with long-range optics.

**Fibre safety:** never stare into fibre ends or optical transceiver ports. Keep unused ends clean and capped, and avoid sharp bends.

Sources: Fiber Optic Association reference material and Cisco optical-transceiver documentation.

## 10. What students should recognize in the rack

### RJ45 copper ports

Patch cables for PCs, printers, phones, APs and wall-jack connections. Look for labels and link/activity lights.

### Patch panel

The building cabling terminates here before short patch leads connect to the switch.

### SFP / SFP+ slots

Modular slots for fibre or copper transceivers. Often used for uplinks or longer runs.

### LC / SC fibre connectors

Common fibre connector families. Protect ends from dust and never look into an active fibre connection.

**Professional habit:** observe → document → ask before changing. Check labels before unplugging anything.

## 11. Physical symptoms: check before commands

- **No link light:** check cable seating, port, device power, and switch/AP power.
- **Wrong Wi-Fi:** verify the expected SSID and connection state.
- **Loose cable:** reseating a cable can restore a failed physical link.
- **Works elsewhere:** compare one device, one cable, one port, and one location.

## 12. Remote activity: draw the path

1. Open draw.io or sketch on paper.
2. Draw five boxes: **Device, Local connection, Switch/AP, Gateway, Internet/service**.
3. Add one wired path and one wireless path.
4. For the wired path, add a wall jack and patch panel if appropriate.
5. Label one place where a physical problem could occur.
6. Submit the image or keep it ready for Tuesday's in-person discussion.

## 13. Tuesday preview

In person, we will physically trace client connections and identify NICs, cables, wall jacks, patch panels, switches, APs and routers/gateways. We will observe before testing or changing anything.

## Exit ticket

1. What is one physical thing you would check before running `ipconfig`?
2. At a support level, what is the difference between a patch panel and a switch?
3. What do Mbps and Gbps measure?
4. What is one reason an organization might choose fibre instead of copper?
5. What is the basic difference between multimode and single-mode fibre?
6. What still feels fuzzy before the in-person lab?

## References and sources

Course alignment is based on the instructor-provided *NETW 1027 Course Curriculum* and *NETW 1027 Official Workplan 2026-27*.

- IEEE 802.3 Ethernet standards family — Ethernet media and speeds: IEEE 802.3
- Cisco, *What is Ethernet?*: Cisco Ethernet overview
- Cisco, *What is an Ethernet Switch?*: Cisco switch overview
- Fiber Optic Association, *FOA Reference Guide to Fiber Optics*: FOA fibre basics
- Cisco optical-transceiver documentation — multimode/single-mode and short-/long-range optical examples: Cisco transceiver modules
- Fluke Networks — cable testing, wire map and TDR context: Fluke LinkIQ

**AI notice:** Visuals and draft explanations were created with generative AI and reviewed/adapted by the instructor for NETW 1027.
