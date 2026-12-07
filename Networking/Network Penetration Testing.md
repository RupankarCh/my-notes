# M1
**NPT**-authorized security testing process that **simulates real-world cyberattacks to identify vulnerabilities** and security weaknesses in a computer network.

**Host-Only networking** is a virtual network configuration that creates an isolated network between the host computer and virtual machines.
| Feature | NAT | Bridged | Host-Only |
|---|---|---|---|
| Network access | External network through host | Direct physical network | Isolated virtual network |
| Internet access | Yes | Yes | Normally no |
| Physical LAN access | Limited inbound access | Direct access | No direct access |
| Security | Moderate | Lower isolation | High isolation |
| Main purpose | Internet access | Network connectivity | Security testing |

Aggressive scanning (-A) performs multiple types of information gathering in one scan.
Functions:
- Operating System Detection.
- Service Version Detection.
- Default NSE Script Scanning.
- Traceroute Information.

TCP Connect Scan (-sT, Does not require raw-packet privileges) If Connection fails:
- Closed port replies with RST
- If no reply arrives before the timeout, Nmap marks the port filtered

**Simple Network Management Protocol (SNMP)** is an application-layer protocol used to **monitor and manage network devices** such as routers, switches, servers and printers.
| Feature | SNMPv1 | SNMPv2c | SNMPv3 |
|---|---|---|---|
| Authentication | Community string | Community string | User-based |
| Encryption | No | No | Yes |
| Integrity | No cryptographic protection | No cryptographic protection | Yes |
| Security | Low | Low | High |
| Performance | Basic | Improved | Improved |
| Access Control | Limited | Limited | Advanced |

Securing Corporate SNMP Deployments:
- SNMPv3 authPriv: authentication and encryption
- ACLs: Allow requests only from trusted IP addresses
- Management VLAN: Separate SNMP traffic from normal user traffic
- Enable Logging and Monitoring
- Disable SNMP on devices that do not require monitoring

---
# M2

Brute Force Tools:
| Tool | Main Purpose |
|---|---|
| Hydra | Online password testing |
| Medusa | Parallel login testing |
| Ncrack | Network authentication testing |
| Metasploit | Exploitation and security testing framework |

Prevention of SSH Brute-Force Attacks:
- Key-Based Authentication
- Multi-Factor Authentication (MFA)
- Fail2Ban
- Firewall Restrictions
- VPN Access
- Continuous Monitoring

Windows 7 Exploitation Workflow Using Reverse HTTP Payload:
Main Tools:
1. msfvenom: Used to generate custom penetration-testing payloads.
2. Metasploit Framework: Used to configure listeners and manage testing sessions.
Workflow:
1. Identify the Target
2. Understand Payload Configuration(Payload Type, LHOST, LPORT)
3. Payload Generation
4. Configure Metasploit(Start msfconsole, Select the multi/handler module, Configure the matching payload type, Set the listener address and port)
5. Establish the Testing Session

| Feature | Reverse TCP | Reverse HTTPS |
|---|---|---|
| Protocol | TCP | HTTPS |
| Encryption | Not provided by default | SSL/TLS |
| Common Port | 4444 | 443 |
| Traffic Inspection | Easier | More difficult |
| Communication | Direct TCP | HTTPS-based |
| Firewall Filtering | Depends on rules | May use permitted HTTPS traffic |

Security Risks of Improperly Exposed Ports:
- Unauthorized Access
- Brute-Force Attacks
- Vulnerability Exploitation
- Data Theft
- Denial-of-Service Attacks


