# Introduction to Wireless GenAI

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 4

RADIO & ELECTROMAGNETIC ENERGY

What are radio waves?

Wi-Fi sends information by changing electromagnetic signals travelling through the air.

NETW 1027  •  INTRODUCTION TO WIRELESS

04

Frequency

How many wave cycles occur each second. Measured in hertz (Hz).

Wavelength

The distance between repeating points on a wave. Higher frequency means shorter wavelength.

Wi-Fi uses radio frequencies measured in gigahertz (GHz).

## Slide 6

FREQUENCIES & INTERFERENCE

Channels: sharing the radio spectrum

Wi-Fi networks divide each band into channels so nearby devices can communicate.

NETW 1027  •  INTRODUCTION TO WIRELESS

06

1

PLAN

2

3

4

5

6

PLAN

7

8

9

10

11

PLAN

In 2.4 GHz networks using 20 MHz channels, 1, 6 and 11 are common non-overlapping choices.

Neighboring networks • interference • channel congestion • distance

## Slide 8

CONNECTING TO WI-FI

What is an SSID?

The Service Set Identifier (SSID) is simply the network name shown to a device.

NETW 1027  •  INTRODUCTION TO WIRELESS

08

AVAILABLE NETWORKS

◉  Campus-WiFi

Secured

◉  Library-Guest

Guest

◉  Home-Network

Secured

SSID identifies the network

A password is separate from the network name.
A hidden SSID is not meaningful security.
Several APs can broadcast the same SSID.

## Slide 11

NETWORK HARDWARE

Router or access point?

Both provide Wi-Fi, but their main networking jobs are different.

NETW 1027  •  INTRODUCTION TO WIRELESS

11

Wireless access point

Adds wireless connectivity to an existing local network. Bridges Wi-Fi and Ethernet.

Wireless router

Connects different networks and often includes Wi-Fi, DHCP, NAT and a firewall.

AP mode: a consumer router may be switched to act mainly as an access point.

## Slide 13

REAL-WORLD PERFORMANCE

Why does Wi-Fi slow down?

Wireless is shared airtime. Slow signals and interference affect how efficiently everyone communicates.

NETW 1027  •  INTRODUCTION TO WIRELESS

13

STRONG SIGNAL

SAME DATA — LESS AIRTIME

WEAK / OLD CLIENT

SAME DATA — MORE AIRTIME

An old client does NOT automatically force all newer clients to its speed.

## Slide 14

ADDRESSING — OPTIONAL CONCEPT

WAN DHCP client. LAN DHCP server.

A home wireless router can receive an address upstream while assigning addresses to its own clients.

NETW 1027  •  INTRODUCTION TO WIRELESS

14

UPSTREAM NETWORK

DHCP SERVER

10.77.10.0/24

WIRELESS ROUTER

WAN: DHCP CLIENT

LAN: DHCP SERVER

WI-FI CLIENTS

GET LAN ADDRESSES

192.168.50.x

DHCP lease to WAN

LAN leases to clients

## Slide 16

WIRELESS SECURITY

What does encryption actually do?

Encryption protects the Wi-Fi radio link by making transmitted data unreadable without the right keys.

NETW 1027  •  INTRODUCTION TO WIRELESS

16

PLAINTEXT

HELLO CLASS

ENCRYPT

CIPHERTEXT

6F9A2D...B7

Authentication controls who may connect. Encryption protects what travels over the air.

## Slide 17

GOOD PRACTICE

A secure Wi-Fi network: the basics

Wireless security is more than simply naming the network and choosing a password.

NETW 1027  •  INTRODUCTION TO WIRELESS

17

WPA2 / WPA3

Use modern wireless authentication and encryption.

Strong passphrase

Use a long, unique Wi-Fi password.

Router admin login

Different from the Wi-Fi password; protect device settings.

Updates & guest Wi-Fi

Keep firmware current; separate visitors when appropriate.

## Slide 18

RECAP

What should you be able to explain?

Wireless fundamentals first. Configuration, NAT, and port forwarding come next.

NETW 1027  •  INTRODUCTION TO WIRELESS

18

1. What does “wireless” mean?

2. Which part of the spectrum does Wi-Fi use?

3. How do 2.4 GHz and 5 GHz differ?

4. What is an SSID?

5. Why do interference and distance affect speed?

6. How does WPA2/WPA3 protect the Wi-Fi link?
