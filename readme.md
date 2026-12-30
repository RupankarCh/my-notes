# [RHCSA](https://github.com/RupankarCh/my-notes/tree/main/Linux/RHCSA)


# Terms
- Data Warehouse: a centralized data management **system designed to collect, integrate, store, and analyze large volumes of current and historical data from multiple sources**.
- Hadoop: Open source technology they allow **multiple servers that work in a cluster to analyze the data together**.
- Backup: A snapshot of the data you restore when something breaks
- **Privilege Escalation act of moving from a lower-permission account to a higher-permission one** by abusing a flaw or a leftover misconfiguration.
- CGNAT allows an ISP to let many customers share a limited number of public IPv4 addresses by performing NAT inside the ISP's network.Hundreds or thousands of customers can potentially share the same public IPv4 address, differentiated by TCP/UDP port numbers.
- Forward Proxy: Protects the client while making the request, it hides who is making the request.
- Reverse Proxy: A reverse proxy is a server that sits in front of your backend servers and receives requests from users on their behalf. It Protects the server it hides where the request is going.
- CDN: Network of Distributed servers, that delivers content to the user from the location closest to them.
- Cache: Stores frequently accessed data to reduce latency and application load.
- Load Balancer: Decides which server will handle your request.
- API Gateway: Checks if you are allowed to make a request and then route it to the right services.
- Monolith: Packages all the functionality user/notification in one application
- Microservices: Split these services into independent services, no single source of failure.
- DNS: Let's you find public services on the internet by name
- Service Discovery: Finds dynamic services talking to each other within a distributed system.
- Serverless: runs your services when triggers and stops after execution
- Bandwidth: Maximum capacity of data that can be transferred over a network.
- Throughput: Actual amount of data that's successfully transferred.
- Rate Limiting: Blocks the request above a defined threshold to protect your system.
- Throttling: Slows the request to manage them without blocking them completely.
- Synchronous Communication: Requires the sender and the receiver to be available at the same time.
- Asynchronous Communication: A sender fires a request and the receiver processes the request whenever its ready.
- Replication: Keeps a live copy of data to serve traffic instantly.
- API Gateway: A service that acts as a single entry point between clients and backend APIs, handling routing, authentication, rate limiting, etc.
- API endpoint: A specific URL/address where a client can access a particular API resource or operation.
- A DMZ (demilitarized zone): A subnetwork that acts as a secure buffer between a private internal network and untrusted external networks like the internet.
- FLSM (**Fixed Length Subnet Mask**): Subnetting method where **all subnets use the same subnet mask and have equal size**.
- VLSM (**Variable Length Subnet Mask**): Subnetting method where **subnets use different subnet masks to create subnets of varying sizes**.
- Automatic Private IP Addressing (APIPA): A networking feature that **automatically assigns an IP address (range 169.254.0.1 - 169.254.255.254) to a device when it cannot connect to a DHCP server.** It acts as a failover to enable **local network communication** when automatic address assignment fails. Useful for temporary or emergency connectivity.
- - Upstream/Uplink: **Data traveling from you → toward the internet/server**. Example: uploading a photo, sending a message, or making a video call.
- Downstream/Downlink: **Data traveling from the internet/server → to you**. Example: downloading a movie or receiving a webpage.
- WAN = the network your router connects to
- LAN = the network your router provides to your devices
- Servers: Programs that supply requested data; the central information hub. (Clients are programs that ask servers for things).
- Web Server: A mix of hardware and software (like Apache or NGINX) that keeps web apps running and serves web pages via HTTP requests.
- Database Server: A program specifically designed to offer and manage databases.
- Email Server: Software that handles sending, receiving, and storing emails using protocols like SMTP, IMAP, and POP3.
- Linux Server: A computer running a Linux OS (often rented via AWS, Digital Cloud, etc.) primarily used to host server software.
- Session: A single, continuous series of interactions between a user and a server.
- Sockets: An OS feature that allows different programs or servers to connect and communicate.
- Name Server (NS) / DNS: Translates human-readable domain names into numerical IP addresses.
- SPF (Sender Policy Framework): A DNS record specifying which mail servers are allowed to send emails for your domain.
- TXT Records: DNS records used to store text for security, authentication, and verification.
- CNAME Record: A DNS alias record that maps one domain name to point to another.
- SOA (Start of Authority) Record: A DNS record containing admin settings and key zone info for a domain.
- Root Domain & TLD: The root domain is a website's main name, and the TLD (Top-Level Domain) is the suffix extension (like .com or .org).
- OSI Model: A 7-layer conceptual framework standardizing network communication.
- Network Topologies: The physical/logical layout of network devices (star, bus, ring, mesh).
- Common Protocols & Ports: Standard rules (HTTP, TCP, etc.) and communication endpoints (Port 80 for HTTP, 443 for HTTPS).
- IPv4 & IPv6: Internet addressing schemes (32-bit vs. 128-bit addresses).
- Subnetting: Dividing a network into smaller sub-networks for better performance and security.
- Onion Routing & Tor Project: Multi-layered encryption routing data through random volunteer nodes for anonymity.
- Container: runs your application continuously on an infrastructure you manage.
- Vertical Scaling: Upgrading the resources, the process of increasing the capacity of an existing resource, such as a virtual machine (VM) or , by adding more power to it.
- Horizontal Scaling: the process of adding more machines or instances to your infrastructure to handle increased traffic or workloads.
- A role is an identity with its own permissions, but no password or login of its own. Instead, its trust policy lists exactly who is allowed to "become" it, a user, another role, or an AWS service. That's the key difference from a user, a role always has to be handed to you by something that trusts you.
- Switch Role (the console version of sts:AssumeRole) temporarily swaps your active permissions for a role's, without logging out. Everything you do next happens as the role instead, until you switch back or the session expires.
- AWS Lambda runs a small piece of code on demand, without you managing a server. The console's Test form lets you run that code directly, feeding it whatever input you want and watching what it returns.
- **Beacon** is a stealthy background **program** on a compromised device that checks in with an attacker's control server on a schedule, runs any waiting commands, sends back the results, and goes quiet again.
- **Port knocking** is a **firewall technique** where a specific sequence of connection attempts to closed ports triggers a firewall rule that temporarily opens a new port. The firewall daemon watches silently for the pattern. When it sees the right ports hit in the right order, it opens the gated port for your IP address only.
- Kernel: The core program of an operating system that acts as the bridge between software applications and physical hardware, managing resources and enforcing access control.
- Shell: Command line interpreter that interprets the command line input and instructs the operating system to perform any necessary tasks and commands.
- Distribution: Collection of software making up a Linux-based OS.
- Boot loader: Program that boots the operating system. e.g., GRUB, ISOLINUX.
- Service: Program that runs as a background process.
- Filesystem: Method for storing and organizing files.
- X Window System: provides standard toolkit and protocol to build GUI on nearly all Linux systems.
- Desktop Environment: Graphical user interface on top of the operating system. e.g., GNOME, KDE, Xfce and Fluxbox.
- Boot Process: Procedure for initializing the system.

# OSI Layer:
<img width="874" height="648" alt="634636396-ca8d53d4-467a-44a6-a170-b32353a43c80" src="https://github.com/user-attachments/assets/7f074668-c351-4585-951c-7502b9fa0b4d" />

| Layer | OSI Layer | Main Function | Common Protocols / Technologies | Associated Attacks |
|---|---|---|---|---|
| **7** | Application | Provides network services to users and applications. | HTTP, HTTPS, FTP, DNS, SMTP, SSH | SQL Injection, XSS, CSRF, DNS Spoofing, Phishing, HTTP Flood |
| **6** | Presentation | Data translation, encryption, compression and formatting. | SSL/TLS, JPEG, PNG, ASCII, MPEG | SSL Stripping, TLS Downgrade, Encryption Attacks, Data Manipulation |
| **5** | Session | Establishes, manages and terminates communication sessions. | NetBIOS, RPC, SIP, PPTP | Session Hijacking, Session Fixation, Replay Attacks |
| **4** | Transport | Provides end-to-end communication and data delivery. | TCP, UDP | SYN Flood, UDP Flood, TCP Reset Attack, Port Scanning |
| **3** | Network | Handles logical addressing and routing between networks. | IPv4, IPv6, ICMP, IPsec | IP Spoofing, ICMP Flood, Smurf Attack, Route Poisoning |
| **2** | Data Link | Handles MAC addressing and communication within a local network. | Ethernet, ARP, PPP, VLAN, Wi-Fi | ARP Spoofing, MAC Flooding, VLAN Hopping, DHCP Starvation |
| **1** | Physical | Transmits raw bits through physical media. | Cables, Hubs, Repeaters, Fiber Optics | Cable Tapping, Wiretapping, Physical Tampering, Signal Jamming |

# IPv4 Addresses:
- **32bit** long
- **Dotted Decimal Format**, consists of four octets (8 bits each, 4 octets)
- Classes **Total addresses -1 network address, -1 broadcast address, 1 Gateway address.**  IP Addresses are divided into classes to determine the size of the network.
  - Class A IP Address can produce **16 Million Hosts**, It gives us 126 networks and highest host/network
  - Class B IP Address can produce **65,534 Hosts**.
  - Class C IP Address can produce **254 Hosts** It gives us the most network and smaller hosts per network.
-  **Subnet Mask helps identify which portion of IPv4 is Network and Host**. e.g., Class C Default Subnet Mask: 255.255.255.0
  - **Network Portion**: Identifies the specific **network to which the device is connected. The number of bits used for the network portion depends on the subnet mask.**
  - **Host Portion**: Identifies the specific **device (or host) within that network**. The remaining bits after the network portion make up the host portion. 
- Special IPv4 Addresses 
  - **Loopback Address: 127.0.0.1, used for testing and troubleshooting on the local machine**.
  - **Broadcast Address**: An address used to **send data to all possible destinations within a network** (e.g., 192.168.1.255).
  - **Private Addresses**: Used for **local communications within a private network** and not routable on the internet.
  - **Unicast IP Address**: **A single sender and a single recipient**. Each unicast address uniquely identifies a device on the network. Usage: Commonly used for typical network communication, such as between a **client and a server**.
  - **Broadcast IP Address**: Sends data from **one sender to all possible recipients within the network segment**. Usage: **ARP requests or DHCP discovery messages**.
  - **Multicast IP Address**: **One sender to multiple specified recipients**. Example: 224.0.0.0 to 239.255.255.255 are reserved for multicast addresses in IPv4. Usage: Commonly used in **streaming media, online gaming**, and applications where data needs to be delivered to multiple devices simultaneously. 
- CIDR(**Classless Inter Domain Routing**): It means **taking a class of IP and dividing it**. So thats how a class less network it made. e.g., Class C Default CIDR Value: The CIDR notation = /24

 <img width="554" height="289" alt="image" src="https://github.com/user-attachments/assets/14c4be89-6a9c-493b-a864-1a07eed0fe14" />



## Must Remember Chart
| IPv4 Class  | First Octet Range | IP Address Range              | Default Subnet Mask | CIDR    | Private IP Range                                   | Typical Use                 |
| ----------- | ----------------: | ----------------------------- | ------------------- | ------- | -------------------------------------------------- | --------------------------- |
| **Class A** |           `1–126` | `1.0.0.0 – 126.255.255.255`   | `255.0.0.0`         | `/8`    | `10.0.0.0 – 10.255.255.255` (`10.0.0.0/8`)         | **Large networks**          |
| **Class B** |         `128–191` | `128.0.0.0 – 191.255.255.255` | `255.255.0.0`       | `/16`   | `172.16.0.0 – 172.31.255.255` (`172.16.0.0/12`)    | **Medium-sized networks**   |
| **Class C** |         `192–223` | `192.0.0.0 – 223.255.255.255` | `255.255.255.0`     | `/24`   | `192.168.0.0 – 192.168.255.255` (`192.168.0.0/16`) | **Small networks**          |
| **Class D** |         `224–239` | `224.0.0.0 – 239.255.255.255` | **N/A**             | **N/A** | **None**                                           | **Multicast**               |
| **Class E** |         `240–255` | `240.0.0.0 – 255.255.255.255` | **N/A**             | **N/A** | **None**                                           | **Experimental / Reserved** |


# Subnetting:
Subnetting in seconds https://cidr.xyz/

Subnetting a /24:
**Original Network**: 192.168.1.0/24
**Network bits** = 24, Host bits = 8
**Hosts per network** = 2⁸ – 2 = 254 (minus 2 for network & broadcast)
So we have Only 1 network.

Subnet into /26:
Now **Network bits** = 26, Host bits = 6
**Hosts per subnet** = 2⁶ – 2 = 62
**Number of subnets** created = 2^(26-24) = 4 networks
So now instead of 1 network with 254 hosts You have:
**4 networks with 62 hosts each**

# Ports
**When data arrives over a network, the IP address identifies the computer, while the port number identifies the application/service that should receive the data.** Usable ports **1 to 65,535**.
1. Well-known ports: 0–1023 

These **ports are traditionally assigned to common, fundamental network services**.

|  Port | Protocol/Service | Purpose                 |
| ----: | ---------------- | ----------------------- |
| 20/21 | FTP              | File transfer           |
|    22 | SSH,SFTP         | Secure remote login, Secure File Transfer Protocol(Transfer files using SSH) |
|    23 | Telnet           | Remote login (insecure) |
|    25 | SMTP             | Sending email           |
|    53(TCP+UDP) | DNS              | Domain-name resolution  |
|    80 | HTTP             | Web traffic             |
|   110 | POP3             | Receiving email         |
|   143 | IMAP             | Receiving email         |
|   443 | HTTPS            | Secure web traffic      |
|  3389 | RDP (Remote Desktop Protocol) | log into a Windows instance   |

DNS uses both TCP and UDP on port 53:
- UDP 53 → normally used for **regular DNS queries because it's fast and has low overhead**.
- TCP 53 → used **when the response is too large for the UDP exchange, for zone transfers, and in other situations requiring TCP**.

---

2. Registered ports: 1024–49151

These ports are commonly **used by particular applications or vendors**. They can be **registered with IANA**, but unlike well-known ports, they aren't reserved only for fundamental system services.

Examples include:

| Port | Common use                              |
| ---: | --------------------------------------- |
| 1433 | Microsoft SQL Server                    |
| 3306 | MySQL                                   |
| 3389 | Remote Desktop Protocol (RDP)           |
| 5432 | PostgreSQL                              |
| 8080 | Common alternative HTTP/web server port |

---

3. Ephemeral ports: 49152–65535

These are temporary ports typically used by a computer when it **initiates an outgoing connection**.

For example, suppose you open:

```text
https://example.com
```

Your computer might create a connection like:

```text
Your computer                    Web server
192.168.1.10:52341  ---------->  93.184.216.34:443
       ↑                                  ↑
 ephemeral port                      HTTPS port
```

Here:

* `192.168.1.10` → your computer's IP address
* `52341` → temporary/ephemeral source port
* `93.184.216.34` → web server's IP
* `443` → destination HTTPS port

The operating system chooses an available ephemeral port, such as `52341`. When the connection finishes, that port can later be reused.



# Defence in Depth:
- Switch: VLAN
- Router: ACL
- Firewall
