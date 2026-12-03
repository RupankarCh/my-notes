
# RSPAN (Remote Switched Port Analyzer) 
A Cisco networking technology that allows to monitor network traffic from remote switches. It copies traffic from a source switch and sends it to a monitoring device through an RSPAN VLAN.
**Source Switch> Traffic Copying> RSPAN VLAN> Destination Switch> Monitoring Device**

# NAT Limitations
- NAT hides private IP addresses behind a public IP address.
- It makes direct communication between two devices difficult.
- Incoming connections may be blocked by NAT.
- **P2P applications require additional techniques such as UDP hole punching and NAT traversal**.
- It can increase connection complexity and cause communication problems.

# Anycast Routing in IPv6
An **IPv6 communication method** where same IP address is assigned to multiple devices located in different geographical locations. Routers deliver packets to the nearest available device according to routing metrics.

# Dual Stack in IPv6
A network transition technique which allows a device use IPv4 and IPv6 simultaneously.

# Token Ring Technology
A LAN technology in which computers are connected in a logical ring topology. It uses a special frame called token to control data transmission. Only the device holding the token can transmit data.

# EtherChannel
A networking technology that combines multiple physical Ethernet links into one logical connection.

# STP 
A L2 network protocol to prevent switching loops
Working:
1. Switches exchange special messages called BPDUs.
2. They elect one switch as the Root Bridge based on the lowest Bridge ID.
3. Each non-root switch selects its best path towards the Root Bridge.
4. STP blocks redundant paths to prevent switching loops.
5. If an active link fails, STP can activate an alternative path.

# Secure Neighbor Discovery (SEND) in IPv6
security extension of IPv6 Neighbor Discovery Protocol(NDP). It protects communication between neighboring IPv6 devices from spoofing and other attacks.
functions:
1. Cryptographic Authentication
2. Digital Signatures
3. Replay Protection
4. Spoofing Prevention
5. Secure Communication

# IPv6 Security Policy Components
- IPsec: Provides data encryption, authentication and integrity to secure communication.
- Firewall: Monitors and filters incoming and outgoing network traffic.
- Access Control Lists (ACLs): Allow or deny network traffic based on predefined rules.
- Authentication: Verifies the identity of users and devices before allowing access.
- Secure Neighbor Discovery (SEND): Protects IPv6 Neighbor Discovery from spoofing attacks.

# SLAAC (Stateless Address Autoconfiguration) 
An IPv6 feature that allows devices to automatically configure their own IPv6 addresses without requiring a DHCPv6 server for address assignment.
Working:
1. A device connects to an IPv6 network.
2. It sends a Router Solicitation (RS) message to discover available routers.
3. The router responds with a Router Advertisement (RA) message containing network prefix information.
4. The device combines the network prefix with an interface identifier to generate its IPv6 address.
5. The device performs Duplicate Address Detection (DAD) to check whether the address is already in use.



---
# Network Security:

## Accessing
**Fixed-time password-based authentication**:
controls access to network devices using passwords with specific time restrictions. features Password Expiry, Login Timeout, Account Lockout.


---
# Configuration
**Backup and restore process of an IOS:**
Backup:
```
show flash: (Check the IOS image)
# copy flash: tftp: (Copy the IOS image from flash memory to a TFTP server)
```
Restore:
```
# copy tftp: flash: (Copy the IOS image from the TFTP server to flash memory)
```
Configure the boot system command and save the configuration.


**Telnet Configuration:**
```
Router(config)# line vty 0 4 (Configure the VTY lines)
Router(config-line)# password cisco123 (Set password)
Router(config-line)# login (Enable login authentication)
Router(config-line)# transport input telnet (Allow Telnet access)
```

## Cisco router password recovery technique:
- ROMMON Mode: Interrupt the router's boot process using a console connection.
  - Connect a PC to the router's console port using a rollover console cable and a terminal emulator (such as PuTTY etc.
  - Power cycle or reload the router and send a Break sequence (for example, Ctrl+Break on Windows terminals or Ctrl+] followed by send break in Telnet)
  - Enter ROMMON
- Configuration Register: Change the configuration register to 0x2142 so the router ignores the saved startup configuration.(Configuration register is a 16-bit value that controls boot behavior, including console baud rate and whether IOS reads startup-config from NVRAM, Normal value (0x2102): Loads IOS from flash/boot path and reads startup-config from NVRAM.)
  - Recovery value (0x2142): Bit 6 (the 0x0040 mask) is set to ignore startup-config during boot
  - Skipping startup-config boots the router with a blank/default configuration and no enabled secret or login passwords blocking you, while leaving the saved configuration safely untouched in NVRAM. After changing confreg 0x2142, you enter reset in ROMMON to reboot into setup mode
- Reset Password: Load the original configuration into RAM, configure a new password, restore the register to 0x2102 and save the configuration.

## Commands
show cdp neighbors (To display CDP information on a cisco router)
cdp run (Enables CDP)
no cdp enable (disable CDP on a specific interface)

ntp server x.x.x.x (Enable NTP on a router)

passive-interface <Interface_name> (command to prevent RIP update from being sent out on a specific interface)

privilege exec level (set a router's privilege level)
privilege level X (change the privilege level of a Cisco router user)

copy tftp running-config (command to restore configuration from a TFTP server)
copy flash: tftp: (backup IOS to TFTP)

service password-encryption (To encrypt all passwords in the running configuration)
enable secret (setting an encrypted privileged EXEC mode password)

copy running-config startup-config (Saves config permanently)


# M1

**Passive Interface**
Disable routing updates by preventing routing protocol control packets from being sent through a selected interface.


**Fixed time password based authentication:**
limits login attempts and automatically terminates inactive sessions after a fixed time

Backup procedure: Router# copy flash: tftp:
1. Check the available files in flash memory.
2. Identify the correct IOS image filename.
3. Connect to the TFTP server.
4. Execute the backup command.
5. Enter the server IP address and destination filename.

Restore procedure: Router# copy tftp: flash:
1. Ensure the TFTP server contains the required IOS image.
2. Check the available space in router flash memory.
3. Execute the restore command.
4. Enter the TFTP server IP address and source filename.
5. Verify that the image has been copied successfully.


**Router privilege levels:**
Cisco IOS provides 16 privilege levels (0–15).
1. Level 0: Provides minimum access to basic commands such as logout and enable.
2. Level 1: Provides normal user EXEC mode for basic monitoring commands such as ping and show version.
3. Level 15: Provides full administrative access to configure and manage the router.
Levels 2–14 can be customized according to user roles.
```
Router(config)# username SupportTech privilege 5 secret Support@123
Router(config)# username SeniorAdmin privilege 15 secret Admin@123
Router(config)# privilege exec level 5 show running-config (Assign selected command to level 5)
Router# show privilege
```

NTP operates over UDP port 123
Configuration:
```
Router(config)# ntp server 192.168.10.100 (Configure the NTP server)
Router(config)# access-list 10 permit 192.168.10.100 (Restrict NTP access using an ACL)
Router(config)# ntp access-group peer 10 
Router# show ntp status (Verify NTP synchronization)
Router# show ntp associations
```

**Password Recovery:**
While Booting press Ctrl+c (To enter in rommon mode)
```
rommon> confreg 0x2142 (To configure a Cisco router to bypass the startup configuration during its next boot)
rommon> reset (To reboots the Cisco device directly from the ROM Monitor (ROMMON) mode.)
copy startup-config running-config
enable password abc
wr
conf t
(config)#config-register 0x2102 (To boot securely which was not possible after doing confreg 0x2142, and prevent no authentication from next time onwards)
```


# M2
AAA is a network security framework 
<img width="574" height="410" alt="image" src="https://github.com/user-attachments/assets/24a71579-9246-41a0-b92c-e86b3c39b60c" />

**Route map**
A tool used in enterprise networking (commonly on Cisco platforms) to filter and manipulate traffic or routing information. **Think of it as a smart, programmable script (similar to an if/then/else statement) that combines Access Control Lists (ACLs) and actions.**
Working of Route Maps:
- **Match condition**: Identifies specific traffic or routes using ACLs, Prefix Lists, next-hop addresses or interface information.
- **Set action**: Defines what action should be taken when traffic matches the condition.
- **Traffic control**: Can redirect selected traffic through a particular next-hop router.
- **Flexible routing**: Different types of traffic can follow different paths.
- **Sequential evaluation**: Route Map entries are checked according to their sequence numbers.


**Distribute list:** 
An **access control tool used in routing protocols** (like OSPF, EIGRP, or BGP) **to filter routing updates**. It functions like a firewall rule for routes, it prevents a router from advertising certain prefixes to its neighbors, or from accepting certain prefixes into its routing table.

<img width="567" height="496" alt="image" src="https://github.com/user-attachments/assets/ebbd70b9-69a2-485f-8a55-6564098d999c" />

**Network Prefix (/24):** 
Represents the **fixed portion of an IP address**. For example, in 192.168.1.0/24, the first 24 bits are the network address, and the remaining 8 bits are available for host devices (IPs from 192.168.1.1 to 192.168.1.254).

**Prefix List (Router Tool):** 
A firewall-like or routing filter rule set used by network administrators. It tells a router: "Allow or deny traffic/routing updates coming from these specific network prefixes.
Advantages of Prefix Lists:
- Specifically designed for routing prefix filtering.
- Can match exact subnet mask lengths or ranges.
- Uses ge and le operators for flexible matching.
- Efficient for large routing tables.
- Uses sequence numbers for easier modification.

ACL performs Packet filtering and route filtering.
Prefix List performs route filtering only.

Effectiveness of Packet Filtering:
- Blocks unwanted network traffic.
- Restricts access to sensitive resources.
- Controls communication between network segments.
- Reduces unnecessary traffic
- Helps enforce organizational security policies.


Importance of route filtering:
- Prevents route leakage: Stops private or sensitive internal network prefixes from being advertised to external networks.
- Controls route redistribution: Ensures that only authorized routes are exchanged between different routing protocols, such as RIP and EIGRP.
- Prevents routing loops: Reduces the risk of incorrect routing information creating routing loops.
- Improves network security: Prevents unwanted routing updates from being accepted or advertised.
- Reduces routing table size: Removes unnecessary routes and helps improve routing management.
- Maintains network stability: Ensures that routers receive only the required routing information.

# M3

**limitations of NAT:**
- Breaks end-to-end connectivity: difficult for external devices to contact an internal device directly
- Inbound connection problems
- Port forwarding required
- Application compatibility
- Protocol compatibility: IPsec, can face difficulties when NAT modifies packet information

**Policy-Based Routing (PBR):**
- It forwards selected traffic **according to administrator-defined policies**.
- It can identify traffic using **source IP addresses and access control lists**.
- Route maps use match conditions to identify traffic.
- The set ip next-hop command specifies where matched traffic should be forwarded.
- It can **override normal routing decisions** when the policy matches.

**Standard Routing:**
- It normally **forwards packets based on their destination IP addresses**.
- It uses the **routing table to select the best available route**.
- It can use protocols such as OSPF, EIGRP and RIP to learn routes.
- It automatically adapts to routing changes according to the protocol.
- It is suitable for **general network communication**.

**NAT control parameters:**
- Inside interface: Identifies the internal network interface using ip nat inside.
- Outside interface: Identifies the external network interface using ip nat outside.
- Inside local address: Represents the **private IP address of an internal device**.
- Inside global address: Represents the **public IP address used for translation**.
- NAT pool and overload: A pool provides public IP addresses for Dynamic NAT, while overload enables PAT using port numbers.

**PBR control parameters:**
- Access Control List (ACL): Identifies the traffic that should follow a policy.
- Match command: Defines the **conditions for selecting traffic**.
- Set command: Defines the action, such as selecting a specific next-hop IP.
- Route map: Combines match conditions and set actions.
- Interface application: The **ip policy route-map** command applies the policy to an interface.

<img width="549" height="521" alt="image" src="https://github.com/user-attachments/assets/a0c6d819-1758-403d-8330-e09f3f0c4d7e" />


# M4

**Dual-stack deployment**
- Enable both protocols.
- Configure IP addressing
- Configure firewall policies: Create separate IPv4 ACLs and IPv6 traffic-filter rules.
- Protect IPv6 infrastructure: Enable RA Guard and DHCPv6 Guard to prevent unauthorized Router Advertisements and DHCPv6 servers.
- Implement encryption and monitoring: Use IPsec for secure communication and monitor both IPv4 and IPv6 traffic for suspicious activities.

<img width="576" height="536" alt="image" src="https://github.com/user-attachments/assets/87c1837e-dc84-4991-af45-c21045b3d539" />

**Frame Relay**
- Frame Relay is a Layer 2 packet-switched WAN technology.
- It uses virtual circuits to connect different branch offices.
- DLCI (Data Link Connection Identifier) identifies a virtual circuit.
- LMI (Local Management Interface) monitors the status of virtual circuits.
- CIR (Committed Information Rate) defines the minimum bandwidth guaranteed by the service provider.

**VPN Tunnelling**
- VPN stands for Virtual Private Network.
- It creates a virtual tunnel between remote networks or users.
- It encapsulates network traffic for transmission across public networks.
- IPsec provides encryption, integrity and peer authentication.
- GRE can carry different network-layer protocols, including multicast traffic, but does not provide encryption by itself.

**NAT64 and DNS64 allow IPv6-only users to communicate with IPv4-only servers.**
**Attackers may use Protocol 41 or Teredo tunnels to bypass traditional IPv4 firewall inspection.**

Dual threats: organization **operates IPv4 and IPv6 together but does not apply equal security controls** to both protocols.
threats:
- Security policy desynchronization: An organization may protect IPv4 traffic with strong firewall rules but leave IPv6 traffic unmonitored.
- Rogue Router Advertisement attacks: Attackers can send **unauthorized Router Advertisements and change the default gateway of IPv6 devices**.
- Firewall bypassing: Attackers may **use IPv6 tunnels such as Protocol 41 or Teredo to bypass traditional IPv4 firewall** controls.
- Data exfiltration: Attackers may use **unmonitored IPv6 connections to transfer confidential information outside the organization**.
- Unauthorized network access: **Weak IPv6 filtering can allow attackers to access internal resources** without passing through proper security checks.



IPv6 Security components:
- IPv6 Access Control Lists (ACLs): Filter IPv6 packets and control access to internal network resources.
- IPsec: Provides **authentication, integrity and encryption** for secure communication.
- RA Guard: **Prevents unauthorized Router Advertisement packets from reaching user devices**.
- DHCPv6 Guard: **Blocks unauthorized DHCPv6 servers** from assigning incorrect network configurations.
- ICMPv6 Filtering: **Controls ICMPv6 traffic while allowing essential functions such as Neighbor Discovery**.
- Routing Protocol Security: Uses authentication and IPsec protection to prevent unauthorized routing updates.
- Monitoring and Logging: Tracks IPv6 traffic and helps detect suspicious network activities.


# M5

CHAP (Challenge Handshake Authentication Protocol) is the **security check that proves your router actually knows your ISP password without ever sending the password across the wire.**

**Role of PPPoE in securing WAN access for remote users:**
- User authentication: CHAP to verify the identity of remote users
- Secure connection establishment between customer's router and ISP
- CHAP authentication
- Session management
- IP address assignment: assign an IP address to the customer's WAN interface.

**DHCP Snooping**
**monitor and filter DHCP messages to prevent rogue DHCP servers and DHCP starvation attacks**. It's an L2 security feature used in networking switches to protect against unauthorized DHCP servers. It divides switch ports into two categories: trusted and untrusted. DHCP server messages received on untrusted ports are blocked. It maintains a **DHCP snooping binding table containing IP address, MAC address, VLAN and switch port information**.

Port Security: prevent MAC flooding and unauthorized MAC access.

**BPDU Guard** 
A Security feature used with STP to protect a network against unauthorized switches and switching loops. It **stops any BPDU message from arriving on a port that should only connect to end devices** (like laptops, printers, or phones).

**L2 Security for endpoint:**
- VLAN Segmentation
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI) Layer 2 security feature that Checks ARP packets against trusted MAC-to-IP address bindings to prevent ARP spoofing and poisoning by intercepting, logging, and validating all ARP packets on a network.
- STP Security: **Root Guard and BPDU Guard** protect the Spanning Tree topology from unauthorized switches and malicious BPDU messages.

Layer-2 encapsulation: Uses WAN protocols such as HDLC, PPP, Frame Relay or Metro Ethernet to encapsulate data.

**SPAN Configuration:** (Assume: Source port: GigabitEthernet 0/5, Destination port: GigabitEthernet 0/20, Monitoring device: IDS or Wireshark laptop)
1. Switch(config)# monitor session 1 source interface GigabitEthernet 0/5 both (copies both incoming and outgoing traffic from the source port.)
2. Switch(config)# monitor session 1 destination interface GigabitEthernet 0/20 (sends the copied traffic to the monitoring device)
3. Connect an IDS appliance or a computer running Wireshark to GigabitEthernet 0/20.
4. Switch# show monitor session 1 (Verify the configuration)

<img width="574" height="431" alt="image" src="https://github.com/user-attachments/assets/182d488d-142b-490e-8b5e-fd8a2ab6d5ac" />


**Root Guard:**
- Used on downstream switch-to-switch links, usually trunk ports.
- Prevents an unauthorized downstream switch from becoming the Root Bridge.
- Allows normal BPDUs but blocks superior BPDUs.
- Places the affected port into a root-inconsistent state.
- Automatically recovers when superior BPDUs stop arriving.

**BPDU Guard:**
- Used on end-user access ports.
- Protects against unauthorized switches connected to user-facing ports.
- Shuts down the port if it receives a BPDU.
- Places the interface into an err-disabled state.
- Usually requires manual recovery using shutdown and no shutdown, unless automatic recovery is configured.

# Sort
privilege exec level to set a router privilege level
cdp run command. Enables cdp
no cdp enable to disable cdp on a specific interface
privilege level X to change privilege level of a cisco router
ip policy route-map to apply route map to an interface
ip nat inside to place nat inside on an interface
Access list source on a policy based routing
ip nat pool to define nat pool
Root Guard blocks BPDUs received on ports that should not be root ports, preventing 
unauthorized root bridge election
Root Switch switch is selected as the reference point in an STP-enabled network
"service timestamps log datetime msec" ntp fix
(Private IP : Private Port) ↔ (Public IP : Translated Port)
On Route Map match statements identify specific traffic or routes, set statements to modify attributes or forwarding behavior when a match occurs.
CDP reveals hostname, IP addresses, connected interface ports, hardware platform, and IOS version
