# NETW 1027 | Windows Firewall Reference Guide – Version 4

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NETW 1027 · IPv4 · VERSION 4

# Windows Firewall Reference Guide

Practical student reference for viewing, creating, modifying, monitoring and testing firewall rules. All port numbers and IP addresses are illustrative examples.

REFERENCE 01

## Windows Firewall Reference Guide

A practical guide to viewing, creating, modifying and testing firewall rules.

### What is a firewall?

A firewall controls network traffic entering or leaving a computer. Rules determine which traffic is permitted or blocked.

### Use this guide as a reference

Choose the direction, program, protocol, port, profile and scope that match the task. Screenshots show examples only; use the values required for your own assignment.

### A firewall is a traffic checkpoint

Remote PC Local PC

### Inbound: new connections arriving at the local PC.

### Outbound: new connections initiated by the local PC.

REFERENCE 02

## Check firewall status

Control Panel → System and Security → Windows Defender Firewall

### Keep it enabled

Confirm the firewall is On and identify the connected network profile.

### Default behavior

Unmatched inbound traffic is normally blocked. Outbound traffic is normally allowed.

REFERENCE 03

## Notifications and network profiles

A rule applies only when its selected profile matches the connection.

### Notifications

Normally leave notifications enabled. For a controlled lab, they may be disabled to practice manual rules; this does not disable the firewall.

### Public, Private, Domain

Public: untrusted networks. Private: trusted networks. Domain: authenticated domain networks. Use the appropriate profile.

REFERENCE 04

## Open the management console

Select Advanced settings in Control Panel, or run wf.msc.

### Inbound Rules

Manage incoming connections to services on this computer.

### Outbound Rules

Manage connections initiated by this computer. Existing rules can be viewed or edited.

REFERENCE 05

## Read existing rules

Inspect rules before creating new ones; avoid changing unrelated system rules.

Inbound rule list

Outbound rule list

REFERENCE 06

## Choose the correct rule type

In the appropriate rule list, select New Rule…

### Program or Port

Program: matches a selected executable. Port: matches a TCP or UDP port, regardless of application unless further restricted.

### Predefined or Custom

Predefined: existing Windows feature rules. Custom: combine conditions such as protocol, application and addresses.

REFERENCE 07

## Specify protocol and ports

The port shown in this screenshot is an example, not a required value.

### TCP or UDP?

Choose the protocol required by the application. TCP and UDP port numbers are separate; the Port wizard creates a rule for one protocol at a time.

### Local versus remote

For an inbound service, specify its local listening port. For an outbound rule, the remote port often identifies the destination service.

REFERENCE 08

## Choose the action and profile

Allow or block matching traffic, then select the relevant network profiles.

### Action

Allow permits matching traffic; Block denies it. Explicit block rules generally override conflicting allow rules.

### Profile

The example shows all three selected. Select only profiles needed for the task.

REFERENCE 09

## Name and manage the rule

Use a meaningful name that identifies what the rule does.

### Finish and verify

Select Finish. Locate the rule in the rule list and verify Enabled, Action, Profile, Protocol and Port.

### Modify or remove

Double-click a rule to open Properties. Disable temporary rules when not needed, or delete rules created for a completed lab.

REFERENCE 10

## Restrict access using Scope

Scope controls which local and remote IPv4 addresses match the rule.

### Remote IP address

For an inbound rule, this is the source computer. Select These IP addresses and Add a specific address or subnet if required. The screenshot uses 192.168.50.21 as an example.

### Local IP address

This is an address on the computer hosting the rule. Leave Any IP address unless the task requires a specific local address. Other matching rules may still allow access.

REFERENCE 11

## Ping and application rules

Different applications and protocols require different rules.

### ICMPv4 / Ping

Look for File and Printer Sharing (Echo Request – ICMPv4-In). Enable only the rule matching the required profile and scope. Ping does not use a TCP or UDP port.

### Program rules

Choose Program in the New Rule wizard, browse to the actual executable, select the action and profiles, then name the rule.

### A successful ping does not prove that a TCP or UDP application is accessible.

REFERENCE 12

## Verify and troubleshoot

Use evidence rather than guessing or turning off the firewall.

### 1 Check the service

```
netstat -ano -p tcp
netstat -ano -p udp
```

Look for the required local port and process ID. UDP has no LISTENING state.

### 2 Check the rule

Verify direction, enabled state, action, protocol, port, profile and scope. Check for other matching rules.

### 3 Test remotely

```
Test-NetConnection <IP> -Port <port>
```

This tests TCP only. For UDP, use the actual application or Wireshark.

Remember: a firewall allow rule does not start an application. The service must be running and the network path must work.

REFERENCE 13

## Enable firewall logging

Logging records firewall activity so technicians can investigate connection problems.

### Where to find it

Open wf.msc > Properties. Select the relevant profile, then Logging > Customize.

### What to record

Log dropped packets: Yes. Log successful connections: Yes when troubleshooting. Click OK, then Apply or OK.

### Size and location

The example uses 4,096 KB. Logs have a size limit; older entries may be overwritten. Enable logging for the relevant profile. Example: Private profile logging settings

REFERENCE 14

## Read the firewall log

A log records activity over time; it is not a packet capture.

Default log file C:\Windows\System32\LogFiles\Firewall\pfirewall.log Open PowerShell as administrator to read the file if access is restricted.

POWERSHELL / Watch new log entries

```
Get-Content "$env:SystemRoot\System32\LogFiles\Firewall\pfirewall.log" -Tail 20 -Wait
```

Press Ctrl+C to stop watching. Check the log path in Properties if it differs.

### DROP

The firewall discarded a packet. Check the protocol, destination port, addresses and applicable rules.

### ALLOW

The firewall recorded permitted traffic. This does not guarantee the application worked correctly.

### Read the fields

Use the #Fields header to identify date, time, action, protocol, source IP, destination IP and ports. ICMP does not use ports.

REFERENCE 15

## Monitor firewall rules

Monitoring shows effective firewall rules, not a live list of network connections.

### Where to find it

In wf.msc, expand Monitoring and select Firewall. Review the effective rules listed by the console.

### What to inspect

Check Action, Direction, Profile, Program, Protocol, local and remote addresses, and ports.

### Where to make changes

Return to Inbound Rules or Outbound Rules to edit a rule. Use the log to investigate traffic and Netstat to check endpoints.

REFERENCE 16

## Choose the right troubleshooting tool

Start with the question you need to answer. Keep the firewall enabled.

### Netstat

Is the application listening? Which process owns the port?

### Firewall rules

Is there a matching allow or block rule for this traffic?

### Monitoring

Which effective rules are listed by the firewall console?

### Firewall log

Was traffic recorded as allowed or dropped?

```
Test-NetConnection
```

Can a remote computer establish a TCP connection?

### Wireshark

Are actual TCP or UDP packets being sent or received?

After troubleshooting: restore temporary logging settings and remove unneeded lab rules.

NEW IN VERSION 4 · REFERENCE 17

## Interpret illustrative firewall activity

Synthetic log example for learning; not an actual system record.

### Open the log

Start PowerShell using **Run as administrator**. If access is restricted, use an elevated session rather than changing system folder permissions.

File Explorer: firewall log folder. Windows may hide the .log extension.

```
Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log -Tail 10 -Wait
```

**-Tail 10**

Shows the last ten lines initially.

**-Wait**

Displays new lines as they are appended. Ctrl+C stops monitoring.

An elevated PowerShell session can show permitted outbound TCP and UDP traffic.

### Read one synthetic entry

```
2025-01-01 12:00:00 ALLOW UDP 192.168.50.20 198.51.100.82 55001 443 0 - - - - - - SEND 4242
```

| Field | Value | Meaning |
| --- | --- | --- |
| Date / time | 2025-01-01 12:00:00 | When the event was logged. |
| Action | ALLOW | The firewall recorded permitted traffic. |
| Protocol | UDP | The transport protocol; not an established TCP connection. |
| Source IP | 192.168.50.20 | The Staff PC sending the traffic. |
| Destination IP | 198.51.100.82 | The remote endpoint. |
| Source port | 55001 | The local source port. |
| Destination port | 443 | The remote UDP port; possibly QUIC, but the log alone cannot confirm the application protocol. |
| Direction / path | SEND | Outbound traffic. |
| Final field | 4242 | Consult the actual #Fields header before assigning a meaning; if labeled pid, this is a process ID. |

### What else do the results show?

Several TCP entries target remote port 443. Others target TCP 7680 on addresses such as 192.168.50.21 and 198.51.100.30. TCP 7680 is commonly associated with Windows Delivery Optimization, but the log does not prove the application identity. Check the process separately if needed.

**Important:** Every entry in the illustrative scenario says ALLOW and SEND. It does not show dropped packets or prove that a remote application successfully responded.

### Focus on dropped packets

```
Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log -Tail 10 -Wait | Select-String "\bDROP\b"
```

Enable dropped-packet logging for the appropriate profile first. Only matching lines will appear; no output does not by itself prove that all traffic is permitted.

### Check the actual field names

```
Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log -TotalCount 10
```

Look for the #Fields header. Use it to interpret the remaining fields rather than guessing from their position.
