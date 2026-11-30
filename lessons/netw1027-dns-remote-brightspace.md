# NETW 1027 – DNS: Finding Things by Name

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 • Remote Lesson

# DNS: Finding Things by Name

A practical introduction to how a client turns names into addresses and how to recognize a DNS problem.

**Big idea:** DNS helps a client translate a human-friendly hostname into information such as an IP address. For NETW 1027, the goal is not deep DNS administration — it is understanding the service and troubleshooting it logically.

## Learning goals

- Explain the basic purpose of DNS.
- Distinguish DNS from DHCP and the default gateway.
- Identify a configured DNS server with `ipconfig /all`.
- Use `nslookup` to query DNS.
- Distinguish a likely DNS failure from a more general connectivity problem.

## 1. DNS connects names to addresses

Humans prefer names such as `www.example.com`. Networks ultimately deliver traffic using IP addresses. DNS helps bridge that gap.

Simplified view

**Hostname:** `www.example.com`

**DNS lookup:** “What address is associated with this name?”

**Result:** one or more DNS records, such as an IPv4 or IPv6 address.

**Remember:** DNS finds information about a name. DNS is not the same thing as the router, the default gateway or DHCP.

## 2. Three different jobs

| Service / setting | Job |
| --- | --- |
| **DHCP** | Can give a client its IP configuration automatically. |
| **DNS** | Helps translate hostnames into records such as IP addresses. |
| **Default gateway** | The device/address a client uses to reach other networks. |

On a small home network, the same router may perform several of these functions. They are still different jobs.

## 3. A and AAAA records

| Record | What it represents |
| --- | --- |
| **A** | An IPv4 address associated with a name. |
| **AAAA** | An IPv6 address associated with a name. |
| **CNAME** | An alias that points one hostname toward another hostname. Awareness only for this course. |

Other DNS record types exist, but you do not need to memorize a large record list for NETW 1027.

## 4. The resolver concept

Your PC normally asks a configured **DNS resolver** for an answer. Behind the scenes, the resolver may already have the answer cached or may have to find it.

**Client → DNS resolver → answer**

There is a deeper hierarchy involving root, top-level-domain and authoritative DNS servers, but for this course the important point is that your client normally asks a resolver rather than personally doing all of that research.

## 5. Find your configured DNS server

On your own Windows PC, open Command Prompt and run:

```
ipconfig /all
```

Find the active Wi-Fi or Ethernet adapter and look for:

- IPv4 Address
- Subnet Mask
- Default Gateway
- DNS Servers

**Read only.** Do not change your DNS settings for this activity.

## 6. Use nslookup

`nslookup` asks DNS for information about a name.

```
nslookup example.com
nslookup google.com
```

Notice:

- Which DNS server answered?
- Which hostname did you query?
- What address or records came back?
- Did the request time out or fail?

What if Server says “Unknown”?

That does not automatically mean DNS itself is broken. It can simply mean the DNS server's own IP address did not reverse-resolve to a hostname. Focus on whether the query itself receives an answer.

## 7. DNS cache

Windows can cache recent DNS information. You can inspect the cache with:

```
ipconfig /displaydns
```

You do not need to analyze every entry. The point is simply that repeated lookups can be faster because the client may already have information cached.

## 8. DNS problem or network problem?

Troubleshooting works best when you gather evidence instead of immediately changing settings.

| Evidence | What it suggests |
| --- | --- |
| Direct IP connectivity fails too | Investigate the network path first: adapter, addressing, gateway, Wi-Fi, routing or firewall. |
| IP connectivity works but hostname lookup fails | DNS becomes a strong area to investigate. |
| DNS resolves successfully but a website still fails | The problem may be somewhere else: web service, firewall, proxy, TLS, application or ISP. |

**Important:** one test does not prove the exact root cause. Build a picture from several pieces of evidence.

## 9. Guided activity: DNS Detective

1

**Inspect your active adapter**

```
ipconfig /all
```

Record your DNS server(s).

2

**Query two names**

```
nslookup example.com
nslookup google.com
```

Record the server used and whether an answer was returned.

3

**Look at the DNS cache**

```
ipconfig /displaydns
```

Find one recognizable hostname if possible.

4

**Explain the evidence**

- What DNS server is configured?
- Did `nslookup` return an answer?
- What would you investigate next if it timed out?

## 10. Troubleshooting cases

Case A — IP works, name lookup times out

```
ping 8.8.8.8        → replies
nslookup example.com → times out
```

**Best interpretation:** you have evidence that at least some IP connectivity works. DNS configuration, reachability or the DNS service should now be investigated.

Case B — nslookup succeeds, website still fails

**Best interpretation:** DNS has returned an answer. Do not keep blaming DNS automatically. Continue with browser/application, firewall, proxy, TLS, service availability or broader network troubleshooting.

Case C — DNS server appears to be the home router

This is common. A home router may provide DHCP, act as the default gateway and also provide or forward DNS queries. These are still separate network functions even when one box performs all three.

## 11. Quick check

1. What does DNS stand for?
2. What is the basic job of DNS?
3. Which DNS record is commonly associated with an IPv4 address?
4. Which Windows command shows configured DNS servers?
5. If an IP address is reachable but a hostname will not resolve, what service would you investigate?

## References

- NSCC NETW 1027 course curriculum and official workplan.
- Microsoft Learn — `ipconfig` and `nslookup` documentation.
- Cloudflare Learning Center — DNS fundamentals.
- ICANN — DNS and root server background material.

NETW 1027 • training campus • AI-generated learning material, instructor reviewed
