# NETW 1027 – DHCP: Getting Your Network Settings

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Remote Lesson

# DHCP: Getting Your Network Settings

A practical, one-hour introduction to how a Windows client receives IPv4 configuration automatically.

**Big idea:** DHCP can automatically give a client the network settings it needs. Today you will inspect your own Windows PC and learn how to recognize normal DHCP behaviour and common clues when it fails.

## Learning goals

- Explain what DHCP does.
- Identify common settings DHCP provides: IPv4 address, subnet mask, default gateway and DNS server.
- Recognize the difference between DHCP and static addressing.
- Use `ipconfig /all` to inspect DHCP information on your own PC.
- Recognize an APIPA address as a troubleshooting clue.

## 1. What does a client need?

| Setting | Purpose |
| --- | --- |
| **IPv4 address** | Identifies the client on the network. |
| **Subnet mask** | Helps the client determine which addresses are local. |
| **Default gateway** | Where the client sends traffic destined for other networks. |
| **DNS server** | Helps translate names such as `www.example.com` into IP addresses. |

**Think about it:** You can type all of these values manually, but on most home and business client networks that would be inefficient. DHCP automates much of this work.

## 2. What DHCP does

**DHCP** stands for **Dynamic Host Configuration Protocol**. A DHCP server can lease network settings to a client for a period of time.

Common DHCP information

A client commonly receives an IPv4 address, subnet mask, default gateway and DNS server address. Other options are possible as well.

### Dynamic vs. static

| DHCP / dynamic | Static / manual |
| --- | --- |
| Client requests configuration automatically. | An administrator enters configuration manually. |
| Common for laptops, desktops and phones. | Common for infrastructure and servers when a predictable address is needed. |
| Centralized and easy to manage. | Useful when a service should stay at the same known address. |

## 3. DORA — the basic DHCP conversation

You do not need to memorize packet fields. Use **DORA** as a simple memory aid for the basic IPv4 DHCP exchange.

1

**Discover**  
The client looks for a DHCP server.

2

**Offer**  
A DHCP server offers configuration to the client.

3

**Request**  
The client asks to use the offered address.

4

**Acknowledge**  
The server confirms the lease.

**Focus for NETW 1027:** understand that the client and DHCP server exchange messages so the client can receive usable network settings. Do not get lost in protocol details.

## 4. Leases

A DHCP address is usually leased for a period of time rather than permanently assigned. Windows can show when a lease was obtained and when it expires.

```
ipconfig /all
```

**Do not change your network configuration during this activity.** We are reading evidence only.

## 5. Hands-on: investigate your own Windows PC

Use the Windows PC you are attending class from.

1

**Open Command Prompt**

```
ipconfig /all
```

2

**Find the adapter you are actually using.**  
Usually this is **Wi-Fi** or **Ethernet**. Look for an adapter that is connected and has an IPv4 address. Ignore disconnected adapters, Bluetooth, VPN adapters and virtual adapters such as VMware unless one of those is actually carrying your connection.

3

**Record these items:**

- DHCP Enabled
- IPv4 Address
- Subnet Mask
- Default Gateway
- DHCP Server
- DNS Server(s)

4

**Interpret what you found.**

- Is DHCP enabled?
- Is your IPv4 address private?
- Does the DHCP Server match your Default Gateway?
- Which values appear to have been supplied automatically?

Private IPv4 ranges — quick reminder

- `10.0.0.0/8`
- `172.16.0.0/12` — 172.16.x.x through 172.31.x.x
- `192.168.0.0/16`

Most home networks use private IPv4 addressing.

## 6. APIPA: a useful clue

If a Windows client cannot obtain a normal IPv4 configuration, it may automatically assign itself an address in the `169.254.x.x` range. This is called **APIPA**.

**Important:** a 169.254.x.x address does not prove exactly what failed, but it is a strong clue that the client did not receive a normal IPv4 configuration from DHCP.

## 7. Troubleshooting workflow

1. **Check the correct adapter.** Are you examining the active Wi-Fi or Ethernet connection?
2. **Check DHCP Enabled.** Is it Yes or No?
3. **Check the IPv4 address.** Is it in the expected range or is it 169.254.x.x?
4. **Check supporting evidence.** Look at the gateway, DHCP Server and DNS Server entries.
5. **Compare.** If appropriate, compare with another device on the same network.

## 8. Practice cases

Case A — 169.254.28.10

**Evidence:**

```
IPv4 Address: 169.254.28.10
Default Gateway: [blank]
```

**Question:** What is your first suspicion?

**Answer:** DHCP or another local configuration problem is a reasonable first suspicion. The APIPA address suggests the client did not receive a normal IPv4 configuration.

Case B — valid private address, but websites will not open

```
IPv4 Address: 192.168.1.27
DHCP Enabled: Yes
Default Gateway: 192.168.1.1
```

**Question:** Does this prove DHCP is broken?

**Answer:** No. The client appears to have a plausible DHCP configuration. Continue troubleshooting DNS, gateway reachability, Wi-Fi/ISP service, firewall rules or the destination service.

Case C — many adapters appear in ipconfig

You see Wi-Fi, Ethernet, VMware, Bluetooth and VPN adapters.

**Question:** Which one should you investigate first?

**Answer:** Start with the adapter that is connected and carrying your current network connection — normally Wi-Fi or Ethernet.

## 9. Exit ticket

1. What does DHCP stand for?
2. Name four settings DHCP commonly provides.
3. What does a `169.254.x.x` address usually suggest?
4. Which Windows command shows the DHCP server?
5. On your own PC, was DHCP enabled on the adapter you are using?

## References

- NSCC NETW 1027 course curriculum and official workplan.
- RFC 2131 — Dynamic Host Configuration Protocol.
- RFC 3927 — Dynamic Configuration of IPv4 Link-Local Addresses.
- Microsoft Learn — `ipconfig` command documentation.

NETW 1027 • training campus • AI-generated learning material, instructor reviewed
