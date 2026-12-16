# Topic 8: Samba File Sharing Configuration on RHEL

This guide documents the complete setup and testing workflow for **Samba (`SMB/CIFS`) File Sharing** across Linux and Windows clients, based on **Experiment 8** of the *Linux Network Service Management Lab*.

---

## 📋 Overview & Architecture

* **Server Hostname:** `sambaserver.bwu.com`
* **Workgroup:** `WORKGROUP`
* **Services Used:** `smb.service` (SMB file sharing & auth) and `nmb.service` (NetBIOS name resolution)
* **Share Types Configured:**
  1. **Anonymous / Guest Share (`/srv/samba/anonymous`):** Passwordless read/write access for guest users.
  2. **Authenticated Group Share (`/srv/samba/share`):** Restricted to members of `@securedgroup` with Samba credentials.

---

## 🛠️ Prerequisites

1. Deploy **3 VMs** (1 RHEL Samba Server, 1 RHEL Client, and 1 Windows Client) on the same network segment (e.g., NAT/Host-Only with static IPs and matching default gateway).
2. Configure a working `yum`/`dnf` repository on the Linux machines.
3. Set the hostname on the Samba server:
   ```bash
   hostnamectl set-hostname sambaserver.bwu.com
   ```
4. *(Optional)* Verify the Windows client's workgroup/domain via Command Prompt (`cmd`):
   ```cmd
   net config workstation
   ```

---

## 🚀 Step 1: Install Samba & Backup Default Config

Install the Samba server, common files, and client utilities, then back up the original configuration file:

```bash
yum install -y samba samba-common samba-client
cp /etc/samba/smb.conf /etc/samba/smb.conf.default
```

---

## 📂 Step 2: Configure Anonymous Guest Share

1. Create the shared directory, assign ownership and permissions, and apply the `samba_share_t` SELinux context:
   ```bash
   mkdir -p /srv/samba/anonymous
   chown -R nobody:nobody /srv/samba/anonymous/
   chmod -R 0777 /srv/samba/anonymous/
   chcon -t samba_share_t /srv/samba/anonymous/
   ls -ldZ /srv/samba/anonymous/
   ```

2. Edit `/etc/samba/smb.conf` (`vim /etc/samba/smb.conf`), replace the `[global]` section, and append the `[Anonymous]` share block:
   ```ini
   [global]
       workgroup = WORKGROUP
       server string = Samba Server %v
       netbios name = rhel8
       security = user
       map to guest = bad user
       dns proxy = no

   [Anonymous]
       path = /srv/samba/anonymous
       browsable = yes
       writable = yes
       guest ok = yes
       read only = no
   ```

3. Validate configuration syntax, allow Samba through `firewalld`, and start/enable `smb` and `nmb`:
   ```bash
   testparm
   firewall-cmd --add-service=samba --permanent
   firewall-cmd --reload
   systemctl enable --now smb.service
   systemctl enable --now nmb.service
   ```

4. **Test on Windows Client:**
   * Press `Win + R`, enter `\\<Server-IP>`, open the `Anonymous` share, and verify file creation.

---

## 🔐 Step 3: Configure Authenticated Group Share

1. Create a dedicated group (`securedgroup`) and user (`abc`), and set both Linux and Samba passwords:
   ```bash
   groupadd securedgroup
   useradd abc -G securedgroup
   passwd abc
   smbpasswd -a abc
   ```

2. Create `/srv/samba/share`, configure group ownership/permissions, and set the SELinux label:
   ```bash
   mkdir -p /srv/samba/share
   chown -R root:securedgroup /srv/samba/share/
   chmod -R 0770 /srv/samba/share/
   chcon -t samba_share_t /srv/samba/share/
   ```

3. Append the `[share]` block to `/etc/samba/smb.conf`:
   ```ini
   [share]
       path = /srv/samba/share
       valid users = @securedgroup
       guest ok = no
       browsable = yes
       writable = yes
   ```

4. Validate and restart Samba services:
   ```bash
   testparm
   systemctl restart smb.service nmb.service
   ```

---

## 💻 Step 4: Linux Client Configuration & Mounting

1. Install Samba client tools (and `cifs-utils` if not already installed):
   ```bash
   yum install -y samba-client cifs-utils
   ```

2. List available shares on the server as user `abc`:
   ```bash
   smbclient -L //<Server-IP> -U abc
   ```

3. Create a local mount point and mount the authenticated share using CIFS:
   ```bash
   mkdir -p /mnt/user
   mount -t cifs -o username=abc,password=abc //<Server-IP>/share /mnt/user/
   ```

4. Verify read/write access by creating a test file on the client and checking the server directory:
   ```bash
   # On Client:
   cd /mnt/user/
   echo "hello" > abcd.txt

   # On Server:
   ls -l /srv/samba/share/
   ```

---

## 🔑 Quick Troubleshooting Checklist

| Layer | Check / Command |
| :--- | :--- |
| **Syntax** | `testparm` |
| **Services** | `systemctl status smb nmb` |
| **SELinux** | `ls -ldZ /srv/samba/*` (must be `samba_share_t`) |
| **Firewall** | `firewall-cmd --list-services` (must include `samba`) |
| **Samba Users** | `pdbedit -L` (lists registered Samba accounts) |