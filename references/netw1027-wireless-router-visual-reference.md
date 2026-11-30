# Wireless Router Visual Reference

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

Inside a Wireless Router

A text-only field guide to TP-Link AX1800 / HX220 home mesh routers

NETW 1027  •  Introduction to Networks  •  Student reference edition  •  November 2026

Explore common administration features to see the typical features, controls and information available in a consumer wireless router and access point.

## What this guide illustrates

• Identify WAN, LAN, DHCP, DNS, NAT, firewall, and access-point roles.

• Compare 2.4 GHz and 5 GHz Wi-Fi; interpret SSIDs, channels, signal levels, and mesh backhaul.

• Explain guest isolation, port forwarding, VPN access, WPS, UPnP, firmware, logs, and backup.

• Recognize common configuration pages and understand their purpose without changing any settings.

## Illustrative scenario

This text-only guide describes common consumer router features. All configuration details are fictional; no live network is represented. Features vary by firmware.

Example LAN: 192.168.73.1/24, with DHCP and a wireless mesh node.

## 1  Logging in and reading the dashboard

A consumer router usually exposes a local web-based administration interface. Logging in authenticates an administrator, not an ordinary Wi-Fi client.

Local management  The admin password protects settings; it is different from the Wi-Fi pre-shared key unless configured identically (not recommended).

Dashboard / topology  The dashboard shows Internet status, wired and wireless clients, and mesh nodes. A green status icon shows the router believes its uplink is working, not that every service is healthy.



## 2  What router mode actually does

The same hardware can act as a router or as a wireless access point; the functions are not interchangeable.

Router mode  Typically supplies NAT, DHCP, routing and firewall functionality between a WAN and its private LAN.

Access point mode  Bridges wireless clients onto a pre-existing network; the upstream router remains responsible for IP addresses and Internet access.

Avoid double NAT  If a router is connected behind another router, understand the topology and choose router/AP mode deliberately.


## 3  WAN vs LAN: two different address spaces

WAN is the router’s upstream-facing connection; LAN is the network it provides to local devices.

WAN interface  Uses an ISP-assigned address, gateway and DNS; Dynamic IP means DHCP on the WAN.

LAN interface  The sample subnet 192.168.73.0/24 uses router 192.168.73.1 as the default gateway.

DNS ≠ gateway  DNS resolves names; the default gateway forwards traffic to other networks.

Addressing  255.255.255.128 is /25; 255.255.255.0 is /24. An address on the WAN is not automatically a LAN client address.




## 4  DHCP and address reservations

Dynamic Host Configuration Protocol automates IP configuration so clients can join the network without manual addressing.

Pool  192.168.73.100 through 192.168.73.199 is an illustrative dynamic address range.

Lease  An illustrative 120-minute value is how long an assignment is leased before renewal behavior occurs.

Reservations  A DHCP reservation maps a known MAC address to a preferred IP; it is not the same as configuring a static IP on the device.

DNS options  The router’s DHCP settings demonstrate explicit public DNS resolvers; DNS servers are not equivalent to a WAN address.





## 5  Wireless bands, SSIDs and channels

A Wi-Fi access point advertises one or more network names (SSIDs) and uses radio channels to communicate.

2.4 GHz  Typically travels farther and penetrates obstacles better, but has fewer nonoverlapping 20 MHz channels and more interference.

5 GHz  Often offers more channel capacity and throughput, but usually shorter practical coverage.

Band steering  Encourages capable clients to use an appropriate band; the client still participates in the decision.

SSID  A network name, not a security control. Hiding an SSID does not make the network safely invisible.

Wi-Fi 6  802.11ax includes technologies such as OFDMA; client compatibility matters.




## 6  Wi-Fi authentication, WPS and basic hardening

A wireless network needs strong authentication and an encryption mode supported by its clients.

WPA2-AES  A sound compatibility baseline on this router; WPA3-Personal is preferable when fully supported in the selected operating mode.

WPS  Push-button pairing is convenient, but WPS should be disabled when not needed; especially avoid PIN-based enrollment.

Different passwords  Wi-Fi passphrase, router administrator password, cloud account credentials and VPN keys have different roles.

Share carefully  Never place a live Wi-Fi password in a student handout, screenshot or LMS file.



## 7  Mesh Wi-Fi, backhaul and roaming

Mesh systems distribute wireless coverage through multiple coordinated access points. The connection between nodes is called backhaul.

Controller  The main mesh unit coordinates settings and the additional agent.

Agent  An example mesh node can link wirelessly over a 5 GHz channel; link rate is not a measured Internet throughput.

Roaming  A client may move from one AP to another; seamless roaming depends on device behavior, radio conditions and system features.

Trade-off  Wireless backhaul shares radio capacity; Ethernet backhaul can improve consistency when supported.





## 8  Guest Wi-Fi and additional SSIDs

A separate wireless network is useful for visitors, IoT devices or special-purpose clients, but an SSID alone is not proof of network isolation.

Guest isolation  Restrict guest-to-LAN access and usually guest-to-guest access where appropriate.

Multi-SSID  Allows extra wireless names; whether they create separate subnets depends on model/firmware/configuration.

AP isolation  Can limit wireless client-to-client connectivity and may interfere with casting, printing or device discovery.

Check behavior  Test whether a guest can reach a private LAN address rather than assuming isolation.




## 9  NAT and inbound connections

Network Address Translation lets many private clients share a single upstream IPv4 address. It does not, by itself, define every firewall policy.

Outgoing connections  The router tracks sessions and translates source addresses/ports so replies return to the correct client.

Virtual server  A port-forward rule maps an external port to a specific internal IP and port.

Port triggering  Creates temporary inbound mappings after defined outbound activity; less common for simple hosting.

UPnP  Allows some applications to request port mappings automatically. Disable if unnecessary.

DMZ host  In consumer routers, often forwards many unsolicited ports to one host, increasing exposure; not a true isolated enterprise DMZ.





## 10  Firewalls, filtering and device controls

A stateful firewall follows connection state and controls flows between networks; DoS settings and filtering address different kinds of traffic.

SPI firewall  IPv4 and IPv6 Stateful Packet Inspection may have separate controls.

DoS protection  Rate/attack filtering is shown separately; it is not a replacement for good firewall policy.

Service filtering  Can restrict specified services by port and/or target.

Access control  Allow/deny lists can restrict certain clients but MAC addresses can be spoofed.

IP/MAC binding  Associates a known IP with a hardware address; it is not robust user authentication.

IPv6 rules  IPv6 does not use the same NAT assumptions as typical home IPv4; review IPv6 exposure separately.





## 11  VPNs for safe remote network access

A VPN provides authenticated encrypted connectivity into a trusted network; exposing a router login page on the Internet is not the recommended shortcut.

OpenVPN  The device presents an OpenVPN server, certificate generation, port and remote access options. A certificate must first be generated.

Home network only  Split-tunnel-like setting focused on access to the internal network.

Home + Internet  Potential full-tunnel setting, where client Internet traffic may be routed through the home network.

PPTP  Legacy VPN technology; avoid because of known security weaknesses.

IPsec  Common VPN protocol family; ensure configuration and cryptography meet current requirements.

Remote GUI  Connect through VPN first, then browse the private management address; keep WAN-side administration off.




## 12  Quality of Service and performance

QoS prioritizes certain traffic when a link is congested; it does not manufacture extra bandwidth.

Priority groups  An example interface may show high/medium/low weights, which are priorities rather than guaranteed end-to-end speeds.

Bandwidth setting  Accurate WAN capacity measurement is important for shaping.

Link rate vs throughput  Wi-Fi negotiated speed, Ethernet link speed, WAN speed and application throughput are different values.

Statistics  Per-client counters help troubleshoot usage and activity; counters must be interpreted with their time interval.




## 13  Diagnostics, logs and observation

Effective troubleshooting separates evidence collection from configuration changes.

Diagnostic checks  WAN link presence, upstream connectivity and Internet reachability are different tests.

Logs  System events may show associations/disassociations; one reconnect is not necessarily a fault.

ARP table  An IP-to-MAC map is a snapshot of recent local neighbors, not definitive proof of every live client.

Port mirroring  Can provide traffic visibility for packet analysis, but capturing traffic needs authorization and privacy care.





## 14  Administration, firmware and recovery

Router maintenance should be planned and documented; apparently small changes can disconnect an entire network.

Admin password  Use a unique strong password and protect access to the management UI.

HTTPS management  Some routers offer local HTTP and HTTPS options; prefer HTTPS for administration.

Remote access  Never forward the administrative interface directly from the WAN just to make management convenient.

Firmware  Record model and hardware revision; install vendor-supported security updates after confirming compatibility.

Backup  Protect exported configuration files; they can contain private network settings and secrets.

Reboots  Scheduled reboots may disrupt service. Do not use rebooting instead of investigating repeated faults.

Time  Reliable NTP and correct time zone support meaningful logs and schedules.






## 15  Terms at a glance

SSID — Visible Wi-Fi network name

AP — Access point bridging wireless devices to a LAN

WAN — Upstream network-facing router interface

LAN — Local client-facing network

DHCP — Automatic IP settings delivery

DNS — Hostname-to-address lookup

NAT — Translation of addresses and often ports

SPI — Stateful packet inspection

WPS — Simplified wireless enrollment

Mesh backhaul — Link between wireless mesh nodes

VPN — Encrypted authenticated private connectivity

QoS — Traffic classification and prioritization

UPnP — Protocol permitting app-initiated device discovery/mapping

DMZ host — Consumer router forwarding behavior; not a real segmented DMZ

dBm — Logarithmic radio signal power measurement
