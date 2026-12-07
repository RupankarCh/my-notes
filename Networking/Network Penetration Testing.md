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



