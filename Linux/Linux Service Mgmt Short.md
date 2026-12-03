# M1
**Disk Quota**: how much disk space and how many files a user or group can use.
Components:
- Block Quota: Controls the amount of disk space a user can consume. 1 Block = 1KB
- File Quota (Inode Quota): Controls the maximum number of files and directories a user can create.
- Grace Period: The allowed time for a user to reduce disk usage below the soft limit.
- Soft Limit: The maximum storage limit that a user can temporarily exceed during the grace period.
- Hard Limit: The absolute maximum storage limit. Users cannot store additional data after reaching this limit.
- Quota Database Files: Store information about current disk usage and assigned quotas.
Configuration:
1. Edit the /etc/fstab file and enable user quotas by adding the usrquota option.
2. quotacheck -cug /home (Create quota database files)
3. edquota username (Assign storage limits)
4. edquota -t (Set the grace period)
5. quota username (Monitor user storage)

---

**Methods available for static IP configuration in Linux**:
- Configuration File Method: using interface configuration files /etc/sysconfig/network-scripts/
- nmcli connection modify "System eth0" ipv4.addresses 192.168.1.10/24
- nmtui (Text User Interface)
- GUI (Graphical User Interface)

nmcli connection show
nmcli connection modify "System eth0" ipv4.method manual

Classful addressing divides IPv4 addresses into fixed classes such as A, B and C. It uses fixed network and host portions.
- Class A: 255.0.0.0
- Class B: 255.255.0.0
- Class C: 255.255.255.0

Classless IP Addressing (CIDR):
It uses variable-length subnet masks (VLSM) to allocate IP addresses according to network requirements.

--- 

# M2

**Berkeley Internet Name** Domain is used to implement DNS (Domain Name System) on Linux systems
Roles:
- Name Resolution (Forward and Reverse Lookup)
- Make the system work as DNS server
- maintains DNS zone files
- It supports primary and secondary DNS servers through zone transfers

- Main configuration file: /etc/named.conf
- Zone files directory: /var/named/
- Service name: named
- DNS port: 53
- Package: bind

different types of nameservers used in DNS
- Root DNS Server: It is the highest level of DNS hierarchy. It directs DNS queries towards the appropriate Top-Level Domain (TLD) servers, such as .com and .org.
- Primary DNS Server: It maintains the original DNS zone database and contains the main DNS records for a domain.
- Secondary DNS Server: It obtains DNS information from the primary server through zone transfer. It provides backup DNS services.
- Caching-Only DNS Server: It does not maintain its own DNS zone database. It stores previously resolved DNS information in its cache to answer repeated queries faster.
- Forwarding DNS Server: It forwards DNS queries to another designated DNS server to obtain the required information

Usually a DNS zone needs one primary dns server and can have multiple secondary dns servers.

---

DHCP:
- DHCP configuration file: /etc/dhcp/dhcpd.conf
- Common system log file on RHEL: /var/log/messages
- DHCP logging facility can be configured using log-facility.
- Service name: dhcpd

DHCP Reservation - Assign a fixed IP Address to a specific client by MAC.
Configuration:
1. vi /etc/dhcp/dhcpd.conf (Open Configuration file)
2. Add the following configuration.
```
host station1 {
    option host-name "station1.example.com";
    hardware ethernet 00:11:1A:2B:3C:AB;
    fixed-address 192.168.1.100;
}
```
3. dhcpd -t (Check DHCP configuration syntax)
4. Restart the DHCP service.
5. Set the client network configuration to use DHCP

   

# M3

**Apache Configuration**
1. sudo dnf install httpd -y
2. sudo vi /etc/httpd/conf/httpd.conf (Open the main configuration file)
Configure Directives: Set important directives:
- ServerRoot – Specifies the server's main directory.
- DocumentRoot – Specifies the directory containing website files.
- Listen – Specifies the port on which Apache listens.
- ServerName – Specifies the server hostname.
3. sudo systemctl enable --now httpd
4. sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
5. sudo httpd -t
sudo systemctl status httpd

**Components required for hosting a secure Apache website:**
- Apache HTTPD
- mod_ssl Module: SSL/TLS support in Apache to provide encrypted communication.
- SSL/TLS Certificate
- Private Key: used during TLS encryption and must be stored securely on the server.
- Firewall
- Authentication: restricts access to selected website pages using user credentials.

**Name-based virtual hosting configuration:**
1. Create separate directories
mkdir -p /var/www/html/company1
mkdir -p /var/www/html/company2
2. Create website files
3. Configure virtual hosts
4. Restart Apache

1. Mail Transfer Agent (MTA):
- sending and transferring emails between mail servers.
- uses SMTP (Simple Mail Transfer Protocol).
- It routes emails towards the recipient's mail server.
- Examples: Postfix, Sendmail and Exim.

2. Mail Delivery Agent (MDA):
- It receives emails from the MTA for local delivery.
- It delivers and stores emails in the recipient's mailbox.
- It helps organize email messages in the mailbox.
- Example: Dovecot can provide mail delivery functionality.

3. Mail User Agent (MUA):
- application used by users to send and receive emails.
- compose, read, reply to and forward emails.
- Examples: Microsoft Outlook and Thunderbird.
- retrieve and read the email using IMAP or POP3

purpose of Sendmail
- Email Transfer
- SMTP Support
- Email Routing
- Mail Queue Management
- Email Delivery Support


<img width="562" height="501" alt="image" src="https://github.com/user-attachments/assets/05397183-3006-452a-b929-2b2f0c3f41b1" />

# M4

Configuration NFS:
Suppose:
- NFS Server IP: 192.168.1.10
- NFS Client IP: 192.168.1.20
- Shared Directory: /shared
- Client Mount Point: /mnt/nfs
Server:
```
sudo dnf install nfs-utils -y
sudo mkdir -p /shared (To Create a Shared Directory)
sudo vi /etc/exports (add the entry "/shared 192.168.1.20(rw,sync,root_squash)")
sudo exportfs -rav
sudo systemctl enable --now nfs-server
```
Client:
```
sudo dnf install nfs-utils -y
sudo mkdir -p /mnt/nfs (To Create a mount point)
sudo mount 192.168.1.10:/shared /mnt/nfs (Mount the server's shared directory)
vim /etc/fstab
192.168.1.10:/shared_data   /mnt/nfs_share   nfs   defaults,_netdev   0 0 (To permanently mount)
mount -a 
df -h
```


NFS permissions and options:
- Read-Only(ro)
- Read-Write(rw)
- root_squash: requests made by the root user on the client into an unprivileged user on the server, safe.
- no_root_squash: client's root user to have root-level access to the exported directory
- sync: server replies only after data has been written to the disk
- async: server may reply before data is written to the disk
- no_subtree_check: Disables subtree checking.

SAMBA is an open-source software suite allows Windows and Linux clients to access shared folders hosted on a Linux server, SMB stands for **Server Message Block**, while CIFS stands for **Common Internet File System**.
purposes of SAMBA
- file shareing
- printer sharing
- user authentication
- Remote File Management
- Windows Network Integration: Helps Linux systems integrate with Windows workgroups and Active Directory environments.
- Network Browsing: Supports network browsing through NetBIOS services.
- WINS Support: Can provide Windows Internet Name Service (WINS) name resolution.
- Cross-Platform Support
- Network Communication: Uses a request-response process between clients and servers.
- Centralized Management
Configuration:
Suppose:
- SAMBA Server IP: 192.168.1.10
- Shared Folder: /sambashare
- Share Name: public
Server:
```
sudo dnf install samba samba-client -y
sudo mkdir -p /sambashare (Create a Shared Directory)
sudo vi /etc/samba/smb.conf
Add the following configuration:
[public]
    path = /sambashare
    browsable = yes
    writable = yes
    guest ok = yes
sudo systemctl enable --now smb
```
Client: 
```
smbclient //192.168.1.10/public (Connect to the shared folder using on Linux)
\\192.168.1.10\public (Connect to the shared folder using on Windows)
```


# M5

IP tables firewall configuration:
```
sudo iptables -L -n -v (Check existing rules)
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT (Choose a chain INPUT/OUTPUT/FORWARD and action ACCEPT/DROP/REJECT)
sudo iptables -A INPUT -j DROP
sudo iptables -L -n (Verify rules)
```
allow web traffic while blocking unauthorized connections
```
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT (Allow established connections)
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT (Allow loopback traffic)
sudo iptables -P INPUT DROP (Block other incoming connections)
sudo iptables -L -n -v
```


SElinux Controlls how users and processes access files and system resources.
File Contexts:
- security label assigned to a file or directory
Boolean Settings:
- Booleans are switches that **enable or disable specific SELinux policy features**.
- They allow administrators to change certain security permissions without modifying the entire policy.
How They Work Together File contexts **identify the security type of files, control access to files**, Boolean settings **control whether particular actions are permitted, control specific policy permissions** by SELinux policy.
Operating modes:
- Enforcing Mode: policies enforced, logs recorded
- Permissive Mode: policies not enforced, logs recorded, testing and troubleshooting
- Disabled Mode: policies not enforced, logs not recorded
```
sudo restorecon /var/www/html/index.html (Restore the default context of a file)
sudo restorecon -Rv /var/www/html (Restore contexts recursively for a directory)
ls -Z /var/www/html (Check)
getenforce (Check SELinux mode)
sudo ausearch -m AVC -ts recent (Identify denied actions)
getsebool -a (Check SELinux Boolean settings)
```
<img width="570" height="618" alt="image" src="https://github.com/user-attachments/assets/e70a02b7-bc8b-4486-849e-a314d3cc9fac" />















