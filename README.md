<div align="center">

# R3DGRIZZLY | Cybersecurity Portfolio

**Offensive Security · Active Directory · Penetration Testing · Security Research**

*Understand the system. Investigate the weakness. Prove the impact.*

![Focus](https://img.shields.io/badge/Focus-Offensive%20Security-B91C1C?style=flat-square)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Identity%20Security-334155?style=flat-square)
![Environment](https://img.shields.io/badge/Environment-Authorized%20Labs-334155?style=flat-square)

[Lab Architecture](#home-cybersecurity-lab-architecture) · [Featured Work](#featured-work) · [Explore the Portfolio](#explore-the-portfolio) · [Technical Skills](#technical-skills) · [Education](#education--professional-development) · [Technical Index](#complete-technical-index)

</div>

---

## About Me

I am a Computer Science graduate with more than 20 years of hands-on experience with computers, operating systems, hardware troubleshooting and web development. I am now focused on building practical expertise in **offensive cybersecurity**, with a particular interest in internal network penetration testing, Active Directory and Linux systems.

My background includes PHP, Ruby and content management systems such as Joomla, Drupal and WordPress. Today, I work primarily in controlled Windows and Linux lab environments, investigating how networks, authentication, permissions and applications behave under security testing.

This portfolio documents my technical work through reproducible experiments, command-line investigations, screenshots, protocol analysis and structured reporting. It represents independent laboratory practice rather than commercial penetration-testing engagements.

> My objective is not simply to reproduce an exploit, but to understand its prerequisites, verify its actual impact and explain the evidence behind the result.

---

## Home Cybersecurity Lab Architecture

My hands-on security work is supported by a multi-network home laboratory built with **Oracle VirtualBox**, combining Linux systems, deliberately vulnerable hosts and a Windows Active Directory domain. The environment enables controlled security testing, protocol analysis and repeatable investigations across distinct network segments.

![Home Cybersecurity Lab — Complete Architecture](./Home-Security-Lab.webp)

*Lab topology: virtual machines, network segments, network-adapter assignments and example IP addressing.*

| Network | Address range | Purpose |
| :--- | :--- | :--- |
| **OldLab-NAT** | `10.10.10.0/24` | Kali Linux, Ubuntu Server and Fedora for Linux administration and general testing. |
| **PentestNet** | `172.30.1.0/24` | Internal penetration-testing network with Metasploitable 2 and Metasploitable 3 (Windows). |
| **HiddenNet** | `10.11.12.0/24` | Separate internal segment containing Metasploitable 3 (Linux), with a dual-homed Windows lab host connecting to both internal segments. |
| **RedTeamLab** | `192.168.42.0/24` | Windows Server 2019 domain controller (AD DS and DNS) and Windows 10 domain-joined clients, Alice-PC and Bob-PC. |

### Lab Engineering & Security Research

- Multi-network virtualization with NAT and VirtualBox internal networking.
- Windows domain infrastructure, Linux systems and deliberately vulnerable training hosts.
- Network segmentation, multi-interface systems and controlled internal-network security scenarios.
- Domain authentication and directory-service investigations involving DNS, LDAP, Kerberos, SMB and RPC.
- Packet analysis, system troubleshooting, snapshot-based recovery and reproducible evidence collection.

The diagram represents the lab architecture and its planned network-adapter configuration. Reachability between segments depends on active interfaces and host forwarding configuration; network separation alone is not proof of complete isolation. Offensive testing is restricted to owned or explicitly authorized lab systems.

---

## Featured Work

A selection of investigations and infrastructure projects that demonstrate complementary technical skills. Start here for a concise overview of my hands-on work.

| Investigation | Technical focus | Demonstrated result |
| :--- | :--- | :--- |
| **[Active Directory & Kerberos](#active-directory--internal-red-team)** | LDAP, DNS, RPC, SMB, SPNs, Kerberos | Recovered a weak lab service-account credential and validated associated permissions and administrative access. |
| **[Incident 20 — NFS Misconfiguration](./Network-Pentesting/Cybersecurity-Incident-Lab/Incident20-NFS-Misconfiguration/)** | NFS exports, Linux permissions, `no_root_squash` | Verified protected-file access and root-owned file creation in a controlled remote filesystem. |
| **[Incident 21 — MySQL Unauthenticated Root Access](./Network-Pentesting/Cybersecurity-Incident-Lab/Incident-21-MySQL-Unauthenticated-Root-Access/)** | Database authentication, global grants, packet analysis | Validated passwordless database administration and server-side file disclosure. |
| **[OWASP Juice Shop — SQL Injection](./Network-Pentesting/Web-Application-Pentesting/OWASP-Juice-Shop/OWASP-Juice-Shop-SQL-Injection-to-Admin-Access/)** | HTTP, SQL injection, authentication | Documented a vulnerable authentication workflow and administrative access in a training application. |
| **[Cisco Network Infrastructure](./Network-Infrastructure/)** | Switching, IPv4, static routing, VLANs, inter-VLAN routing | Built and validated increasingly complex network topologies using Cisco Packet Tracer. |
| **[Independent Security Research](./Security-Research/)** | AI security, PDF prompt injection, image steganography | Investigated file and model behavior while documenting observations and limitations. |

*Database root access does not imply operating-system root access; privileged filesystem access does not imply an interactive shell. Findings are described according to the evidence available in each lab.*

---

## Explore the Portfolio

<table>
<tr>
<td width="50%" valign="top">
<h3>01 · Active Directory & Internal Red Team</h3>
Windows identity, domain enumeration, LDAP, Kerberos, SMB, RPC and privilege validation.<br><br>
<a href="#active-directory--internal-red-team"><strong>Explore technical coverage →</strong></a>
</td>
<td width="50%" valign="top">
<h3>02 · Network Penetration Testing</h3>
Host discovery, service enumeration, Linux exploitation, credentials and impact validation.<br><br>
<a href="./Network-Pentesting/"><strong>Explore investigations →</strong></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>03 · Web Application Security</h3>
HTTP, Burp Suite, authentication, SQL injection, JWT and access-control testing.<br><br>
<a href="./Network-Pentesting/Web-Application-Pentesting/"><strong>Explore web projects →</strong></a> · <a href="./PortSwigger/">PortSwigger</a>
</td>
<td width="50%" valign="top">
<h3>04 · Network Infrastructure</h3>
Cisco Packet Tracer, Ethernet, addressing, routing, VLAN segmentation and troubleshooting.<br><br>
<a href="./Network-Infrastructure/"><strong>Explore network labs →</strong></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>05 · Linux, Scripting & Tooling</h3>
Terminal workflows, system administration, permissions, Bash, Python and networking utilities.<br><br>
<a href="./Linux%20Terminal%20X%20Beginners/"><strong>Explore Linux →</strong></a> · <a href="./MiniConnect/">MiniConnect</a>
</td>
<td width="50%" valign="top">
<h3>06 · Security Research</h3>
Independent experiments involving AI security, file analysis and steganography.<br><br>
<a href="./Security-Research/"><strong>Explore research →</strong></a>
</td>
</tr>
</table>

---

## Active Directory & Internal Red Team

**Primary area of ongoing development**

My Windows domain laboratory is designed to connect the mechanics of enterprise authentication with practical, authorized security testing. Rather than treating LDAP, Kerberos, SMB and RPC as isolated tools, I investigate how the underlying services interact and how account permissions influence the resulting attack surface.

| Technical area | Practical coverage |
| :--- | :--- |
| **Directory services** | AD DS, domain controllers, users, groups, OUs, SIDs, RIDs, LDAP queries and SPNs |
| **Domain discovery** | DNS SRV records, domain membership, service discovery and RPC enumeration |
| **Authentication** | Kerberos TGT/TGS exchanges, ticket caches, NTLM and packet interpretation |
| **Authorization** | SMB shares, administrative access, group membership and permission validation |
| **Offensive validation** | Kerberoasting, offline credential testing, authenticated remote execution and scoped replication-permission testing |

**Lab environment:** Kali Linux, Windows Server domain controller, Windows domain clients and isolated virtual networks.

[Browse network penetration-testing investigations](./Network-Pentesting/) · [Return to featured work](#featured-work)

---

## Technical Skills

| Domain | Technologies and tools used |
| :--- | :--- |
| **Operating systems** | Kali Linux, Linux CLI, Windows, Windows Server, Bash, Windows command line |
| **Reconnaissance & enumeration** | Nmap, NSE, DNS tools, `ldapsearch`, `rpcclient`, `smbclient`, SearchSploit, NetExec, Impacket |
| **Identity & authentication** | Active Directory, LDAP, Kerberos, NTLM, SMB, RPC, SPNs |
| **Network analysis** | Wireshark, TCP/IP, ARP, ICMP, DNS, TCP handshakes and application-protocol inspection |
| **Web security** | Burp Suite, PortSwigger Web Security Academy, OWASP Juice Shop, VulnShop, HTTP, SQL, JWT |
| **Credential analysis** | Hashcat, John the Ripper, Name-That-Hash, hash-format verification |
| **Network infrastructure** | Cisco Packet Tracer, Cisco IOS, IPv4/CIDR, static routes, VLANs and 802.1Q trunks |
| **Programming & automation** | Python, Bash, PHP, Ruby, command-output processing and repeatable lab utilities |
| **Virtualization & reporting** | VirtualBox, Git, GitHub, Markdown, screenshots, network diagrams and evidence-based reports |

*These technologies reflect hands-on practice and prior development experience, not a claim of expert-level mastery in every listed tool.*

---

## Methodology

```mermaid
flowchart TD
    A[Scope and environment] --> B[Reconnaissance and enumeration]
    B --> C[Technical hypothesis]
    C --> D[Controlled security test]
    D --> E[Validate result and impact]
    E --> F[Capture and review evidence]
    F --> G[Cleanup and technical reporting]
```

My reports aim to establish the environment, prerequisites, actions performed, observed results and limitations. Where appropriate, they include remediation recommendations and cleanup verification.

A successful command is not automatically a successful security finding. I cross-check results using independent observations, protocol captures, account permissions or reproducible tests before drawing conclusions.

---

## Education & Professional Development

**Bachelor's Degree in Computer Science — Italy**

### Cisco Networking Academy / NDG — Current Training

| Course | Status |
| :--- | :--- |
| NDG Linux Essentials | In progress — nearing completion |
| Ethical Hacker | Current training plan |
| Networking Basics | Current training plan |
| Introduction to Cybersecurity | Current training plan |
| The Cybersecurity Landscape | Current training plan |

Course-completion credentials will be added when earned and verified. Course participation is not presented as an independently earned professional certification.

---

## Complete Technical Index

Expand any section for a more detailed overview. This index complements the existing project folders without requiring a repository restructure.

<details>
<summary><strong>01 — Network Infrastructure & Cisco Packet Tracer</strong></summary>

| Lab | Focus |
| :--- | :--- |
| LAB001 | Basic LAN, ARP, ICMP and Ethernet switching |
| LAB002 | IPv4 addressing and subnet communication |
| LAB003 | Routing between two networks |
| LAB004 | Two routers, /30 transit network and static routing |
| LAB005 | VLAN segmentation and network isolation |
| LAB006 | Inter-VLAN routing using router-on-a-stick |

Topics: MAC addressing, Ethernet frames, CIDR, gateways, directly connected routes, access ports, broadcast domains, trunks and topology verification.

[Browse Network Infrastructure](./Network-Infrastructure/)

</details>

<details>
<summary><strong>02 — Active Directory, Kerberos & Windows Network Services</strong></summary>

- Domain structure, domain membership, users, groups, OUs and identity identifiers.
- DNS service discovery, LDAP and RPC enumeration, SPN discovery and group membership.
- Kerberos AS/TGS exchanges, TGTs, service tickets, ticket caches and NTLM comparison.
- SMB negotiation, session setup, share enumeration and administrative share validation.
- Controlled Kerberoasting, offline credential testing, permission checks and scoped DCSync experiments.
- Wireshark protocol correlation, native Windows CLI and Linux-based assessment tools.

[Read the Active Directory overview](#active-directory--internal-red-team)

</details>

<details>
<summary><strong>03 — Network Penetration Testing & Linux Services</strong></summary>

- Host discovery, TCP scans, version detection, NSE and service mapping.
- FTP, SSH, Telnet, DNS, SMB, NFS, MySQL and exposed web services.
- DistCC and Samba execution investigations; Linux identity and SUID permission checks.
- Credential testing, controlled exploitation, post-exploitation verification and cleanup.
- Incident 20: NFS root export and privileged filesystem access.
- Incident 21: MySQL passwordless administrative access, database grants and file disclosure.
- Metasploitable 2 and isolated virtual-lab environments.

[Browse Network Penetration Testing](./Network-Pentesting/)

</details>

<details>
<summary><strong>04 — Web Application & API Security</strong></summary>

- HTTP requests and responses, headers, cookies, sessions and proxy-based testing.
- SQL injection, authentication bypass, broken access control and IDOR.
- JWT structure, signature verification and algorithm handling.
- Path traversal, file-upload behavior, command injection and input validation.
- API authorization and response interpretation.
- PortSwigger Web Security Academy, OWASP Juice Shop and VulnShop investigations.

[Browse web projects](./Network-Pentesting/Web-Application-Pentesting/) · [PortSwigger labs](./PortSwigger/)

</details>

<details>
<summary><strong>05 — Independent Security Research</strong></summary>

**PDF Prompt Injection:** prepared clean and modified PDF inputs, inspected extracted text and evaluated local AI model behavior. The recorded experiment did not establish a successful bypass or guaranteed evaluator manipulation.

**Image Steganography:** investigated metadata, file structure and least-significant-bit extraction using ExifTool, Binwalk, Steghide and Python/Pillow. Findings distinguish recovered evidence from suspicious but unconfirmed artifacts.

[Browse Security Research](./Security-Research/)

</details>

<details>
<summary><strong>06 — Linux, Python, Virtualization & Technical Tooling</strong></summary>

- Linux filesystem, permissions, ownership, SUID, processes and services.
- Bash pipelines, redirection, text processing, `grep`, `awk`, `find` and command-output capture.
- Python utilities, parsing, automation experiments and Bash workflows.
- VirtualBox lab engineering, isolated networking and technical troubleshooting.
- Documentation, topology diagrams, packet captures and reproducible investigations.

[Browse Linux terminal material](./Linux%20Terminal%20X%20Beginners/) · [MiniConnect](./MiniConnect/)

</details>

---

## Current Direction

I am continuing to develop deeper expertise in internal network penetration testing and Windows Active Directory, with particular emphasis on LDAP, Kerberos, authentication and authorization relationships, Linux service security, web application testing and automation.

My priorities are independent problem-solving, reliable technical validation, stronger scripting skills and professional reporting. I use AI-assisted workflows as a supporting tool, while keeping technical verification and responsibility for the findings at the center of the process.

I am interested in opportunities in penetration testing, offensive security and Red Team-oriented work.

---

<div align="center">

**R3DGRIZZLY · Continuous Learning. Practical Research. Verified Evidence.**

[GitHub Profile](https://github.com/frankie79der) · [Back to top](#r3dgrizzly--cybersecurity-portfolio)

</div>

<sub><strong>Scope and ethics:</strong> All offensive demonstrations are intended for isolated or explicitly authorized environments. This repository documents independent technical practice, not commercial engagement history. Findings and credentials are limited to the evidence and scope of the associated laboratory work.</sub>
