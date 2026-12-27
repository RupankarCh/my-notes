Living Off the Land (LOTL): using legitimate, pre-installed, trusted operating system processes, often called LOLBins (Living Off the Land Binaries), to execute malicious code, move inside the network, or exfiltrate data, instead of bringing in custom malware. 

Sysmon logs are detailed Windows activity records made by Microsoft System Monitor (Sysmon) to help teams spot attacks and investigate security problems.

Invoke-Expression (with IEX as its built-in alias) is a PowerShell cmdlet that parses and runs a string as PowerShell code in the current session.

certutil.exe Windows tool meant for working with certificates, but it also happens to be able to download files using a parameter called -urlcache, but certutil.exe is just one way to download files with a LOLBin. 
certutil.exe -urlcache -split -f a well-known trick. The tool is meant for handling certificates, but it can also download any file over HTTP(S). So a certificate tool reaching out to an unfamiliar outside IP address, instead of a normal company or Microsoft server, is the clue that turns certutil usage into suspicious activity. There are several other legitimate Windows tools that can do the same thing, such as:
- bitsadmin.exe: a tool for managing background file transfers (like Windows updates), which can be told to download a file from a web address.
- curl.exe: a legitimate download tool built into Windows, commonly used to grab files from websites.\
- mshta.exe: designed to run HTML application files, but it can fetch and execute content straight from a URL.

LOLBAS catalogs Windows processes which can be abused
GTFOBins catalogs Linux/Unix processes which can be abused

Powershell Options To Exploit:
```
-w hidden: This runs PowerShell without showing a window, so the user never sees anything happen on screen.
-ec (sme as "-EncodedCcmnand"): The command is written in Base64, a way of scrambling text so it isn't readable at a glance. This hides what it's really doing and can slip past simple detection tools.
IEX (...).DownloadString(...)	Fileless download-and-execute. The code never lands on disk.

/tn "WindowsUpdateCheck": This is the task name. It's chosen to look boring and official, so it blends in with the many real Windows Update tasks already on the system.

/ru "SYSTEM": This runs the task as SYSTEM, the most powerful account on Windows.

/tr (ta* run): This points to the exact stage2 .exe file that certutil downloaded in the previous task.
```
