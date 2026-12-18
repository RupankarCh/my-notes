# Cisco Proprietary Protocols Exclusive networking protocols designed by Cisco: 

✔ EIGRP – Efficient routing for enterprise networks  
✔ HSRP – Ensures high availability for routers  
✔ CDP – Helps Cisco devices share network information  
✔ VTP – Simplifies VLAN management across Cisco switches  
✔ PVST – Optimizes network traffic per VLAN 

# STP (Spanning Tree Protocol):
**Prevents network loops in switched networks** by dynamically selecting the best data transmission path while blocking redundant links. 

✔ Prevents broadcast storms & data duplication  
✔ Elects a Root Bridge to optimize traffic flow  
✔ Variants like RSTP provide faster convergence 


# TLS (Transport Layer Security):
A cryptographic **protocol securing communication over the internet.** Successor to SSL, TLS ensures **data encryption, integrity, and authentication** in web browsing, email, and secure transactions. 

✔ Used for HTTPS (port 443), secure emails (IMAPS, SMTPS)
✔ Enhances security over older SSL versions
✔ Latest versions (TLS 1.2 & TLS 1.3) offer stronger encryption 


# SSH
It allows to connect to a remote machine all using the CLI.

SSH from a local machine to remote server:
- Your home Wi-Fi router replaces your laptop's private IP with your home public IP, picks a tracking port, and saves that mapping in its NAT translation table so it knows where replies belong.
- The packet travels across BGP routes until it reaches the network edge where the server's public IP lives.
- Server side maps public IP to private IP (DNAT)The server's edge router or cloud gateway translates the destination public IP to the server's private IP and forwards the packet to the SSH daemon (sshd).
- Return traffic follows the reverse path
- Over that established TCP stream, your client and sshd verify host keys, authenticate you (via SSH key or password), and open an encrypted session.

**Types of SSH**:
- Password based Authentication
- Passwordless Authentication
- Inventory based Authentication

**Errors**
- There's a connection timeout: This is a security group issue. Any timeout (not just for SSH) is related to security groups or a firewall. Ensure your security group looks like this and correctly assigned to your EC2 instance.
<img width="1298" height="332" alt="image" src="https://github.com/user-attachments/assets/ff5a7cb8-012c-462a-b3a3-fa4270da9c77" />
- There's still a connection timeout issue: If your security group is properly configured as above, and you still have connection timeout issues, then that means a corporate firewall or a personal firewall is blocking the connection. Please use EC2 Instance Connect as described in the next lecture.
- SSH does not work on Windows: If it says: ssh command not found, that means you have to use Putty
- There's a connection refused: This means the instance is reachable, but no SSH utility is running on the instance Try to restart the instance If it doesn't work, terminate the instance and create a new one. Make sure you're using Amazon Linux 2.
- Permission denied (publickey,gssapi-keyex,gssapi-with-mic) This means either two things: You are using the wrong security key or not using a security key. Please look at your EC2 instance configuration to make sure you have assigned the correct key to it. or You are using the wrong user. Make sure you have started an Amazon Linux 2 EC2 instance, and make sure you're using the user ec2-user. This is something you specify when doing ec2-user@<public-ip> (ex: ec2-user@35.180.242.162) in your SSH command or your Putty configuration.



**SSH Configuration**:

On Router:
```
R1(config)# hostname <hostname>
<hostname>(config)# ip domain-name <ssh.domain.lab>
(config)# username <user_name> privilege 15 secret <ssh_password>
(config)# crypto key generate rsa
1024
(config)#line vty 0 4
(config-line)# transport input ssh
(config-line)# login local
(config-line)# ip ssh version 2
(config-line)# end
#wr
#show ip ssh
```
Connect with Linux:
```
#ssh <username>@<IP>
```
Connect with Router:
```
#ssh -l <user_name> <IP>
```

# Telnet
Port 23 – Telnet is a **terminal emulation program that enables you to access IOS through the network and configure the device remotely**. The device that is being configured needs to have a Telnet server installed and an IP address configured.
Telnet was used before SSH and offers the same functionality, One of the biggest disadvantages of this protocol is that it **sends all data as clear text**, which includes the passwords! This is the reason why this type of access is usually not used anymore. Instead, SSH is usually used.

you don’t need to run a Telnet service or have any special port open on your side.
Your computer: runs the Telnet client program.

**Configuration:**
To configure basic Telnet between two Cisco routers, you need:

IP connectivity between the routers. ping must work

**Topology:**
Router1 ---------------- Router2
192.168.1.1/24      192.168.1.2/24

**Option 1:** A username/password (or line password) on the router being accessed.

Router 2
```
R2(config)# username admin secret cisco123
R2(config)# line vty 0 4 (Configure remote virtual terminal lines, Here 0-4 means a total of 5 simultaneous remote login sessions)
R2(config-line)# login local (Authenticate using the local username database)
R2(config-line)# transport input telnet (Allow Telnet connections)
R2(config-line)# exit
R2(config)# enable secret class123
R2(config)# end
R2# copy running-config startup-config
```
Router 1
```
#telnet 192.168.1.2
username: admin
password: cisco123
Router2> enable
Password: class123
```


**Option 2:** use a VTY password
**VTY: A VTY (Virtual Teletype) line is a virtual login port that allows users to remotely access the router using Telnet or SSH over the network.**
```
Router2(config)# line vty 0 4 
Router2(config-line)# password telnet123
Router2(config-line)# login
Router2(config-line)# transport input telnet 
```
Then connect:
```
Router1# telnet 192.168.1.2
Password: telnet123
Router2> enable
Password: class123
Router2#
```

# RIP V2 Configuration
```
Router> enable
Router# configure terminal

Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# no auto-summary
Router(config-router)# network 192.168.1.0
Router(config-router)# network 10.0.0.0
Router(config-router)# exit

Router(config)# end
Router# write memory
```
**Configuration of CISCO routing protocol authentication:** (Do same for all Routers)
```
(config)#key chain RIP
key 1
key-string 0 rip@123
exit
exit
interface s 1/0
ip rip authentication mode text
ip rip authentication key-chain RIP
shutdown
no shutdown
exit
#show ip protocols
#show key chain
#show ip route
```
If one wants to communicate with a machine they must know the password
# EIGRP and OSPF Configuration:

```
Router
(config)#router eigrp 100
network 192.168.12.0 0.0.0.255
network 192.168.1.0 0.0.0.255
no auto-summary
exit

(config)#router ospf 1
network 192.168.23.0 0.0.0.255 area 0
network 192.168.3.0 0.0.0.255 area 0
end
```

# Redistribute:
```
(config)#router eigrp 100
redistribute ospf 1 metric 10000 100 255 10 1500 
exit
(config)#router ospf 1
redistribute eigrp 100 subnets
exit
```

# EIGRP and OSPF Authentication

```
R1
(config)#key chain EIGRP
key 1
key-string abc@123
end
int s 1/0
ip authentication mode eigrp 100 md5
ip authentication key-chain eigrp 100 EIGRP
shutdown
no shutdown
int f 0/0
ip authentication mode eigrp 100 md5
ip authentication key-chain eigrp 100 EIGRP

R2
key chain EIGRP
key 1
key-string abc@123
end
int s 1/0
ip authentication mode eigrp 100 md5
ip authentication key-chain eigrp 100 EIGRP
shutdown 
no shutdown
int f 0/0
ip authentication mode eigrp 100 md5
ip authentication key-chain eigrp 100 EIGRP
shutdown
no shutdown
int s 2/0
ip ospf message-digest-key 1 md5 ospf@123
ip ospf authentication message-digest 
int f 0/0
ip ospf message-digest-key 1 md5 ospf@123
ip ospf authentication message-digest 
end
wr

R3
int s 1/1
ip ospf message-digest-key 1 md5 ospf@123
ip ospf authentication message-digest 
shutdown
no shutdown
int f 0/0
ip ospf message-digest-key 1 md5 ospf@123
ip ospf authentication message-digest 
shutdown
no shutdown
end
wr
```

# Backup and Restore
## TFTP (Trivial File Transfer Protocol): A lightweight, connectionless protocol operating over UDP port 69. It is simple to deploy in isolated management networks but lacks authentication and encryption. It is only recommended within trusted management zones.

Limitations:
- No Authentication or Encryption
- Unreliable Transport
- No Directory Listing


Server Configuration:
Services> TFPT, On> 
CLI
(config)# int g 0/0
ip add <IP> <subnet>
no shut
exit
enable secret 12345
line con 0
password 12345
login
exit
line aux 0
password 12345
login
exit
wr
show run

Desktop> IP> 192.168.10.100 255.255.255.0 192.168.10.1

Router:
copy run-con tftp
<IP/Hostname>
<name_it>


Restore:
conf t
int g 0/0
ip address 192.168.10.1 255.255.255.0
no shut
exit
show run
copy tftp running-config 
<IP of FTP server>
<name>
wr
show run


# Policy based routing:
```
PC1 :
#trace 8.8.8.8    [ping command <pc>] 
ROUTER2:
r2(config)#ip access-list extended <name1>  [access-list creat]
#permit ip any host 8.8.8.8    [access-list permit]
#exit
r2(config)#route-map <new name2> permit 10 [10= route-map no  
#set ip next-hop 10.0.0.2 
#match ip address <name1>
R2(config)# int g 0/0
#ip policy route-map <name2>
#exit
#wr
PC1 :
#traceroute 8.8.8.8 (To check)
```

# DHCP:
**Its primary job is assigning IP addresses, it uses DHCP Options to deliver the extra configuration data a device needs to communicate on a network.**

### DHCP Configuration file:
1. **IP Address Assignment** to the clients based on specified range.
2. It also provides Network Settings such as **subnet mask, default gateway, DNS Servers and lease time**.
3. It can define static IP assignments for specific client using their MAC address.
4. It also does Lease Management by **specifying how long an IP address is leased to a client and when the client may renew the lease.**

## DHCP Configuration on RHEL 8/9
```
DHCP
IP: 192.168.25.2/24 192.168.25.1
yum install dhcp-server.x86_64 -y
cd /etc/dhcp/
ls (To see if dhcpd.conf is present)
vim /etc/dhcp/dhcpd.conf (Copy the path)
cp -v <paste> /etc/dhcp/dhcpd.conf
vim dhcpd.conf (Check copy)
authoritative;
log-facility local6;
subnet 192.168.25.0 netmask 255.255.255.0 {
  range 192.168.25.10 192.168.25.20;
#  option routers 
:wq
vim /etc/rsyslog.conf
local6.*  	/var/log/dhcpd.log
chkconfig dhcpd on
systemctl restart dhcpd.service
systemctl status dhcpd.service
firewall-cmd --add-service=dhcp --permanent 
firewall-cmd --reload
```

**DHCP Client Configuration**

Client Joining:
At first choose same network for each client machine as DHCP server.

RHEL Client:
nmcli con mod ens160 ipv4.method auto
Then restart the machine or interface

Windows 7 Client:
Go to run  ncpa.cpl
Disable it
Enable it
or
```
yum install dhcp-client
dhclient -r ens160
cat /var/lib/dhcpd/dhcpd.lease
```

# SNMP(Simple Network Management Protocol):
- Used for **monitoring, management and Troubleshooting in live network devices.**
- Designed by IETF (Internet Engineering Task Force)
- **Application Layer Protocol**
- UDP port 161, 162
  - 161 used for **Polling** **SNMP manager sends a request for specific info from snmp agent by using OID**(Unique identifier to identify specific object). **SNMP agent fetch the info from MIB and sends that info to snmp manager.**
  - 162  used for **TRAP/Inform** **SNMP agent sends a message to SNMP manager due to error occurrence without getting any request from SNMP manager** agent send a message to SNMP manager.
- Main Components
  - SNMP Server/Manager:  The central system that collects and monitors information from devices. where we integrate the protocol with tools like Solarwinds Orian, PRTG, Zabbix etc. and can monitor SNMP Agents.
  - SNMP Agent: Software running on a network device that gathers data and responds to manager requests.
  - **MIB (Management Information Base): A database containing information about the managed device, organized as objects**.
- SNMP uses 3 types of Messages:
  - GET: Sent by Manager to Agent to collect the info abut the Agent like Uptime, Interface Status etc.
  - SET: Sent by Manager to Agent to Apply configuration to the Agent.
  - TRAP/Inform: Sent by Agent to Manager to update the alerts like High CPU, High Bandwidth etc. from v2c the TRAP message is called Inform message.


**Versions:**

* **SNMPv1:** Basic version with limited security.
* **SNMPv2c:** Improved performance but still uses simple community-string authentication.
* **SNMPv3:** Most secure version, providing authentication, encryption like MD5, SHA, and data integrity. 

**Advantages:**

* Centralized network monitoring.
* Helps detect and diagnose network problems.
* Improves network performance and management.
* Supports devices from different vendors.

**Applications:**

* Monitoring network traffic and bandwidth.
* Checking device health and performance.
* Receiving alerts for network failures.
* Managing network infrastructure efficiently.

A **community string is a text-based password used by SNMPv1 and SNMPv2c to authenticate communication between an SNMP manager and an SNMP agent.** It determines whether the manager is allowed to access information on a network device.

Types of community strings:
- Read-only (RO): Allows the manager to view device information but not make changes.
- Read-write (RW): Allows the manager to view and modify device settings.

Common default community strings are: (Using these default values is considered insecure because they are widely known)
- public → Read-only access
- private → Read-write access

**SNMP Configuration on Windows:**

Install SNMP Service on Windows 7
Control Panel> Programms> Programms and Features> Turn Windows features on or off> SNMP,SNMP Provider>OK
Run> services.msc> Search SNMP service, Right CLick, Properties, Security Options> Accept SNMP Packet from any Host> Add Community Name>Read Only Name it> Add Read Write Name it Apply>OK


# IPv6
R1------R2------R3
R1--2001:DB8:12::1/64
R2--2001:DB8:12::2/64
R2--2001:DB8:23::1/64
R3--2001:DB8:23::2/64

## IP Configuration:
```
R1(config)#ipv6 unicast-routing
R1(config)#int s 1/0
R1(config-if)#ipv6 address 2001:DB8:12::1/64
R1(config-if)#no shutdown
R1(config-if)#exit
```

## EIGRP Configuration
```
R1(config)#ipv6 router eigrp 100
R1(config-rtr)#eigrp router-id 1.1.1.1
R1(config-rtr)#no shtdown
R1(config-rtr)#exit
R1(config)#interface s 1/0
R1(config-if)#ipv6 eigrp 100
Add Last line on each interface
```

## OSPF Configuration
```
OSPF (Router ID is mandatory for OSPF)
R3(config)#ipv6 router ospf 10
R3(config-rtr)#router-id 3.3.3.3 
R3(config)#exit
R1(config)#interface s 1/1
R1(config-if)#ipv6 ospf 10 area 0
```

## Redistribute
```
EIGRP-> OSPF
ipv6 router eigrp 100
redistribute ospf 10 metric 10000 100 255 1 1500
exit
OSPF -> EIGRP
ipv6 router ospf 10
redistribute eigrp 100 metric-type 1
exit
```


Layer 3Switch needed to perform VLAN
# VLAN Creation
```
sw#show mac-address-table
sw(conf)#vlan <ID(1-1005)>
sw(conf-vlan)#name <name>
sw(conf)#vlan <ID(1-1005)>
sw(conf-vlan)#name <name>
sw(conf)#int f 0/1 
sw(conf-if)#switchport mode access 
sw(conf-if)#switchport access vlan 10
sw(conf)#int f 0/2
sw(conf-if)#switchport mode access
sw(conf-if)#switchport access vlan 10
sw(conf)#int f 0/3
sw(conf-if)#switchport mode access
sw(conf-if)#switchport access vlan 20
sw(conf)#int f 0/4 
sw(conf-if)#switchport mode access
sw(conf-if)#switchport access vlan 10
```

# Inter VLAN Routing
A L3 device is needed, add default gateway 
```
sw(conf)#int f 0/5
sw(conf-if)#switchport mode trunk
sw(conf-if)#switchport trunk allow vlan 10,20

ro(conf)#int g 0/0.10
ro(conf-subif)#encapsulation dot1Q 10
ro(conf-subif)#ip add 192.168.10.1 255.255.255.0
ro(conf)#int g 0/0.20
ro(conf-subif)#encapsulation dot1Q 20
ro(conf-subif)#ip add 192.168.20.1 255.255.255.0
ro(conf)#int g 0/0
ro(conf-if)#no shut
```
# Ether Channel
**Multiple Physical Channel into one logical channel** for data transmission
Connect two switches having more than one channel, typically
On Both Switches
```
sw(conf)#int range f 0/1 - 2
sw(conf-if-range)#shutdown
sw(conf-if-range)#channel-group 1 mode active
sw(conf-if-range)#no shutdown
```

# DHCP snooping
```
On Real DHCP server
Set IP of DHCP server, Services> DHCP, On, Provide Default Gateway, Provide Start IP Address and Subnet Mask, Maximum Number of Users.

On fake DHCP server
Set IP of different range in the DHCP server, Services> DHCP, On, Provide Default Gateway as Real DHCP server Provide Start IP Address and Subnet Mask, Maximum Number of Users.

On PCs set DHCP IP allotment
On Switch
sw(conf)#ip dhcp snooping
sw(conf)#ip dhcp snooping vlan 1 (If needed)
sw(conf)#int f 0/1
sw(conf-if)#ip dhcp snooping trust
Reset PCs to static then DHCP to verify again
```


# BPDU Guard
```
Block a perticuler port
sw(conf)#int f 0/3
sw(conf-if)#switchport mode access
sw(conf-if)#spanning-tree portfast
sw(conf-if)#spanning-tree bpdugruard enable

Block multiple port
Switch(config)# interface range fastethernet 0/1 - 24
Switch(config-if-range)# spanning-tree bpduguard enable
```

# **Network Time Protocol (NTP)** 
A networking protocol used to synchronize the clocks of computer systems over packet-switched, variable-latency networks (like the internet) to within a few milliseconds of **Coordinated Universal Time (UTC)**. Kerberos and digital certificates are time dependent so NTP sync is needed.

### 1. The Stratum Hierarchy

NTP organizes time servers into layers called **strata** to distribute the load and prevent overload:

* **Stratum 0:** High-precision reference clocks (atomic clocks, GPS receivers, radio clocks). These are not directly connected to the internet.
* **Stratum 1:** Primary servers directly attached to Stratum 0 devices.
* **Stratum 2:** Servers that synchronize their time over the network from Stratum 1 servers.
* **Stratum 3+:** Lower tiers that sync from the stratum directly above them (up to Stratum 15; Stratum 16 means unsynchronized).

### 2. How Time Synchronization Works

NTP operates over **UDP port 123** using a client-server model. Because network packets take time to travel, a client can't just ask, *"What time is it?"*—the answer would be outdated by the time it arrived. Instead, NTP exchanges **four timestamps** in a single round trip:

1. **$T_1$:** Time the client sends the request (client's clock).
2. **$T_2$:** Time the server receives the request (server's clock).
3. **$T_3$:** Time the server sends the reply (server's clock).
4. **$T_4$:** Time the client receives the reply (client's clock).

From these four timestamps, the client calculates two values:

* **Round-Trip Delay ($\delta$):** The total time the packet spent in transit, minus the server's processing time:

$$\delta = (T_4 - T_1) - (T_3 - T_2)$$


* **Clock Offset ($\theta$):** How far ahead or behind the client's clock is compared to the server (assuming symmetric travel time in both directions):

$$\theta = \frac{(T_2 - T_1) + (T_3 - T_4)}{2}$$



### 3. Adjusting the Clock

To prevent breaking running applications or database logs with sudden time jumps, NTP prefers **slewing** (gradually speeding up or slowing down the local clock frequency) rather than **stepping** (instantly resetting the clock). Stepping is typically only used if the offset is very large (e.g., more than 128 milliseconds).

### Why It Matters

Accurate, synchronized timestamps are essential for **cryptography and TLS certificates**, **log correlation** during debugging or security audits, **distributed databases**, and **financial transactions**.
