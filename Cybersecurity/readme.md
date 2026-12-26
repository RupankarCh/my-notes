
# Terms
- **Beacon** is a stealthy background **program** on a compromised device that checks in with an attacker's control server on a schedule, runs any waiting commands, sends back the results, and goes quiet again.
- **Port knocking** is a **firewall technique** where a specific sequence of connection attempts to closed ports triggers a firewall rule that temporarily opens a new port. The firewall daemon watches silently for the pattern. When it sees the right ports hit in the right order, it opens the gated port for your IP address only.

# Tools

## Nmap:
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
--script=ftp-anon.nse (To scan with NSE)
```

## Netcat
nc <victim's_IP> 3000 (Banner Grabbing)
