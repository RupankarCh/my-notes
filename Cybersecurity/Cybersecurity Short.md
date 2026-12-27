Session Hijacking: Stealing a user’s session cookie to impersonate them without a password.

Backdoor Shell & Shellcode: Malicious code or scripts injected to gain unauthorized remote access.

Active Directory: A database used by IT teams to manage user access and permissions on a network.

SOC (Security Operations Center): A central team/unit monitoring and protecting an organization's IT security environment.

White Box vs. Black Box Testing: White box testers know everything about the system; black box testers act like external hackers with zero prior knowledge.

Scanning & Recon: Zombie scans, Nmap scripting engine, RST packets, vulnerability scanners, and content scanners used to map targets and find flaws.

SQL Injection: Injecting malicious database queries into input fields to steal or modify data.

Cyber Hackers (White, Black, Grey Hat, Script Kiddies, etc.): Classifications of hackers based on intent and skills (ethical vs. malicious).

CIA Triad: The core security model focusing on Confidentiality, Integrity, and Availability.

OWASP Framework: Best practices and standards for securing web applications.

OSINT: Open Source Intelligence gathering from public sources.

Post-Exploitation (Pivoting & Persistence): Moving across compromised networks and maintaining long-term access.

Typosquatting: a technique where attackers register domain names that look almost identical to legitimate ones to trick people into trusting them.

# Forensics
## **Files:**
A file type can be identified by It's Signature/Magic Bytes and Readable Marker
- Magic Bytes/File Signature: forensics tools reads very first few bytes of the file, a hidden signature called the magic bytes (sometimes called a "file signature").
- Readable Marker: If an attacker damages the signature then we can identify the file using the readable marker.

<img width="446" height="328" alt="Screenshot 2026-12-24 225747" src="https://github.com/user-attachments/assets/020fc2a4-360b-45c8-96f0-ae23fb842f4c" />

A hex editor lets you view and directly change the individual bytes of a file.

**Commands/Tools:**
file <suspect_file> (To identify the file type, if the system says data then it dont have any idea about the file type)
xxd <suspect_file> (To displays a file as raw hexadecimal on the left and any readable text on the right)
hexedit <suspect_file> (To Opening the Hex Editor)
exiftool <seized_photo.jpg> (To read all metadata)
strings <captured_image.jpg> (scans through a file's raw bytes and prints out anything that forms readable text)
binwalk <captured_image.jpg> (To searches through a file looking for the signatures of other files buried inside it)
unzip <captured_image.jpg> (To recover the zipped file, people sometimes hide a .zip archive inside a .jpg file)


## Log Inspection:

# Types of Malware (Malicious Software):
<img width="1183" height="477" alt="Screenshot 2026-12-24 145901" src="https://github.com/user-attachments/assets/79655280-7651-496c-b674-6580580fb95d" />

