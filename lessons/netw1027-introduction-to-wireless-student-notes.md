# NETW 1027 | Introduction to Wireless Networking

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027  
Wireless Networking

Student reference notes

01Welcome to wireless networking02What is a wireless network?03The radio spectrum04Radio waves: frequency and wavelength05Wi-Fi frequency bands06Channels and interference07How a device joins Wi-Fi08What is an SSID?09Wi-Fi generations10Wireless equipment11Router vs. access point12Antennas, MIMO and coverage13Why Wi-Fi can be slow14WAN and LAN DHCP15Connectivity and the gateway16Why encryption matters17Wireless security essentials18Review and next steps✓Check your understanding★Glossary

NSCC · Introduction to Networking & Security

# Introduction to Wireless Networking

How Wi‑Fi uses radio waves, connects devices, shares the spectrum, and protects communications. Visual study notes accompanying the approved 18-slide lesson.

18 lesson topicsFirst-year networkingVendor-neutralWorks offline

01 / 18

## Welcome to wireless networking

The big picture

Wireless networking connects devices without an Ethernet cable between the client and the access point. This lesson introduces the radio medium, the equipment, the performance trade-offs, and the security protections that make Wi-Fi useful in a SOHO environment.

**Learning path**

Radio waves and spectrum → Wi-Fi operation → performance and equipment → basic addressing → security.

**Important distinction**

Wireless is a connection method. Internet service is a separate service provided through an upstream network.

02 / 18

## What is a wireless network?

A LAN without a client cable

A wireless local area network (WLAN) uses radio signals to connect devices to the same types of network resources available over Ethernet: printers, file shares, servers and internet access when available.

**Example**

A laptop can still print to a local wireless printer when the internet connection is down, provided the local network remains working.

**Key idea**

Being connected to Wi-Fi does not guarantee internet connectivity.

03 / 18

## The radio spectrum

Where Wi-Fi lives

Radio waves are electromagnetic energy. Wi-Fi uses designated radio-frequency bands to move information through the air. Radio, television, cellular and Bluetooth also use portions of the electromagnetic spectrum, under different rules and designs.

**Frequency**

The number of wave cycles each second, measured in hertz (Hz). Gigahertz means billions of cycles per second.

**Spectrum**

The full electromagnetic spectrum also includes infrared, visible light and higher-frequency radiation. Wi-Fi occupies a small part of the radio-frequency portion.

04 / 18

## Radio waves: frequency and wavelength

Two useful terms

Wi-Fi sends information by varying electromagnetic radio signals. Frequency and wavelength describe these waves. Higher frequency corresponds to a shorter wavelength; neither term by itself tells you how fast your internet service is.

**Frequency**

How often a wave repeats each second (Hz, MHz or GHz).

**Wavelength**

The physical distance between repeating points in a wave.

**Practical result**

Different frequency bands interact differently with obstacles, antennas and available channels.

05 / 18

## Wi-Fi frequency bands

2.4 GHz, 5 GHz and 6 GHz

Consumer Wi-Fi commonly uses 2.4 GHz and 5 GHz. Wi-Fi 6E and some newer systems can also use 6 GHz. A product described as “Wi-Fi 6” does not automatically support 6 GHz.

**2.4 GHz**

Typically offers better reach and penetration, but has fewer widely usable non-overlapping channels and often more interference.

**5 GHz**

Offers more channel choices and often better throughput at short-to-moderate distances, but commonly has less practical reach through obstacles.

**6 GHz**

Additional spectrum available to compatible devices; it is not present on every router or client.

**Remember:** Frequency bands and Wi‑Fi generations are different. A device using the Wi‑Fi 6 standard may operate on 2.4 GHz and 5 GHz without supporting 6 GHz.

06 / 18

## Channels and interference

Sharing finite radio space

Within each Wi-Fi band, a network operates on a channel. Nearby networks and devices may compete for airtime. The 2.4 GHz band is especially crowded, and channel planning helps reduce adjacent-channel interference.

**Common classroom example**

For 2.4 GHz, 20 MHz channel planning often uses channels 1, 6 and 11 to minimize overlap.

**Interference sources**

Neighbouring Wi-Fi networks, some Bluetooth activity, certain electronics, poor placement and building materials.

**Power settings**

A stronger transmit signal is not automatically better; both the access point and client must hear each other.

07 / 18

## How a device joins Wi-Fi

Connection is a sequence

A client discovers available networks, selects an SSID, associates with an access point, completes the configured security steps, and then obtains network settings such as an IP address if DHCP is used.

**1 · Discover**

Scan for nearby wireless networks.

**2 · Associate**

Establish a radio connection with an access point.

**3 · Authenticate and secure**

Complete WPA security requirements where configured.

**4 · Obtain network settings**

DHCP typically supplies IP address, subnet mask, gateway and DNS information.

**5 · Communicate**

Send data to local resources or to another network through a router.

08 / 18

## What is an SSID?

The name you choose

SSID stands for Service Set Identifier. It identifies a wireless network to users and devices. The SSID is not the password, and hiding the name does not meaningfully secure the network.

**Example SSIDs**

Campus-WiFi · Library-Guest · Home-Network.

**Multiple access points**

Several APs can advertise the same SSID to offer coverage across an area.

**Remember**

The SSID name does not automatically identify an IP subnet or VLAN.

09 / 18

## Wi-Fi generations

Standards in plain language

Wi-Fi is based on IEEE 802.11 standards. Industry-friendly generation names make the standards easier to recognize. Actual speeds depend on many factors, including radio conditions, client capability and number of spatial streams.

**Wi-Fi 4**

IEEE 802.11n.

**Wi-Fi 5**

IEEE 802.11ac.

**Wi-Fi 6**

IEEE 802.11ax; improvements in efficiency and performance in busy networks.

**Wi-Fi 6E**

Extends Wi-Fi 6 operation to the 6 GHz band on compatible hardware.

10 / 18

## Wireless equipment

Who does what?

A wireless client has a Wi-Fi radio. An access point connects wireless clients to a LAN. A consumer wireless router often combines an access point, Ethernet switch, router, DHCP server, NAT and firewall into one appliance.

**Wireless client**

Laptop, phone, tablet, printer or other device using Wi-Fi.

**Access point**

Provides Wi-Fi connectivity to an existing local network.

**Wireless router**

Connects separate networks and typically provides a private LAN and Wi-Fi service.

11 / 18

## Router vs. access point

A brief comparison

In access point mode, a consumer device primarily bridges Wi-Fi and an existing Ethernet network. In router mode, it typically separates a WAN from a LAN, routing traffic between them and often providing DHCP, NAT and firewall functions.

**AP mode example**

Wired and wireless users can be on the same IP subnet and receive DHCP from the existing network.

**Router mode example**

The router can obtain an upstream WAN address and create its own private LAN subnet.

**Keep in mind**

Mesh is a coverage architecture, not a synonym for AP mode.

12 / 18

## Antennas, MIMO and coverage

Modern Wi-Fi has multiple spatial streams

Multiple Input, Multiple Output (MIMO) uses multiple antennas and signal processing to improve capacity or reliability. Modern Wi-Fi can provide more efficient communication, but placement, obstacles and client capabilities still matter.

**MIMO**

Multiple antennas can transmit and receive spatial streams.

**Coverage**

Distance, walls, furniture, construction materials and AP placement affect signal.

**Important**

Multiple antennas do not make interference or airtime sharing disappear.

13 / 18

## Why Wi-Fi can be slow

A shared medium

Wi-Fi clients sharing a channel also share radio airtime. A weak or older client may need more time to transmit the same data because it is using a lower data rate or retransmitting frames.

**Older devices**

An older or weak device can reduce total efficiency; it does not necessarily force every newer device to its own speed.

**Other causes**

Crowded channels, interference, distance, obstacles, excessive client load and limited upstream internet bandwidth.

**First step**

Compare signal quality, band, and network congestion before assuming the router is defective.

14 / 18

## WAN and LAN DHCP

One router, two roles

In a typical home-router setup, the WAN interface acts as a DHCP client of the upstream network. On the LAN, the same device can run a DHCP server that provides addresses to local wired and Wi-Fi devices.

**WAN example**

Upstream DHCP leases 10.77.10.37 to the router WAN interface.

**LAN example**

The router LAN gateway uses 192.168.50.1 and supplies 192.168.50.x addresses to its clients.

**Why it matters**

A Wi-Fi client receives its settings from the router’s LAN DHCP service, not directly from the upstream WAN-side server in router mode.

**Conceptual example:** The example IP addresses illustrate two separate networks, not a prescribed classroom configuration.

15 / 18

## Connectivity and the gateway

Wireless is only the first hop

A client must have more than a Wi-Fi connection to reach another network. It needs appropriate IP configuration, a working default gateway and usually DNS to resolve names.

**DHCP**

Automatically provides IP configuration when enabled.

**Default gateway**

The router IP address the client uses to reach other networks.

**DNS**

Resolves human-friendly names such as example.com to IP addresses.

**Troubleshooting**

If Wi-Fi is connected but websites fail, check address, gateway, DNS and upstream connectivity separately.

16 / 18

## Why encryption matters

Protect the wireless radio link

Radio signals extend beyond the room or building. Encryption turns readable data into ciphertext so an observer without the correct keys cannot read protected traffic on the Wi-Fi link.

**Plaintext**

Readable information before encryption.

**Ciphertext**

Encoded information protected using cryptographic keys.

**Authentication**

Checks whether a device or user is allowed to join.

**Scope**

Wi-Fi encryption protects the wireless link; HTTPS and VPNs protect different connections or segments.

17 / 18

## Wireless security essentials

Practical protections

Use current Wi-Fi security such as WPA2-Personal with AES/CCMP or WPA3-Personal where supported. Protect the router administrator login separately from the Wi-Fi passphrase, install updates and review guest-network and WPS features.

**WEP and original WPA**

Old methods that should not be selected for new networks.

**WPA2 / WPA3**

Modern Wi-Fi authentication and link encryption options.

**Wi-Fi passphrase**

Allows a device to connect to the secured wireless network.

**Router admin credential**

Controls changes to the router settings; it is a different password.

**Updates and visitors**

Keep firmware current, disable unneeded functions and consider a separated guest network.

18 / 18

## Review and next steps

Check your understanding

You should now be able to describe wireless networking, identify the radio spectrum and Wi-Fi bands, explain SSIDs and access points, diagnose common performance issues, and distinguish authentication from encryption.

**Next practical topic**

Configuring a SOHO wireless router: WAN and LAN addressing, DHCP, security settings and client verification.

**Next security topic**

Firewall basics, NAT, port forwarding, and why remote router management should be restricted.

Knowledge check

## Test your understanding

Choose one answer per question. Feedback appears immediately.

### 1. What does an SSID identify?

### 2. Which is true when the internet is down?

### 3. Which band often provides better reach through walls?

### 4. An older Wi-Fi client on a shared channel…

### 5. In router mode, which interface requests upstream DHCP?

### 6. What does Wi-Fi encryption protect?

Quick reference

## Wireless glossary

**WLAN**Wireless Local Area Network: wireless connectivity within a local area.

**RF**Radio Frequency: electromagnetic energy used to transmit information.

**SSID**Service Set Identifier: the Wi-Fi network name.

**AP**Access Point: bridges wireless clients to a LAN.

**DHCP**Dynamic Host Configuration Protocol: automatically supplies IP settings.

**GHz**Gigahertz: one billion cycles per second.

**Channel**A portion of a frequency band used for radio communication.

**MIMO**Multiple Input, Multiple Output: multiple-antenna radio technology.

**Authentication**The process of verifying access rights.

**Encryption**Using cryptographic keys to protect the readability of transmitted data.

**WPA2 / WPA3**Security standards used to protect Wi-Fi network access and data.

**Gateway**The next-hop router used to reach a different network.

Based on NETW 1027 — Introduction to Wireless Networking (18-slide classroom presentation). Illustrations retained from the approved lesson. Back to top ↑
