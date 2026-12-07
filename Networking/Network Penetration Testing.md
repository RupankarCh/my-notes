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






