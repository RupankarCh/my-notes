Every device sends its records inward to the SIEM in the middle, and the SIEM lines them up in one common format and stores them together so they can be compared. This gathering step is called log collection, or ingestion.Once the logs sit in one place, the SIEM correlates them and runs detection rules across them. A rule describes activity worth a person's attention, such as a sensitive system being accessed, sign-ins failing over and over, or a device reaching out to a destination it should not. When a rule matches, the SIEM raises an alert. A detection rule turns an event into an alert, and an analyst turns an alert into either an incident or a closed case.

That completes the vocabulary we will use:
- An alert is a signal that a rule has flagged selected activity for a person to check.
- An incident is a security problem that has been confirmed and needs handling.

An event is a single thing that happened on a device or network, such as a login, a file being opened or a connection being made.
A log is a stored record of one or more events.

Logs come from two broad kinds of source, and a good SOC watches both:

- Host sources are the devices themselves, the laptops, workstations and servers. SCHOOL-LAPTOP-03 recording a sign-in, or BANK-SERVER-01 recording a file access, are host logs.
- Network sources sit between devices and watch the traffic that passes, such as firewalls, proxies and Domain Name System (DNS) servers. TOWN-DNS-01 recording which addresses were looked up is a network log.
