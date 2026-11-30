# Netstat Made Simple Updated

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

## Slide 1

Netstat made simple

A quick inspection of network activity on your computer.

NETW 1027  /  IPv4 troubleshooting                                      01

YOUR WINDOWS PCNetstat

Web browserRemote TCP 443

File sharingLocal TCP 445

DNS clientUDP endpoint

Web serverLocal TCP 8000

What is listening?What am I connected to?Which process owns it?

Netstat reports information. It does not capture packets or change firewall rules.

## Slide 2

Two commands worth knowing

Do not memorize dozens of switches.

NETW 1027  /  IPv4 troubleshooting                                      02

netstat -an

Show connections and listening ports.

netstat -ano

Also show the process ID (PID).

netstat -ano -p tcp

-a = all connections and listening ports   •   -n = numeric addresses and ports-o = owning PID   •   -p tcp = IPv4 TCP only

## Slide 3

Understanding a connection

Imagine opening an HTTPS website.

NETW 1027  /  IPv4 troubleshooting                                      03

YOUR PC192.168.50.200:52134

WEB SERVER203.0.113.10:443

←  HTTPS  →

TCP  192.168.50.200:52134  203.0.113.10:443     ESTABLISHED

Local port: dynamically assigned by Windows.Foreign port: 443 (HTTPS). ESTABLISHED means the TCP connection succeeded.

## Slide 4

Is the application ready to receive connections?

A listening service is not the same as an accessible service.

NETW 1027  /  IPv4 troubleshooting                                      04

Jump BoxClient

FIREWALLBLOCKS

Staff PCTCP 8000

Remote testFAILED

Netstat on Staff PC:  0.0.0.0:8000   LISTENING

Jump BoxClient

FIREWALLALLOWS

Staff PCTCP 8000

Remote testSUCCESS

Netstat on Staff PC:  0.0.0.0:8000   LISTENING

Same listening port. Different firewall result.

## Slide 5

Which application is using the port?

A practical way to investigate a port conflict.

NETW 1027  /  IPv4 troubleshooting                                      05

netstat -ano | findstr :8000

TCP  0.0.0.0:8000  0.0.0.0:0  LISTENING  4820

PID 4820From Netstat

→

Task ManagerDetails tab

→

python.exeProcess identified

tasklist /fi "PID eq 4820"

## Slide 6

Netstat versus Wireshark

Different tools answer different questions.

NETW 1027  /  IPv4 troubleshooting                                      06

NETSTAT  /  Snapshot

WIRESHARK  /  Packet capture

Is port 8000 listening?Which process owns the port?What TCP connections exist?

Are DNS requests being sent?Is UDP traffic reaching the PC?What is inside the packets?

UDP has no LISTENING or ESTABLISHED TCP state. Netstat shows local UDP endpoints; Wireshark shows actual captured traffic.

## Slide 7

Live demo: put it all together

Use the existing Jump Box and Staff PC.

NETW 1027  /  IPv4 troubleshooting                                      07

Start Python

python -m http.server 8000 --bind 0.0.0.0

Inspect the port

netstat -ano -p tcp | findstr :8000

Test from Jump Box

Test-NetConnection <Staff-IP> -Port 8000

Allow TCP 8000

Create an inbound port rule; retest.

Stop Python

Verify the listening port disappears.

Repeat with Jellyfin

Compare TCP, UDP and program-based rules.

## Slide 8

1 | Start the web server and verify the port

Staff PC • 192.168.50.20 • TCP port 8000

NETW 1027  /  Live classroom evidence                                      08

Python starts the service.

0.0.0.0 = all local IPv4 addresses.

LISTENING = ready to accept connections.

9340 = process ID (PID).

## Slide 9

2 | The service is listening, but access fails

Jump Box • 192.168.50.21 → Staff PC • 192.168.50.20

NETW 1027  /  Live classroom evidence                                      09

PingSucceeded: True
The PC responds to ping.

TcpTestSucceeded: False
TCP port 8000 is not reachable.

Check the inbound firewall rules.

## Slide 10

3 | Allow TCP port 8000 and retest

Create an inbound port rule on the Staff PC; keep the firewall enabled.

NETW 1027  /  Live classroom evidence                                      10

Rule: port8000 test
Protocol: TCP
Local port: 8000
Action: Allow

TcpTestSucceeded: True
The TCP connection now works.

## Slide 11

4 | Stop Python: the connection fails again

An allow rule does not start a service. Both the service and access must be available.

NETW 1027  /  Live classroom evidence                                      11

Ctrl+C stops Python.
The first test succeeds; the next fails after Python stops.
Run Netstat again to verify that the listener is gone.
