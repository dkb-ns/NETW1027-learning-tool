# NETW 1027 Week 5 Day 2 — IPv4 Address Clues

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Introduction to Networking and Security • Week 5 • Class 2

# IPv4 Address Clues: Private, Public, APIPA, Loopback & NAT

Today we continue from private IPv4 addressing and use the address itself as troubleshooting evidence. The class stays at a client-support level: recognize the clue, ask the next reasonable question, and avoid changing settings before you understand what you are seeing.

AI-generated learning material • reviewed by instructor

## Where we are

**Yesterday**IPv4 anatomy, basic binary, subnet masks/CIDR, subnet size.

**Today**Private/public IPs, NAT preview, APIPA, loopback, hands-on address clues.

**Coming next**DHCP, DNS, default gateway, NAT in more detail, IPv6 basics.

**Course lens:** support client connectivity. Read the IP address, mask, gateway and DNS as clues before changing anything.

## 1. Quick recap: what does an IPv4 address tell us?

| Item | Example | Support meaning |
| --- | --- | --- |
| IPv4 address | `192.168.1.25` | The device's IPv4 identity on this network. |
| Subnet mask / CIDR | `255.255.255.0` = `/24` | Helps identify what belongs to the local network. |
| Network | `192.168.1.0/24` | The local IPv4 subnet in this example. |
| Host portion | `.25` | The individual device portion for this /24 example. |

**Support question:** “Does this address look normal for the network the user is on?”

## 2. Private IPv4 ranges

Private IPv4 ranges are used inside local networks. They can be reused in homes, schools and businesses because they are not globally routed on the public Internet.

| Private block | Range | Common context |
| --- | --- | --- |
| **10.0.0.0/8** | 10.0.0.0 – 10.255.255.255 | Campuses, enterprises, cloud/lab environments |
| **172.16.0.0/12** | 172.16.0.0 – 172.31.255.255 | Private LANs; remember that not every 172.x.x.x address is private |
| **192.168.0.0/16** | 192.168.0.0 – 192.168.255.255 | Very common in home and SOHO networks |

### Discussion

Why can thousands of unrelated home networks all use addresses such as `192.168.1.x` or `192.168.73.x` without conflicting with each other on the Internet?

## 3. Private address inside, public address outside

### LAN side: private

Your laptop, phone, printer or TV may use an address such as `192.168.73.8`. That address identifies the device inside the local network.

### WAN side: public

Your router has an Internet-facing address assigned upstream. Websites usually see that public-facing address rather than the private address of each home device.

**Same router, two conversations:** inside the LAN, devices communicate using private addressing. Toward the Internet, the router uses its WAN/public-facing address.

## 4. Fictional home-network example

The following fictional example illustrates a home network from different viewpoints.

Example: Windows shows the client as `192.168.73.8` with gateway `192.168.73.1`, while the external IP service reports `203.0.113.51`.

Example: the router WAN interface reports `203.0.113.51` as the Internet-facing IPv4 address.

| Where observed | IPv4 value | Meaning |
| --- | --- | --- |
| Example PC | `192.168.73.8` | Private client address on the home LAN |
| Default gateway | `192.168.73.1` | Router's LAN-side address |
| Example router WAN / external IP service | `203.0.113.51` | Documentation-only stand-in for a public-facing address |

## 5. NAT preview

**Network Address Translation (NAT)** explains how many private devices can access Internet services while sharing the router's public-facing IPv4 address.

GenAI visual: multiple private clients share one public-facing Internet address through the router.

**What NAT does**  
The router rewrites and tracks internal conversations as they move between private addressing and the Internet-facing side.

**Why it matters**  
Many private devices can share one public IPv4 address for outbound Internet access.

**What it does not prove**  
A valid private IP does not prove DNS, Wi-Fi quality, gateway reachability, ISP service or website availability.

### Discussion questions

- Which address is normal for a home laptop to have?
- Which address would a “What's my IP?” site report?
- If `ipconfig` and a public-IP website show different addresses, is that automatically a problem?

Reveal discussion answer

No. On a typical NATed home/SOHO network, the client has a private LAN address while the outside world sees the router's public-facing address.

## 6. Activity: label the NAT example

**Scenario:** a PC shows `192.168.73.8`, gateway `192.168.73.1`. In this fictional example, the router status page and external IP site show `203.0.113.51`.

1. Which address belongs to the PC inside the LAN?
2. Which address is the default gateway inside the LAN?
3. Which address is the router's public/WAN address?
4. Which address would a website probably see?
5. What technology allows many private devices to share the public address?

Reveal answers

1. `192.168.73.8`
2. `192.168.73.1`
3. `203.0.113.51`
4. `203.0.113.51`
5. NAT

## 7. APIPA: 169.254.x.x is a troubleshooting clue

APIPA / IPv4 link-local addressing commonly appears when a Windows client does not obtain its expected IPv4 configuration from DHCP.

### What you might see

`169.254.44.101`  
Mask: `255.255.0.0`  
Gateway: often blank

### What to ask first

Correct Wi-Fi? Cable/link present? Router/AP available? DHCP available? Did other clients receive normal settings?

**Beginner trap:** do not start with “DNS is broken” or “the website is down” when the client has a `169.254.x.x` address. First ask why it did not receive its normal network configuration.

## 8. Mini-case: APIPA clue

A student says: *“My laptop connects to Wi-Fi, but nothing opens.”*

```
IPv4 Address . . . . . . : 169.254.44.101
Subnet Mask  . . . . . . : 255.255.0.0
Default Gateway . . . .  :
```

What clue do you see? What is your first reasonable question? What would you **not** blame first?

Reveal support interpretation

The device did not receive a normal IPv4 configuration from DHCP. Start with the connection, expected network, router/AP availability and DHCP availability before blaming DNS or remote websites.

## 9. Loopback: 127.0.0.1

`127.0.0.1` points back to the local device itself. It is useful for testing the local TCP/IP stack.

### What it can tell you

A response from `ping 127.0.0.1` shows the local TCP/IP stack can respond.

### What it does not prove

It does not prove Ethernet, Wi-Fi, gateway, DNS or Internet connectivity.

```
ping 127.0.0.1
```

## 10. Hands-on: read your own IP clues

**Observation only:** do not change IP, DHCP, DNS, router or Wi-Fi settings. Do not share router passwords, Wi-Fi passwords, MAC addresses or full `ipconfig /all` screenshots.

Run:

```
ipconfig
```

If you need DNS or DHCP details:

```
ipconfig /all
```

- Find the active Wi-Fi or Ethernet adapter.
- Identify IPv4 address, subnet mask and gateway.
- Classify the IPv4 address: private, public, APIPA or loopback.
- Check whether DNS servers are listed.
- If visible, identify the DHCP server.
- Write one evidence-based support sentence.

**Example support note:** “My active adapter has a private 192.168.x.x address, gateway present and DNS present. No obvious addressing failure.”

## 11. Address detective

GenAI visual: use the special ranges as clues when classifying IPv4 addresses.

### Classify these before revealing the answer

| Address | Your classification |
| --- | --- |
| `192.168.10.23` |  |
| `10.20.5.9` |  |
| `172.20.10.4` |  |
| `198.51.100.5` |  |
| `169.254.30.8` |  |
| `127.0.0.1` |  |
| `8.8.8.8` |  |

Reveal classifications

|  |  |
| --- | --- |
| `192.168.10.23` | Private |
| `10.20.5.9` | Private |
| `172.20.10.4` | Private |
| `198.51.100.5` | Not private |
| `169.254.30.8` | APIPA / link-local |
| `127.0.0.1` | Loopback |
| `8.8.8.8` | Public |

**Common trap:** only `172.16.x.x` through `172.31.x.x` are in the RFC1918 private 172 range.

## 12. Visual quick reference

GenAI quick reference: read the IP address before changing settings.

## 13. Practice: same local network or not?

Assume your device is `192.168.73.8/24`. Which addresses appear to be on the same local /24 subnet?

| Address | Your prediction |
| --- | --- |
| `192.168.73.20` |  |
| `192.168.73.200` |  |
| `192.168.74.20` |  |
| `10.77.10.5` |  |
| `192.168.73.1` |  |

Reveal answers

- `192.168.73.20` — same /24
- `192.168.73.200` — same /24
- `192.168.74.20` — different /24
- `10.77.10.5` — different network
- `192.168.73.1` — same /24; in this example it is the local gateway

**Support translation:** if the destination is not on the local network, the client normally needs the default gateway to reach it.

## 14. Support triage: let the address clue choose the next question

| Evidence | Next reasonable question |
| --- | --- |
| Private IP + gateway + DNS present | Addressing looks normal; test gateway/DNS/service as needed. |
| `169.254.x.x` | Why did the device not obtain normal DHCP settings? |
| No default gateway | Is this device expected to reach other networks? |
| `127.0.0.1` | Remember: this only tests the local device. |
| Public IP directly on the PC | Could be legitimate, but it is not typical for a home NATed LAN. |
| Gateway works but names fail | Investigate DNS/name resolution. |

**Professional habit:** Observe → document → ask a clarifying question → test the least disruptive thing first.

## Exit ticket

1. Name the three RFC1918 private IPv4 ranges.
2. Why can many homes use the same private ranges?
3. What does NAT allow a home/SOHO router to do?
4. What does a `169.254.x.x` address usually suggest?
5. What does `127.0.0.1` test?
6. Why might `ipconfig` and a public-IP website show different IPv4 addresses?

**Takeaway:** the IPv4 address is not just a number — it is a troubleshooting clue.

## Sources

- **NSCC NETW 1027 Course Curriculum and Course Outline** — client connectivity, IPv4, special-purpose addressing and SOHO outcomes.
- **RFC 1918** — Address Allocation for Private Internets.
- **RFC 3927** — Dynamic Configuration of IPv4 Link-Local Addresses.
- **RFC 6890 / IANA IPv4 Special-Purpose Address Space Registry** — special-purpose IPv4 ranges.
- **RFC 3022** — Traditional IP Network Address Translator (Traditional NAT).
- **Microsoft Learn** — Windows `ipconfig` command documentation.
- **Instructor-provided screenshots** — home client, router WAN status and public-IP example.
- **GenAI visuals** — created with ChatGPT image generation and reviewed by instructor.

This lesson intentionally keeps NAT at a support-level preview. Deeper SOHO NAT/DHCP configuration will be covered later.
