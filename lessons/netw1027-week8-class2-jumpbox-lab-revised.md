# NETW 1027 Week 8 — Proxmox VM Troubleshooting Lab

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NSCC training campus · NETW 1027 · Week 8

# Windows Jump Box Network Investigation

TCP/UDP, ports, ping and traceroute · Guided practice before exam review

## Before you begin

## Exercise 1 — Identify your VM

```
ipconfig /all
```

1. Record your VM's IPv4 address and subnet mask.
2. Record its default gateway (if configured).
3. Is DHCP enabled?
4. What adapter name is displayed?
5. Is the gateway within your VM's subnet?

## Exercise 2 — Test connectivity

```
ping 127.0.0.1
ping <your-VM-IPv4-address>
ping <your-default-gateway>
ping 8.8.8.8
```

Replace placeholders with the values from Exercise 1. Skip a gateway test if no gateway is configured. Record success/failure and explain what each result does *and does not* establish. ICMP may be filtered.

## Exercise 3 — DNS name lookup

```
nslookup example.com
nslookup google.ca
```

1. Record the DNS server used by your jump box.
2. Record one returned IP address for each name.
3. Explain the difference between a hostname and an IP address.
4. Compare `ping 8.8.8.8` with `ping example.com`. What extra step does the hostname test require?

## Exercise 4 — Observe the route

```
tracert -d 8.8.8.8
```

`-d` disables reverse DNS name resolution. Record the first responding hop, number of displayed hops, any `* * *` lines, and whether later hops respond. A silent hop does not necessarily indicate a broken route. NAT and lab firewall policies may restrict the trace.

## Exercise 5 — TCP connections and ports

```
netstat -ano
```

Find one `LISTENING` TCP endpoint and, if present, one `ESTABLISHED` TCP connection. Record the local address/port, remote address/port and connection state. An established connection may not be present at every moment.

```
powershell Test-NetConnection 8.8.8.8 -Port 53
```

This tests a TCP connection to port 53 only; it is **not** a UDP DNS test and is not a substitute for the separate `nslookup` exercise. The test may fail because of network policy. Record the result without trying to fix it.

## Observation worksheet

| Check | Result / explanation |
| --- | --- |
| VM IPv4 / mask | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Gateway / DHCP | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Loopback ping | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Own-IP ping | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Gateway ping | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| External-IP ping | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| First tracert hop | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Tracert timeouts | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| TCP listening port | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| TCP test result | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |

## Troubleshooting discussion

1. Your VM can ping the gateway but cannot ping 8.8.8.8. What would you investigate next?
2. Tracert shows timeouts at hop 2 but hop 3 replies. Is the route necessarily broken?
3. Ping to a destination succeeds, but a TCP port test fails. What can you conclude?

Instructor discussion prompts

Consider upstream routing, NAT and filtering; silent routers may still forward traffic; ICMP and TCP tests measure different behaviours; DNS settings, network access and filtering can differ between the physical desktop and the Proxmox jump box.

## Exam readiness

Be prepared to explain local vs remote destinations, the default gateway, source and destination IP addresses, TCP vs UDP, ports 22/53/80/443, and how ping, nslookup, tracert and netstat provide different troubleshooting evidence.

## References

NETW 1027 Week 8 instructor slides and study notes; Microsoft Learn: tracert; RFC 9293: TCP; RFC 768: UDP.
