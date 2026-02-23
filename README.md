# 🐧 RedHat Linux & EC2 Administration Cheat Sheet
A comprehensive guide for managing RedHat Linux instances, covering everything from basic file operations to advanced system administration and networking.

---

## 🚀 Quick Start: Access & System Info
### Root Access
* `sudo -i` / `sudo su -` / `sudo -s`: Switch to the root user.
* `logout` / `Ctrl + D`: Exit current session or root.

### Identity & OS Details
* `whoami`: Display current username.
* `hostname`: Show server name.
* `hostnamectl set-hostname <name>`: Change server name permanently.
* `cat /etc/os-release`: Check OS version and flavor.

---

## 📂 File & Directory Operations
### Navigation & Listing
* `pwd`: Print working directory.
* `ls`: List files.
    * `-l`: Long format (permissions/owners).
    * `-a`: Show hidden files.
    * `-ltr`: Sort by time (reverse).
* `cd ..`: Go back one directory.
* `cd ~` or `cd`: Return to home directory.

### Management
* `touch file{1..10}`: Create multiple empty files.
* `mkdir -p dir1/dir2`: Create nested directories.
* `cp -r <src> <dest>`: Copy directories recursively.
* `mv <old> <new>`: Rename or move files.
* `rm -rf <file/dir>`: Forcefully remove files or directories.

---

## 🔍 Text Processing & Viewing
### Viewing Content
* `cat -n <file>`: View file with line numbers.
* `head -n 5 <file>`: Show first 5 lines.
* `tail -n 5 <file>`: Show last 5 lines.
* `more <file>`: View content page by page.

### Searching & Filtering
* `grep -i "word" <file>`: Search for text (case-insensitive).
* `sort -r <file> | uniq`: Sort in reverse and remove duplicates.
* `awk -F , '{print $2}' file.csv`: Extract specific columns from CSVs.
* `sed -i 's/old/new/g' <file>`: Search and replace text globally in-place.

---

## 🛠️ Permissions & Ownership


Permissions are calculated as: **Read (4), Write (2), Execute (1)**.

| Command | Description |
| :--- | :--- |
| `chmod 777 <file>` | Full access for everyone. |
| `chmod 755 <file>` | Full for owner; Read/Execute for others. |
| `chmod 400 <key.pem>` | Secure read-only access for SSH keys. |
| `chown user:group <file>`| Change owner and group of a file. |

---

## ⚙️ System Monitoring & Management
### Processes
* `ps aux | grep <process>`: Find specific running processes.
* `top`: Live system resource monitor.
* `kill -9 <PID>`: Force terminate a process.
* `systemctl <start|stop|restart|status> <service>`: Manage system services (e.g., nginx).

### Storage & Hardware
* `df -h`: Check disk space (human-readable).
* `free -h`: Check RAM usage.
* `lscpu`: View CPU architecture info.
* `lsblk`: List block devices/disks.

---

## 📦 Package Management (YUM/DNF)
* `yum install <package> -y`: Install software without prompts.
* `yum remove <package>`: Uninstall software.
* `rpm -qa | grep <word>`: List installed packages matching a keyword.
* `dnf list installed`: List all installed applications.

---

## 🌐 Networking & File Transfer
### Troubleshooting
* `ip addr` / `ifconfig`: Display network interfaces.
* `ping <host>`: Check network connectivity.
* `netstat -tuln`: Show all listening ports.
* `telnet <IP> <Port>`: Check if a specific port is open.

### Data Transfer
* `wget <URL>`: Download files from the web.
* `curl -I <URL>`: Check HTTP headers.
* **SCP (Secure Copy):**
  ```bash
  # Copy file from local to remote EC2
  scp -i MyKey.pem localfile.txt ec2-user@<Public-IP>:/tmp/
