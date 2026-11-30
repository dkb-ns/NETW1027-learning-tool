# NETW 1027 | Detailed Firewall Study Guide — Theory + Practical

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

NSCC · NETW 1027 · COMPANION TO THE 35-SLIDE FIREWALL STORY WORKSHOP

# Firewall Field Guide Investigate. Test. Explain.

A detailed, self-paced study guide that fills in the gaps between the presentation slides: what the commands mean, why the tests behave differently, and how to distinguish a stopped service from a blocked connection.

Windows 11Proxmox VMsPython HTTPPowerShellNmapFirewall rules15 chapters

**Updated:** Includes the split Theory + Instructor Demo sequence, built-in ICMPv4 Echo Request rules, ping testing, Netstat/PID interpretation and PowerShell evidence collection.

### STUDY NAVIGATION

01The mystery: is the Staff PC offline?02Follow the packet03Firewall layers and traffic direction04Protocols and the tests we use05Prepare the Staff PC with Python05ANetstat: listeners, connections and PID06PowerShell transcripts: reliable evidence07Windows Firewall profiles and rule precedence07AUnderstanding ping and built-in Windows Firewall rules08Inspect the rule using PowerShell08AInstructor walkthrough: enable ping, test, and disable ping09Install Nmap and interpret results09ATroubleshooting toolkit, Linux comparison and evidence10Run three controlled experiments11Troubleshooting decision tree12NAT, port forwarding and DMZ13Least privilege and safe cleanup14Review questions and self-check

CHAPTER 01 · EXTENDED STUDY NOTES

## The mystery: is the Staff PC offline?

A failed ping is one observation, not a diagnosis.

The lesson follows a technician on the **Jump Box** investigating a report that the **Staff PC** is down. Three separate questions must be answered:

**Host reachability**

Can an IP packet reach the destination and receive a reply? Ping tests ICMP Echo, which a firewall can block.

**Service availability**

Is a process listening on the intended TCP port? A running PC with a stopped web service can refuse connections.

**Application response**

Can a browser actually retrieve the web page? A listening TCP port is not proof that the application is healthy.

**Diagnostic habit:** state what each test proves, and what it does not prove. Avoid the shortcut “ping failed, so the computer is offline.”

CHAPTER 02 · EXTENDED STUDY NOTES

## Follow the packet

Source, destination, protocol, destination port, and firewall action.

Jump Box  
192.168.50.21**TCP SYN → port 80**Staff PC  
192.168.50.20

These are *illustrative addresses*. Use the addresses assigned to your Proxmox VMs. For an inbound Windows Firewall rule on Staff PC, the **remote address** is the Jump Box source address, and the **local port** is 80.

| Rule field | Example | What it means |
| --- | --- | --- |
| Direction | Inbound | Traffic arriving at Staff PC |
| Action | Allow | Permit traffic that matches this rule |
| Protocol | TCP | Connection-oriented transport |
| Local port | 80 | Destination service port on Staff PC |
| Remote address | 192.168.50.21 | Only the Jump Box is allowed by this rule |

A client also uses a temporary *ephemeral source port*; that is different from the destination service port 80.

CHAPTER 03 · EXTENDED STUDY NOTES

## Firewall layers and traffic direction

An edge firewall and a host firewall solve different problems.

**Edge firewall:** filters traffic crossing the boundary between networks, such as a SOHO router or pfSense gateway. **Internal firewall:** limits movement between internal zones or server networks. **Host firewall:** runs on the endpoint and protects that endpoint even when traffic stays within a local subnet.

**Inbound vs outbound is relative to the device running the firewall.** A Jump Box initiating HTTP to Staff PC is outbound from Jump Box and inbound to Staff PC.

Windows Defender Firewall commonly permits outbound connections by default and blocks unsolicited inbound connections unless an allow rule applies. Always check the actual profile and local policy rather than assuming defaults.

**Stateful inspection:** when an allowed TCP connection is established, related return packets are generally handled as part of that connection; you do not need to open every temporary client source port individually.

CHAPTER 04 · EXTENDED STUDY NOTES

## Protocols and the tests we use

ICMP, TCP, HTTP, and Nmap answer different questions.

| Test | What it checks | Important limitation |
| --- | --- | --- |
| `netstat -ano` (on Staff PC) | Local connections, listening ports, and Process IDs (PIDs) | Does not prove the Jump Box can reach the service |
| `ping` | ICMP Echo Request/Reply | Echo may be blocked even when TCP works |
| `Test-NetConnection -Port 80` | TCP connection to a destination port | Does not validate the webpage contents |
| `nmap -sT -Pn -p 80` | TCP connect scan of port 80 | `-Pn` skips host discovery; it does not prove host is online |
| Browser `http://IP/` | Actual HTTP request | Success depends on web application and network path |

Common ports to recognize: HTTP 80/TCP, HTTPS 443/TCP, SSH 22/TCP, SMTP 25/TCP, RDP 3389/TCP (and UDP in some deployments), DNS 53/UDP and TCP. A port number alone does not guarantee the expected service is running there.

CHAPTER 05 · EXTENDED STUDY NOTES

## Prepare the Staff PC with Python

The server is an experiment, not a production web host.

Windows 11 does not necessarily include a working Python interpreter. Check before installing. On the **Staff PC**, use an elevated PowerShell window:

```
py --version
winget --version
winget install --id Python.Python.3.13 --exact --source winget
```

After installing, open a fresh PowerShell session and verify with `py --version` or `python --version`. If the WinGet package is unavailable, use `winget search Python.Python` and select an appropriate official Python package. The launcher `py` may not be installed in every configuration.

```
New-Item -ItemType Directory C:\WebLab -Force
Set-Content C:\WebLab\index.html "NETW 1027 - Staff PC test page"
Set-Location C:\WebLab
py -m http.server 80 --bind 0.0.0.0
```

Run the final command in a **separate Staff PC PowerShell window**. It remains busy serving requests; closing that window or pressing Ctrl+C stops the service. If TCP port 80 is already in use, find the process or ask your instructor before changing the lab.

**Why `0.0.0.0`?** It tells the server to listen on all IPv4 interfaces, not just loopback. It does not itself create a Windows Firewall allow rule.

CHAPTER 05A · NETSTAT TROUBLESHOOTING

## Netstat: is anyone listening?

Before blaming Windows Firewall, confirm that the service has opened its port.

**Netstat** (network statistics) is a command-line troubleshooting tool that displays network connections and listening ports on a computer. It helps you determine whether the Python web server is listening, what connections are established, and which process owns a socket. It does **not** tell you whether a remote firewall will permit the connection.

Staff PC  
Python HTTP server**Netstat checks locally  
TCP port 80**Jump Box  
Nmap tests remotely

### Read a real-looking example, field by field

With the Python server running on the **Staff PC**, open another PowerShell window and run:

PS C:\> netstat -ano | findstr :80

Proto Local Address Foreign Address State PID
TCP 0.0.0.0:80 0.0.0.0:0 LISTENING 4320

**0.0.0.0:80** — Local TCP port 80 on all IPv4 interfaces**LISTENING** — A program is waiting for TCP connections**4320** — PID, or *Process ID*; not an IP address

The **Foreign Address** column shows the remote endpoint of a connection. For a listening socket, `0.0.0.0:0` is a placeholder because no specific remote endpoint is connected. The numbers in this example are illustrative; your PID will probably be different.

To discover which program owns the listening port, replace the example PID with the one *your* output shows:

```
Get-Process -Id 4320
```

**Important:** `LISTENING` proves that a local program has a listening socket. It does **not** prove the Jump Box can reach the service. That is why we follow Netstat with `Test-NetConnection` or Nmap from the Jump Box.

### Three practical use cases

**1. Is the web server listening?**

```
netstat -ano | findstr :80
```

On Staff PC, look for `LISTENING` on TCP port 80. Avoid confusing `:80` with an unrelated remote port 80; read the *Local Address* column.

**2. What connections exist?**

```
netstat -an
```

Lists current connections and listening ports using numeric IP addresses and port numbers. Look for states such as `ESTABLISHED` and `LISTENING`.

**3. Which process owns a connection?**

```
netstat -ano
Get-Process -Id <PID>
```

The final column is the Process ID. Identify the application behind a suspicious or unexpected listening port.

### What do the switches mean?

| Option | Meaning | Why it helps |
| --- | --- | --- |
| `-a` | All active connections and listening TCP/UDP ports | Find listeners as well as active sessions |
| `-n` | Numeric IP addresses and ports, no name resolution | See port numbers clearly, and usually get faster output |
| `-o` | Add the PID (Process ID) | Identify which application owns a connection or listener |
| `| findstr :80` | Filter the displayed text for `:80` | Shorten the output, but inspect the columns to avoid false matches |

### Netstat, PowerShell, Nmap: different evidence

| Where? | Command | Question answered |
| --- | --- | --- |
| Staff PC | `netstat -ano | findstr :80` | Is TCP port 80 listening locally, and what is its PID? |
| Staff PC | `Get-NetTCPConnection -LocalPort 80 -State Listen` | PowerShell's structured view of the same local TCP listener |
| Jump Box | `Test-NetConnection <STAFF_PC_IP> -Port 80` | Can this computer establish a TCP connection to the service? |
| Jump Box | `nmap -sT -Pn -p 80 <STAFF_PC_IP>` | Does Nmap report the remote port as open, closed or filtered? |

### Connection to Linux

The troubleshooting principle is the same in Linux: inspect local listening sockets first, then test remotely. Modern Linux commonly uses `ss`, while `netstat` may be installed as part of the older `net-tools` package.

```
# Linux: show listening TCP/UDP sockets and owning processes
sudo ss -tulnp

# Linux: show listening TCP sockets (numeric addresses and ports)
ss -tln

# Older Linux systems with net-tools installed
sudo netstat -tulnp
```

**Mini scenario:** The Python command is running, but Nmap reports port 80 as filtered. First use Netstat on Staff PC to confirm `LISTENING`. Then check the inbound Windows Firewall rule, its active profile, remote-IP scope, and any conflicting block rule. Do not disable the whole firewall.

Self-check: Netstat shows LISTENING with PID 4320, but Jump Box cannot connect. What does that tell us?

It proves a service is listening locally on Staff PC, but not that the network path or firewall permits the Jump Box connection. Check the destination IP, active firewall profile, TCP 80 allow rule and remote-IP restriction.

Self-check: Why is 4320 not an IP address?

It is a Process ID (PID), the operating system's number identifying a running process. You can use `Get-Process -Id 4320` to identify its owner.

CHAPTER 06 · EXTENDED STUDY NOTES

## PowerShell transcripts: reliable evidence

Capture both the configuration and the test results.

**Staff PC transcript**

```
Start-Transcript -Path "$env:USERPROFILE\Desktop\Firewall_StaffPC.txt" -Append
```

Capture server checks and firewall rules here.

**Jump Box transcript**

```
Start-Transcript -Path "$env:USERPROFILE\Desktop\Firewall_JumpBox.txt" -Append
```

Capture ping, Nmap, and TCP connection results here.

**If PowerShell closes:** reopen it and repeat the same `Start-Transcript ... -Append` command. Existing text is preserved; work performed while no transcript is active will not appear. Use `Stop-Transcript` at the end. The transcript records the current PowerShell session, not every other terminal window or GUI click.

Because firewall rules are created through `wf.msc`, students must run inspection commands afterward so the transcript contains the actual rule settings. Transcripts are useful classroom evidence but are not tamper-proof.

CHAPTER 07 · EXTENDED STUDY NOTES

## Windows Firewall profiles and rule precedence

Why an allow rule might not work.

Open `wf.msc` and check which profile is active. Domain, Private, and Public profiles are different policy contexts; a rule enabled only for Private may not apply if the Staff PC currently uses Public.

Windows Defender Firewall does **not** use a simple administrator-controlled top-to-bottom first-match list like a traditional Cisco IOS ACL. In ordinary Windows Firewall policy, an explicit matching block rule generally takes precedence over a conflicting allow rule. There are advanced authenticated bypass exceptions outside the scope of this lab.

**Example:** An allow rule permits TCP 80 from the Jump Box, but a matching enabled explicit block rule prevents it. Moving the allow rule higher in the `wf.msc` display will not fix the conflict.

Use the principle of least privilege: allow TCP 80 from only the Jump Box remote IP rather than from every device. The rule should be enabled, inbound, TCP, local port 80, correct profile, and correctly scoped remote address.

FIELD GUIDE · EXPANDED PRACTICAL

## Understanding ping and built-in Windows Firewall rules

The ping mystery begins with an important distinction: ICMP Echo Requests and Windows file sharing are different kinds of network traffic.

**Ping**

Uses ICMPv4 Echo Request and Echo Reply messages. There is no TCP or UDP port number for ping.

**SMB file sharing**

Typically uses TCP port 445. Enabling ping does not require enabling SMB.

**Python HTTP**

Our temporary web server listens on TCP port 80. A successful HTTP connection does not depend on ping working.

### Why does ping appear under “File and Printer Sharing”?

Windows includes built-in inbound firewall rules whose names commonly include **File and Printer Sharing (Echo Request - ICMPv4-In)**. That name reflects how Microsoft grouped these rules; it does not mean you must enable all file-sharing rules to allow ping. You should enable only the relevant **Echo Request - ICMPv4-In** rule for the active firewall profile.

### Find out which firewall profile is active

```
Get-NetConnectionProfile
Get-NetFirewallProfile | Format-Table Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

**Public** is commonly the restrictive profile for untrusted networks; **Private** is used for trusted networks; **Domain** applies when the computer authenticates to a domain network. Our VMs are standalone, so check the actual profile instead of assuming.

### Find the existing Echo Request rules

```
Get-NetFirewallRule |
    Where-Object DisplayName -like "*Echo Request*ICMPv4*" |
    Format-Table DisplayName, Enabled, Profile, Direction, Action -AutoSize
```

The output may show more than one rule, including rules for different profiles. The **Enabled** column tells you whether a rule is active; the **Profile** column identifies where it applies. An enabled allow rule is not a guarantee that ping will work: another matching explicit block rule or a different network problem can still prevent a reply.

**Do not enable the entire File and Printer Sharing group.** That could allow traffic unrelated to ping, including SMB services. Enable only the Echo Request rule needed for this experiment.

### What happens when the rule is disabled?

If the default inbound firewall policy is blocking unsolicited traffic and no other matching allow rule exists, disabling the ICMP Echo Request allow rule will prevent ping replies. The Staff PC may still serve HTTP normally through its separate TCP 80 allow rule. This is the point of the class investigation: **ping fails ≠ PC offline.**

Back to top ↑

CHAPTER 08 · EXTENDED STUDY NOTES

## Inspect the rule using PowerShell

The three views needed to understand one rule.

`Get-NetFirewallRule` shows rule metadata; port and address conditions are stored in associated filter objects.

```
$rule = Get-NetFirewallRule -DisplayName "NETW1027 - Allow HTTP"
$rule | Format-List DisplayName,Enabled,Direction,Action,Profile
$rule | Get-NetFirewallPortFilter | Format-List Protocol,LocalPort,RemotePort
$rule | Get-NetFirewallAddressFilter | Format-List LocalAddress,RemoteAddress
```

**Interpretation:** `LocalPort : 80` and `Protocol : TCP` establish the service; `RemoteAddress : [Jump Box IP]` demonstrates source restriction. `Action : Allow` and `Enabled : True` show the rule state, but another matching block or policy may still prevent the connection.

```
Get-NetFirewallProfile | Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction
Get-NetTCPConnection -LocalPort 80 -State Listen -ErrorAction SilentlyContinue
```

The second command checks whether a process is listening on port 80. A firewall rule cannot start a stopped application.

FIELD GUIDE · EXPANDED PRACTICAL

## Instructor walkthrough: enable ping, test, and disable ping

This is the exact instructor demonstration sequence. **Staff PC** hosts the service and controls the firewall; **Jump Box** sends the test traffic.

### 1 · STAFF PC — Identify the active profile and current rules

Open PowerShell as Administrator. These commands work before you create any classroom rules.

```
Get-NetConnectionProfile
Get-NetFirewallProfile
Get-NetFirewallRule | Select-Object -First 10 DisplayName, Enabled, Direction, Action
```

Explain that the rule list is not a Cisco-style first-match ACL; Windows ordinarily gives explicit matching block rules precedence over matching allow rules.

### 2 · STAFF PC — Start Python and leave it running

```
New-Item -ItemType Directory -Path C:\WebLab -Force
Set-Content -Path C:\WebLab\index.html -Value "NETW 1027 - Staff PC test page"
Set-Location C:\WebLab
py -m http.server 80 --bind 0.0.0.0
```

Run the web server in its **own PowerShell window**. If the Windows Security popup asks to allow Python, choose **Cancel** for this exercise so you can create a deliberately scoped firewall rule yourself. Keep the server window open.

### 3 · STAFF PC — Verify Python is listening

```
netstat -ano | findstr ":80 "
Get-NetTCPConnection -LocalPort 80 -State Listen
```

Example: `TCP 0.0.0.0:80 0.0.0.0:0 LISTENING 4320`. **0.0.0.0:80** means port 80 on all IPv4 interfaces; **LISTENING** means the process is waiting for connections; **4320** is a *PID*, not an IP address. Identify that process with:

```
Get-Process -Id 4320
```

Replace 4320 with the actual PID shown on your VM.

### 4 · JUMP BOX — Find its IPv4 address

```
ipconfig
```

Write down the Jump Box IPv4 address. This is the **remote/source IP** you will allow on Staff PC.

### 5 · STAFF PC — Create the HTTP allow rule

```
wf.msc
```

In **Inbound Rules → New Rule**, choose: **Port → TCP → Specific local ports 80 → Allow the connection → Active profile → Name: NETW1027 - Allow HTTP → Finish**.

**Not finished yet:** double-click the new rule → **Scope** → **Remote IP address** → **These IP addresses** → **Add** → enter the Jump Box's actual IPv4 address → OK/Apply. Keep the Windows Firewall enabled.

### 6 · STAFF PC — Inspect what you created

```
Get-NetFirewallRule -DisplayName "NETW1027*" |
    Format-List DisplayName, Enabled, Direction, Action, Profile

Get-NetFirewallRule -DisplayName "NETW1027*" | Get-NetFirewallPortFilter

Get-NetFirewallRule -DisplayName "NETW1027*" | Get-NetFirewallAddressFilter
```

The first command shows the rule; the second shows protocol and port; the third shows the permitted remote IP. **These commands return nothing before you create a rule whose name starts with NETW1027.**

### 7 · JUMP BOX — Test HTTP from another computer

```
$staffIP = "192.168.50.20"  # REPLACE with your Staff PC IPv4 address
Test-NetConnection $staffIP -Port 80
Invoke-WebRequest "http://$staffIP/" | Select-Object -ExpandProperty Content
```

**TcpTestSucceeded: True** proves that TCP port 80 is reachable from this source. If it fails, check the service, active profile, source IP, and other matching firewall rules.

### 8 · STAFF PC — Enable only the ping rule

```
wf.msc
```

Go to **Inbound Rules**, locate **File and Printer Sharing (Echo Request - ICMPv4-In)**, identify the rule for the active profile, note its original enabled state, and choose **Enable Rule** if it was disabled.

### 9 · JUMP BOX — Test ping

```
ping $staffIP
```

Observe whether Echo Replies arrive. If they do not, do not immediately assume the PC is offline; check matching rules and connectivity.

### 10 · STAFF PC — Disable the same ping allow rule

Return to **wf.msc** and disable the exact Echo Request allow rule you enabled. Do not disable the entire firewall.

### 11 · JUMP BOX — Repeat ping and HTTP tests

```
ping $staffIP
Test-NetConnection $staffIP -Port 80
```

In a typical default-block inbound configuration, ping now fails while HTTP succeeds. If ping still works, another applicable allow rule may exist. Restore the built-in rule to its original state after the test.

**Optional stronger demonstration:** create a narrowly scoped custom *Block ICMPv4 Echo Request* rule for the Jump Box source IP to illustrate explicit-block precedence. Keep this separate from the built-in-rule exercise and remove the temporary rule during cleanup.

Back to top ↑

CHAPTER 09 · EXTENDED STUDY NOTES

## Install Nmap and interpret results

Use one host and one port, not a broad network scan.

On the Jump Box:

```
winget install --id Insecure.Nmap --exact --source winget
# Open a new PowerShell window if the command is not recognized
nmap --version
nmap -sT -Pn -p 80 <STAFF_PC_IP>
```

| State | Typical interpretation |
| --- | --- |
| **open** | A service accepted the TCP connection. |
| **closed** | The host responded, but no service accepted the connection on that port (often TCP RST). |
| **filtered** | A filtering device prevented Nmap from determining whether the port was open or closed, often by dropping packets. |

`-sT` requests a TCP connect scan; `-Pn` skips host-discovery probes; `-p 80` restricts the scan to port 80. Scan only your assigned Staff PC. If a firewall blocks traffic silently, expect *filtered* rather than *closed*; results depend on how packets are handled.

FIELD GUIDE · EXPANDED PRACTICAL

## Troubleshooting toolkit, Linux comparison and evidence

The practical uses several tools because each one answers a different troubleshooting question. A single successful command rarely proves everything.

**netstat -an**

What connections and listening ports are present? The `-a` switch shows all connections/listeners; `-n` uses numeric addresses.

**netstat -ano**

Which PID owns the socket? `-o` adds the owning process ID.

**Get-Process -Id PID**

Which program corresponds to that PID?

**Test-NetConnection**

Can Jump Box make a TCP connection to the target port?

**Nmap**

From the remote computer, does TCP 80 appear open, closed, or filtered?

**Get-NetFirewallRule**

What rules exist? Pair it with port/address filters to inspect the actual conditions.

### Three Netstat examples worth practising

```
netstat -an
netstat -ano
netstat -ano | findstr ":80 "
```

**Use case 1:** Check whether Python is actually listening before investigating the firewall. **Use case 2:** Look at established connections when troubleshooting application traffic. **Use case 3:** Identify a suspicious or unexpected listening port and map its PID to a process.

### Linux comparison

```
ss -tuna
ss -ltnp   # may need sudo to show owning processes
netstat -an   # only if net-tools is installed
```

Linux commonly uses `ss` as a modern socket-inspection utility. The concept—listeners, connections, ports, process ownership—is the same even though command syntax differs.

### Collect evidence without screenshots

Use a separate administrative PowerShell window for each VM's transcript. Keep the Python web server running in its own window; output from that separate window is not automatically recorded by the transcript.

```
# STAFF PC
Start-Transcript -Path "$env:USERPROFILE\Desktop\Firewall_StaffPC.txt" -Append

# JUMP BOX (run on that VM, not Staff PC)
Start-Transcript -Path "$env:USERPROFILE\Desktop\Firewall_JumpBox.txt" -Append
```

If you close the PowerShell window, reopen it and run the same `Start-Transcript` command with `-Append`. Earlier evidence remains in the file; commands performed while transcription was off will not be captured. When finished, run `Stop-Transcript` on each VM.

### Nmap's three common results

```
nmap -sT -Pn -p 80 192.168.50.20  # replace the IP
```

**open:** a service accepted the TCP connection. **closed:** the target refused the connection. **filtered:** probes were blocked or did not get a conclusive response. `-Pn` skips host discovery; it does not prove the host is online. Test only your own assigned VMs.

### Cleanup matters

Stop Python with `Ctrl+C` in its server window, restore the built-in ping rule to its **original** state, and remove only temporary `NETW1027` classroom rules after reviewing them. Do not disable Windows Firewall globally.

Back to top ↑

CHAPTER 10 · EXTENDED STUDY NOTES

## Run three controlled experiments

Change one variable at a time and compare.

1. **HTTP allowed:** Python server running, scoped TCP 80 rule enabled. From Jump Box run `Test-NetConnection <STAFF_PC_IP> -Port 80`, Nmap, and a browser test. Record results.
2. **HTTP blocked or rule disabled:** disable only the temporary TCP 80 allow rule, keeping Python running. Repeat the same tests. A different existing allow rule may affect the result; investigate rather than forcing an expected answer.
3. **Ping blocked, HTTP allowed:** re-enable TCP 80 allow and create a scoped inbound ICMPv4 Echo Request block rule. Repeat ping and TCP 80 tests. Record the contrasting results.

```
Write-Output "TEST A - HTTP ALLOWED"
Test-NetConnection <STAFF_PC_IP> -Port 80
nmap -sT -Pn -p 80 <STAFF_PC_IP>

Write-Output "TEST C - PING BLOCKED, HTTP ALLOWED"
ping <STAFF_PC_IP>
Test-NetConnection <STAFF_PC_IP> -Port 80
```

**What to explain:** Why is the computer not necessarily offline when ping fails? Why is `open` evidence of a listening service, not evidence of a secure application?

CHAPTER 11 · EXTENDED STUDY NOTES

## Troubleshooting decision tree

Use evidence to isolate the fault.

Can the Jump Box connect to TCP 80?

**YES**

Try a browser request. If the page fails, investigate the HTTP service/application rather than assuming a firewall block.

**NO**

On Staff PC, verify the service listens on port 80. Then inspect profile, inbound rule, remote IP scope, explicit blocks, and IP connectivity.

Does ping fail but TCP 80 succeed?

**Then ICMP Echo is likely blocked or otherwise unanswered, but the web service is reachable.** Ping and TCP test different protocols.

Additional checks: `ipconfig /all` for addressing, `Get-NetIPConfiguration` for interface and gateway, `route print` for routes, `Get-NetTCPConnection` for listeners, and `Test-NetConnection` for TCP testing. An incorrect IP, wrong subnet, stopped server, profile mismatch, or another firewall can produce similar symptoms.

CHAPTER 12 · EXTENDED STUDY NOTES

## NAT, port forwarding and DMZ

How the earlier wireless router lesson connects.

**NAT** translates addresses (and often ports) between private and external networks. **Port forwarding** directs an incoming connection at a router to a chosen internal host and service, for example WAN TCP 18080 → 192.168.50.10 TCP 8000. **Firewall policy** decides whether traffic is permitted. Translation is not itself the same thing as an authorization decision.

A **DMZ** is a separated network zone for services that need exposure to less-trusted networks; its purpose is to limit access from those services into the internal LAN. Consumer routers sometimes label a single exposed host “DMZ,” which is not equivalent to a properly segmented enterprise DMZ.

In this Windows lab, both VMs may be on the same Proxmox network, so a host-based Windows Firewall rule can affect traffic even without a router port-forwarding rule.

CHAPTER 13 · EXTENDED STUDY NOTES

## Least privilege and safe cleanup

Leave the classroom network in a known-good state.

Use narrowly scoped rules: the required direction, protocol, destination port, remote IP and profile. Do not disable Windows Firewall globally to make a test work. Avoid unnecessary RDP exposure and broad inbound rules.

When finished: stop Python with Ctrl+C in its own window; remove or disable the temporary NETW1027 rules; verify normal connectivity; and run `Stop-Transcript` on both VMs. Submit the two transcript text files with written answers in Brightspace.

Python's built-in `http.server` is for temporary lab demonstrations, not for production use or exposure to the public Internet. Nmap is used only against assigned lab machines.

CHAPTER 14 · EXTENDED STUDY NOTES

## Review questions and self-check

Try explaining each answer without reading the guide.

Why does an allow rule not guarantee a successful connection?

The server might not be listening, the wrong profile might be active, the remote IP might not match, another block rule might apply, or the network path might be broken.

Why is `RemoteAddress` important?

It restricts which source computers may use the rule. It is a least-privilege control, not a destination service port.

What does `nmap -Pn` do?

It skips the discovery stage and attempts the selected port scan; it does not prove that the host is reachable.

What is the difference between TCP 80 being closed and filtered?

Closed generally indicates a negative response from the host, while filtered indicates the scan cannot determine the port state because traffic is filtered or unanswered.

Can a PC be reachable by HTTP but not by ping?

Yes. ICMP Echo Requests may be blocked while TCP 80 is permitted.

Does the visual order of rules in Windows Firewall determine precedence?

No. Ordinary explicit block rules generally override conflicting allow rules; Windows does not expose a simple reorderable first-match ACL list.

Back to top ↑
