# NETW 1027 – Network Cabling and Connectors

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Introduction to Networking and Security

# Network Cabling, Connectors and Tools

An informational lesson on how physical network connections are built, organized and identified.

**Big idea:** networks depend on physical media, connectors and termination hardware before any IP address, DHCP or DNS can work.

## Learning goals

- Recognize common network media and connectors.
- Explain the difference between patch cords, horizontal/building cable, wall jacks and patch panels.
- Describe what T568A and T568B are used for without memorizing the pin order.
- Recognize common fibre connector types and their typical uses.
- Explain the purpose of common cabling tools and testers.

## 1. Common network media

Copper

### Twisted-pair Ethernet

Common for desktops, access points, phones and other LAN devices. The wire pairs are twisted to help reduce interference.

Fibre

### Optical fibre

Uses light instead of electrical signals. Common for uplinks, long distances, high bandwidth and electrically noisy environments.

Coax

### Coaxial cable

Still common in cable Internet, RF systems and some specialized networking environments.

## 2. Ethernet cable categories

| Category | Typical classroom takeaway |
| --- | --- |
| **Cat5e** | Older but still widely encountered; commonly supports Gigabit Ethernet over normal horizontal runs. |
| **Cat6** | Improved performance and noise characteristics; common in modern installations. |
| **Cat6A** | Designed for higher-performance 10 Gigabit Ethernet applications over full horizontal-cabling distances. |
| **Cat7 / Cat8** | Specialized higher-category cabling. Useful to recognize, but not the main focus of this course. |

**Remember:** a higher category number does not automatically mean “better for every situation.” The installed link includes cable, connectors, terminations, distance and equipment.

## 3. UTP and STP

### UTP — Unshielded Twisted Pair

The most common Ethernet cabling used in typical office and classroom networks.

### STP / shielded cabling

Adds shielding to help in environments with higher electrical interference. Proper installation and grounding matter.

## 4. Ethernet plugs and jacks

The clear modular plug commonly called an **RJ45 Ethernet connector** is technically an 8-position, 8-contact modular connector. A matching keystone jack provides the fixed wall-side termination.

**Patch cord:** flexible cable with modular plugs on the ends.  
**Keystone jack:** fixed connector installed in a wall plate or patch panel.  
**Horizontal/building cable:** permanent cable that normally runs inside walls, ceilings or cable pathways.

## 5. T568A and T568B

T568A and T568B are two accepted wiring patterns used to place the eight conductors onto the connector positions.

**For this course:** know what the standards are for and be able to follow a printed reference. Memorizing the colour sequence is not the goal.

## 6. Structured cabling: follow the path

**Typical path:**  
  
Computer → patch cord → wall jack → horizontal/building cable → patch panel → patch cord → network switch

A **patch panel** is passive. It organizes and terminates permanent building cabling. The **switch** is the active network device that forwards Ethernet traffic.

## 7. Keystone jacks

A keystone jack is the fixed connector commonly found in a wall plate. The building cable is terminated on the rear of the jack, and the user's patch cord plugs into the front.

## 8. Patch panels

A patch panel gives many building cable runs an organized termination point in a rack or telecommunications area. Short patch cords then connect selected ports to network switches.

Think of a patch panel as an **organized meeting point** for the cables coming from rooms and work areas.

## 9. Fibre connectors: LC, SC, ST and FC

These connector names describe different mechanical styles used to align optical fibres accurately.

| Connector | How it connects | Typical purpose / where you may see it |
| --- | --- | --- |
| **LC** | Small connector with a latch | Very common on modern switches, SFP/SFP+ optics and high-density fibre panels. |
| **SC** | Square push/pull connector | Common in building fibre, telecom installations and patch panels where a larger connector is easy to handle. |
| **ST** | Round twist-lock connector | Often seen in older campus, industrial and laboratory fibre installations. |
| **FC** | Round screw-on connector | Used where a very secure, stable connection is useful, including precision test equipment and some telecom systems. |

**Important:** LC, SC, ST and FC identify the connector style. The connector name by itself does not tell you whether the fibre is single-mode or multimode.

## 10. Single-mode and multimode fibre

### Multimode

Common for shorter-distance links inside buildings and campuses. Different multimode grades exist.

### Single-mode

Common for longer-distance and high-capacity links. Uses a much smaller core and appropriate optics.

## 11. Transceivers

Switches and routers often use removable optical transceivers such as SFP or SFP+ modules. The module must match the fibre type, wavelength, distance and connector system being used.

## 12. Common cabling tools

| Tool | Purpose |
| --- | --- |
| **Crimper** | Attaches compatible modular plugs to cable. |
| **Punchdown tool** | Seats conductors into insulation-displacement contacts on jacks and patch panels. |
| **Cable tester / wiremap tester** | Checks whether conductors are connected to the expected pins and can identify common wiring faults. |
| **Mapper / numbered remotes** | Helps identify which known cable run or wall jack is connected to the tester. |
| **Tone generator + probe** | Helps locate an unknown, isolated cable in a bundle or at a termination point. |
| **TDR-capable tester** | Can estimate cable length or distance to certain faults by measuring signal reflections. |
| **Certification tester** | Measures whether an installed cabling link meets a defined cabling performance standard. |

## 13. Tester vs certifier

### Basic tester / verifier

Useful for continuity, wiremap, basic faults, identification and sometimes length.

### Certification tester

Measures electrical performance against cabling standards. A simple continuity PASS does not equal certified Cat6 performance.

## 14. Safety and good practice

- Do not disconnect production cabling without permission.
- Do not attach a basic toner or tester to unknown powered circuits unless the tool is specifically rated for it.
- Be aware of Power over Ethernet (PoE).
- Never look directly into a fibre connector or optical port.
- Label cables before moving them.

## 15. Videos used with this lesson

**▶ Video 1: Network Connectors Explained**Identify common network connectors
**▶ Video 2: Ethernet Cables – UTP vs STP, CAT5/6/7/8**Understand cable types and construction
**▶ Video 3: What is a Patch Panel?**Understand structured cabling
**▶ Video 4: How to Wire a Keystone Jack**Learn how wall jacks are terminated
**▶ Video 5: How to Punch Down a Patch Panel**Understand patch-panel termination
**▶ Video 6: Networking Tools – Hardware**Introduce installation and testing tools
**▶ Video 7: How to Use an Ethernet Cable Tester**See how cable continuity and wiring are checked
**▶ Video 8: How to Use a Tone and Probe Set**See how an unknown cable can be traced

## 16. Quick review

What is the job of a patch panel?

It provides an organized, passive termination point for permanent building cabling.

What is the difference between a patch panel and a switch?

A patch panel organizes and terminates cabling. A switch is an active network device that forwards Ethernet traffic.

Do LC, SC, ST and FC tell you single-mode vs multimode?

No. They identify connector styles. Fibre type must be determined from the cable, optics and specifications.

Does a basic cable tester PASS mean the cable is certified?

No. A basic tester can verify wiring and common faults. Certification requires specialized performance testing.

## References

- NSCC NETW 1027 course curriculum and course materials.
- TIA-568 structured cabling concepts.
- IEEE 802.3 Ethernet physical-media concepts.
- Manufacturer documentation for cabling tools and testers shown or discussed in class.
- Linked YouTube videos are supplementary visual resources used to support the lesson.

NETW 1027 • training campus • AI-generated learning material, instructor reviewed
