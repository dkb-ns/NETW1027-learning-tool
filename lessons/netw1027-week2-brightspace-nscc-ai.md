# NETW 1027 Week 2 - Introduction to Networking and Security

*Sanitized text conversion of course material. All network examples are illustrative; use instructor-assigned settings only. RFC 5737 documentation addresses are not live Internet targets. Original images and interactive behavior are not included.*

nscctraining campus

Powered by AI • instructor reviewed

NETW 1027 • Week 2

# Introduction to Networking and Security

Remote class: course orientation, what networks are, and how IT support people start troubleshooting connectivity.

Powered by AI • instructor reviewed

## Start Here

This week begins our networking course. We are not trying to memorize every networking term on day one. We are building a practical way to think about network-connected devices and connectivity problems.

Big idea: when a user says, “The Internet is down,” an IT support person has to turn that vague complaint into specific tests.

**Before class:** open this page, keep Teams chat available, and be ready to answer short questions during the lesson.

## AI Disclosure

**Powered by AI • instructor reviewed.** Some course materials, examples, summaries, activities and slide drafts may be created or improved with AI support.

AI is being used transparently as a teaching and learning support. Students are still responsible for understanding, checking and explaining their own work.

## Learning Goals for This Week

By the end of this week, you should be able to:

- Explain what a network is in plain language.
- Identify common network components: client, NIC, switch, router/default gateway, wireless access point, DHCP and DNS.
- Describe the difference between a LAN and a WAN.
- Explain why networking matters in IT support roles.
- Use basic Windows commands as a first look at network settings: `ipconfig` and `ping`.
- Begin thinking about troubleshooting as a process, not guessing.

This week mostly supports course outcome 1: investigating elements of local area networks to support client connectivity.

## How This Course Will Work

| Part of the course | How we will use it |
| --- | --- |
| **Brightspace** | Course hub. Weekly pages, resources, activities, labs, quizzes, due dates and review material. |
| **Remote class** | Short explanations, live demos, chat questions, polls, drawing, troubleshooting scenarios and review. |
| **In-person class** | Hands-on work with devices, cables, switches, PCs, wireless, commands and troubleshooting. |
| **Cisco / online resources** | Useful references only. We will not follow a Cisco textbook chapter-by-chapter if it does not match our course outcomes. |

## Course Assessment Reminder

| Assessment Type | Weight |
| --- | --- |
| Hands-on Labs / Practical Assignments | 40% |
| SOHO Network Project | 20% |
| Midterm | 20% |
| Final Exam | 20% |

Practical work matters. This course is built around doing, explaining, building and troubleshooting.

## Monday Remote Class Plan

| Approx. Time | Activity | Student Action |
| --- | --- | --- |
| 9:30–10:00 | Course orientation: outcomes, marks, Brightspace, expectations | Ask questions in Teams chat |
| 10:00–10:30 | What is a network? Device → Wi-Fi/switch → router → Internet → service | Answer chat prompts |
| 10:30–10:50 | Support mindset: what does “the Internet is down” really mean? | Suggest first troubleshooting questions |
| 10:50–11:00 | Break | Return on time |
| 11:00–11:30 | Common components: client, NIC, switch, router, DHCP, DNS | Match terms to real examples |
| 11:30–11:50 | LAN vs WAN and basic network diagrams | Sketch a simple home or classroom network |
| 11:50–12:00 | Break | Return on time |
| 12:00–12:25 | OSI/TCP-IP as a troubleshooting map, not a memory test | Watch the short OSI animation and identify the big idea |
| 12:25–12:50 | Live demo: `ipconfig` and `ping` | Privately identify your IPv4, gateway and DNS |
| 12:50–1:00 | Exit ticket and recap | Submit answers before leaving |

## Concept: A Network Is a Communication Path

Your device

Wi-Fi AP / Switch

Router / Gateway

Internet / ISP

Server / Cloud App

When something fails, we do not guess. We check the path one step at a time.

Computer Networking Explained | Cisco CCNA 200-301

Chat prompt: If only one laptop cannot connect but everyone else can, where might the problem be?

## Activity 1: “The Internet Is Down”

A user reports: **“The Internet is down.”**

Before touching the keyboard, list three questions you would ask.

1. Is the problem affecting one device or multiple devices?
2. Is the device using Wi-Fi, Ethernet or cellular?
3. Can the device connect to the local network?
4. Can it reach the router/default gateway?
5. Can it reach websites by IP address but not by name?

**Submit:** One short troubleshooting plan in chat or as directed by your instructor.

## Quick Reference: First Commands

| Command | Why we use it |
| --- | --- |
| `ipconfig /all` | Shows your IP address, subnet mask, default gateway and DNS settings. |
| `ping 127.0.0.1` | Checks whether your local TCP/IP stack responds. |
| `ping <default gateway>` | Checks whether your device can reach the router on the local network. |
| `ping 8.8.8.8` | Checks whether your device can reach an outside IP address. |
| `ping google.ca` | Checks both outside reachability and name resolution. |

Do not post your private network details publicly in chat unless your instructor asks for a safe example.

## Short Video

Instructor will play a short OSI model animation during class.

For today, focus on the big idea: data is prepared, addressed, packaged and carried across the network. We will return to OSI and TCP/IP models in more detail next week.

## Tuesday In-Person Preview

In the next class, we will connect today’s diagram to real equipment.

- Identify Ethernet ports, NICs, switches, patch cables and link lights.
- Trace a simple connection from a client device toward the network.
- Run `ipconfig` and `ping` on a real machine.
- Draw a simple network diagram based on what you can observe.

## Exit Ticket

Answer these before you leave today:

1. What is one thing you learned today?
2. What is one networking word that still feels unclear?
3. In one sentence, what does a default gateway do?
4. What should Tuesday’s hands-on class help you understand?

## AI Use in This Course

You may use AI tools to help explain concepts, brainstorm, study, summarize notes or ask practice questions. You may not submit AI-generated work as if it is entirely your own understanding.

When in doubt, ask. The goal is to use AI as a learning support, not as a shortcut around learning.

NETW 1027 • Powered by AI • instructor reviewed
