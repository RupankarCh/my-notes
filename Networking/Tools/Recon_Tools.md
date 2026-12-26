# Nmap (Network Mapper) 
A network scanning tool used to discover hosts, identify open ports, detect running services, and gather information about devices on a network.By default nmap scans top 1000 ports. /usr/share/nmap/scripts is the location to find nmap scripts. It is stored with .nse extension.

**Steps of Scanning:**
Host Discovery> Port Scan> Service and Version Scaning> OS Scan> Script Scan

**Commands/Options:**
```
nmap <victim's_IP> (To scan 1000 most commonly used TCP ports)
-p- (To scan all 64535 ports)
-sn (Host Discovery) 
-Pn (Port Discovery for ip address in the network, skips the ping assuming host is alive) 
-sV (Service Version Scan) 
-O (OS Scan)
-sF (FIN Scan) only the FIN flag
-sN (Null Scan) zero flag set
-sX (Xmas Scan) 3 flags FIN, PSH, URG
nmap --script=ftp-anon.nse <Target_IP> (Nmap Script Scan)
```

**How nmap works by default:**
If you didn't specify -sT or -sS, Nmap normally uses a TCP SYN scan (-sS) when run with sufficient privileges.

Conceptually, it does this for each TCP port:
```
Nmap                         Metasploitable 2
 │                                  │
 │──── TCP SYN → port 21 ──────────>│
 │<─── SYN/ACK ─────────────────────│
 │                                  │
 │──── TCP SYN → port 22 ──────────>│
 │<─── SYN/ACK ─────────────────────│
 │                                  │
 │──── TCP SYN → port 23 ──────────>│
 │<─── SYN/ACK ─────────────────────│
```


# Netcat:
nc <victim's_IP> 3000 (Banner Grabbing)
