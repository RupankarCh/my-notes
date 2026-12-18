
# Navigation in IOS
| Mode                                   | Prompt                   | Purpose                                                     | How to Enter                        |
| -------------------------------------- | ------------------------ | ----------------------------------------------------------- | ----------------------------------- |
| **User EXEC**                          | `Router>`                | Basic monitoring commands; limited access                   | Default after login                 |
| **Privileged EXEC**                    | `Router#`                | Full administrative commands, access to configuration modes | `enable`                            |
| **Global Configuration**               | `Router(config)#`        | Configure the device as a whole                             | `configure terminal`                |
| **Interface Configuration**            | `Router(config-if)#`     | Configure a specific interface                              | `interface <type> <number>`         |
| **Line Configuration**                 | `Router(config-line)#`   | Configure console, AUX, or VTY lines                        | `line console 0` or `line vty 0 4`  |
| **Router Configuration**               | `Router(config-router)#` | Configure routing protocols (OSPF, EIGRP, RIP, etc.)        | `router ospf 1`, `router rip`, etc. |
| **Subinterface Configuration**         | `Router(config-subif)#`  | Configure logical subinterfaces                             | `interface GigabitEthernet0/0.10`   |
| **VLAN Configuration** *(on switches)* | `Switch(config-vlan)#`   | Configure VLANs                                             | `vlan <vlan-id>`                    |

# Types of Password
- Console Password: Connectiing with port
- AUX Password: Connecting with port
- Enable Password: Priviledge Escalation
- Enable Secret Password: Encrypted Priviledge Escalation
- Line VTY Password: Connecting remotely

**VTY: A VTY (Virtual Teletype) line is a virtual login port that allows users to remotely access the router using Telnet or SSH over the network.**



# 4 Ways to access the Cisco IOS:
| Access method | IOS line         | Typical use                     |
| ------------- | ---------------- | ------------------------------- |
| **Console**   | `line console 0` | Local physical access           |
| **AUX**       | `line aux 0`     | Modem/out-of-band remote access |
| **Telnet**    | `line vty 0 4`   | Remote network access           |
| **SSH**       | `line vty 0 4`   | Secure remote network access    |

| Console                                | AUX                                                        |
| -------------------------------------- | ---------------------------------------------------------- |
| Mainly for local management            | Mainly for remote management                               |
| Direct connection to the device        | Can be connected through a modem                           |
| Commonly used during initial setup     | Useful for out-of-band remote access                       |
| Usually does not require an IP address | Also works independently of the device's normal IP network |

---

## i. Console Access
Used when you are physically beside the router means connecting your computer **directly to the Cisco device's console port**. You don't need an IP address, Telnet, or SSH for the initial connection.

Practical setup

```
PC
 │
 │ Console cable
 ▼
Cisco Router/Switch
```

In **Cisco Packet Tracer**:

1. Add a PC and router/switch.
2. Choose the **Console cable**.
3. Connect:

   * **PC → `RS232` Modern laptops do not come with built-in RS232 (DB9) serial ports use USB-to-RS232 Adapter**
   * Router/Switch → `Console`
4. Click the PC.
5. Go to **Desktop → Terminal**.
6. Accept the default settings and press Enter.
---
## ii. SSH Access

SSH encrypts the communication.

For practical setup the router needs:

* Hostname
* Domain name
* Username/password
* RSA keys
* VTY configuration
* SSH transport
---

Step 1: Configure an IP address '192.168.1.1/24'

Step 2: Set a hostname 'R1' **SSH requires a hostname/domain setup for RSA key generation**.

Step 3: Configure a domain name

```
R1(config)# ip domain-name lab.local
```

Step 4: Create a local username, **`secret` means IOS stores the password in a hashed/secured form** rather than as plain text.

```
R1(config)# username admin privilege 15 secret rup
```

Step 5: Generate RSA keys, On modern real devices, use a stronger key size appropriate to the platform and security policy.

```
R1(config)# crypto key generate rsa
How many bits in the modulus [512]: 1024
```

Step 6: Configure the VTY lines for SSH, **login local tells the router to Use the locally configured username/password.** **transport input ssh Allows SSH connections on the VTY lines.**


```
R1(config)# line vty 0 4
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exit
R1(config-line)# login local (Makes the device authenticate console/VTY access using the locally configured username and password)
(config-line)#ip ssh version 2 (Configures the device to use SSH version 2 for secure remote access)
# show ip ssh (Displays the device’s SSH configuration and status, including the SSH version being used)
```

Step 7: Connect using SSH From the PC and provide the local user's password:
```
ssh <username@IP> (On Linux)
ssh -l admin <IP_address> (On Router)
```

## iii. AUX Access
The AUX port is mainly used for remote management, commonly through a modem or another serial connection. Unlike console access, **AUX access is designed for remote out-of-band management(Accessing devices via a completely separate physical connection that does not depend on the router's IP interfaces or WAN links)**. so that a remote administrator can dial into the router and access its CLI.


## iv. Telnet Access

Telnet is different because you're accessing the Cisco device **over the network**. Telnet is **not encrypted**.For learning, labs, and understanding IOS, it's useful. In real networks, **SSH should normally be used instead**.

Step 1: Give the router an IP address 192.168.1.1/24

Step 2: Configure a PC

```
IP address:      192.168.1.10/24
Default gateway: 192.168.1.1
```
Test connectivity from the PC using ping.

Step 3: Configure Telnet on the router and Set a password:

```
Router(config)# line vty 0 4
Router(config-line)# password cisco
Router(config-line)# login
Router(config)# transport input telnet (Allow incoming remote connections to this VTY line using the Telnet protocol)
```

Step 4: Telnet from the PC
```
telnet 192.168.1.1
```
---

# Password Implementation
```
show running-config (Displays the current active configuration stored in the router's RAM)
```

## line Console Password
```
(config)#line console 0 (Enters console line configuration mode to configure the physical console port)
password <password> (Sets the console login password to password)
login (Enables password authentication on the console line. Without this command, the configured password is ignored)
exit
wr (Saves the running configuration to the startup configuration)
```
Now when someone connects through the console, they'll be prompted for Password.

## Enable Password
**Set Enable Password (Useless)**
```
(config)# enable password <Password> (Sets the enable password to password for accessing Privileged EXEC mode. It is Stored in plain text (or weakly encrypted if password encryption is enabled), so it is less secure.)
```
## Set Enable Secret Password
```
enable secret <password (Sets the enable secret password to password for accessing Privileged EXEC mode. It is Stored as a hashed (encrypted) password and is more secure than enable password. You can configure only enable secret without configuring enable password)
```
## Encrypt all Passwords
```
(config)#service password-encryption (Encrypts all plain-text passwords in the running configuration using Cisco's Type 7 encryption.)
```
**Password Policy Configuration**
```
(config)#show login   (Displays the router's login security settings, such as delays, blocking status, and failed login statistics)
security passwords min-length 8   (Requires all newly created passwords to be at least 8 characters long)
security passwords lifetime 30   (Sets passwords to expire after 30 days (supported on some IOS versions/features))
security passwords history 5   (Prevents users from reusing any of their last 5 passwords (supported on some IOS versions/features))
login delay 5   (Waits 5 seconds after a failed login attempt before allowing another attempt)
login on-failure log   (Logs every failed login attempt in the system log)
login on-success log   (Logs every successful login attempt in the system log)
security authentication failure rate 3 log   (Logs an event if there are 3 authentication failures within the configured monitoring period (platform/IOS support varies))
login block-for 120 attempts 3 within 30   (Blocks all login attempts for 120 seconds if there are 3 failed attempts within 30 seconds)
```

## Bypassing Password(Startup Configuration)
While Booting
press Ctrl+c (To enter in rommon mode)
```
rommon> confreg 0x2142 (To configure a Cisco router to bypass the startup configuration during its next boot)
rommon> reset (To reboots the Cisco device directly from the ROM Monitor (ROMMON) mode.)
copy startup-config running-config
enable password abc
wr
conf t
(config)#config-register 0x2102 (To boot securely which was not possible after doing confreg 0x2142, and prevent no authentication from next time onwards)
```
## Set Aux Console Passord
```
(config)#line aux 0 (Enters AUX (auxiliary) line configuration mode)
password abc
login
exit
wr
```
---

# Connect a router and Linux machine in GNS3
```
(config)#enable password <password>
(config)#line vty 0 4 (opens configuration mode for Virtual Teletype lines 0 through 4, allowing up to 5 simultaneous remote connections (via SSH or Telnet) to manage the device.)
(config-line)#password abc@123
(config-line)#login
(config-line)#exit
(config)#username <name> password <pass>
(config)#line vty 0 4
(config-line)#login local 
exit
exit
wr
(config)#interface fastEthernet 0/0
(config)#ip address 192.168.10.10 255.255.255.0
```

Kali Linux:
Edit connections>Wired Connections,IPv4>Add 192.168.10.11, 255.255.255.0, save
```
ping 192.168.10.10 (To check)
telnet 192.168.10.10
Username <name>
```


# IOS Backup & Restore
**Prerequisite:**
Configure IP Address on Router and the Server
Server > Services TFTP On 
Check connectivity using ping

**On Router**
```
#show flash: (To displays the contents of the router's Flash memory)
#copy flash: tftp: (To copies a file from the router's Flash memory to a TFTP server)
<Paste_IOS_filename.bin>
<Server's_IP>
<Name_Destination_File>
#delete flash:  (To delete a file from the router's Flash memory)
<IOS_filename.bin>   
#reload (To reboot the router)
rommon 1 >tftpdnld (To download a file from a tftp server)
2 >IP_ADDRESS=<OWN_IP>
3 >IP_SUBNET_MASK=<Server's_SUBNET_MASK>
4 >DEFAULT_GATEWAY=<DEFAULT_GATEWAY/OWN_IP>
5 >TFTP_SERVER=<Server's_IP>
6 >TFTP_FILE=<File_Name_To_Download>
7 >tftpdnld
y
8>reset
```

# Cisco Discovery Protocol (CDP):
A proprietary protocol runs on **Layer 2 (Data Link Layer)** of the OSI model. CDP allows **directly connected Cisco devices to discover each other, learn structural parameters, and automatically share hardware capabilities** regardless of which Network Layer (Layer 3) protocols are configured. CDP packets are transmitted periodically **every 60 seconds as multicast frames to a destination hardware MAC address** (01:00:0c:cc:cc:cc). 

```
Router(config)# no cdp run ( completely shuts down the protocol process. The device will stop sending out CDP advertisements and will stop listening for incoming neighbor frames on all ports)

Router(config)# interface GigabitEthernet 0/24 
Router(config-if)# no cdp enable (Selectively Disabling CDP on Specific Interfaces)
Router(config)#show cdp (show global CDP configurations)
Router(config)#show cdp neighbors 
Router(config)#show cdp neighbors detail 
```


# Passive Interface:
An interface where the **router does not send routing protocol hello/update messages, but the router can still advertise the network connected to that interface to other routers.**

**Manual Assignment**
```
Router# configure terminal 
Router(config)# router ospf 1 
Router(config-router)# network 192.168.10.0 0.0.0.255 area 0 
Router(config-router)# passive-interface GigabitEthernet 0/1 
Router(config-router)# exit
```

**Global Lockdown**
**Make all interfaces passive globally**, and then explicitly turn routing updates back on only for the specific links connecting directly to trusted upstream routers.
```
Router(config)# router eigrp 100 
Router(config-router)# network 10.0.0.0 
Router(config-router)# passive-interface default (instantly locks down every single interface running on the router. No routing packets leak out anywhere.)
Router(config-router)# no passive-interface GigabitEthernet 0/0 (re-enables EIGRP updates only on the trunk link that leads directly to your core distribution router.)
Router(config-router)# exit
Router(config)# show ip protocols (showing every interface currently muted)
Router(config)# show ip ospf neighbor or show ip eigrp neighbors (checks if neighbors are successfully forming 
peers.)
```

# # Policy based routing:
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


# VLAN Creation
Layer 3Switch needed to perform VLAN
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
