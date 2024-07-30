# Linux Commands Cheat Sheet
This README provides a comprehensive guide to essential Linux commands for various tasks, including basic CLI usage, file system operations, process management, package management, bash scripting, and disk management.<br/>

## Basic CLI Commands
ls: Lists directory contents.<br/>
cd [directory]: Changes the current directory.<br/>
pwd: Prints the current working directory.<br/>
mkdir [directory]: Creates a new directory.<br/>
rmdir [directory]: Removes an empty directory.<br/>
rm [file]: Deletes a file.<br/>
rm -r [directory]: Deletes a directory and its contents.<br/>
cp [source] [destination]: Copies a file or directory.<br/>
mv [source] [destination]: Moves or renames a file or directory.<br/>
touch [file]: Creates an empty file or updates the timestamp of an existing file.<br/>
cat [file]: Displays the content of a file.<br/>
less [file]: Views the content of a file one page at a time.<br/>
head [file]: Displays the first few lines of a file.<br/>
tail [file]: Displays the last few lines of a file.<br/>
find [directory] -name [pattern]: Searches for files in a directory hierarchy.<br/>
grep [pattern] [file]: Searches for a pattern within a file.<br/>
man [command]: Displays the manual page for a command.<br/>
history: Shows the command history.<br/>
## File System
df -h: Displays disk space usage in a human-readable format.<br/>
du -sh [directory]: Shows the disk usage of a directory.<br/>
lsblk: Lists information about block devices.<br/>
mount [device] [mount-point]: Mounts a filesystem.<br/>
umount [mount-point]: Unmounts a filesystem.<br/>
chmod [permissions] [file]: Changes file permissions.<br/>
chown [user]:[group] [file]: Changes file ownership.<br/>
ln -s [target] [link]: Creates a symbolic link.<br/>
blkid: Displays information about available block devices.<br/>
fsck [device]: Checks and repairs a filesystem.<br/>
## Disk Management
fdisk -l: Lists all available disks and their partitions.<br/>
parted [device]: A partitioning tool for creating, deleting, resizing, and managing disk partitions.<br/>
pvcreate [device]: Initializes a physical volume for LVM.<br/>
vgcreate [vg-name] [pv-name]: Creates a volume group from one or more physical volumes.<br/>
lvcreate -n [lv-name] -L [size] [vg-name]: Creates a logical volume within a volume group.<br/>
lvextend -L +[size] [lv-name]: Extends the size of a logical volume.<br/>
lvdisplay: Displays information about logical volumes.<br/>
vgdisplay: Displays information about volume groups.<br/>
pvdisplay: Displays information about physical volumes.<br/>
resize2fs [device]: Resizes a filesystem (used with ext2/3/4 filesystems).<br/>
mkfs.ext4 [device]: Creates an ext4 filesystem on a device.<br/>
mkfs.xfs [device]: Creates an XFS filesystem on a device.<br/>
## Process Management
ps: Displays a snapshot of current processes.<br/>
top: Shows a real-time view of system processes.<br/>
htop: An interactive process viewer (requires installation).<br/>
kill [pid]: Sends a signal to terminate a process.<br/>
kill -9 [pid]: Forcefully kills a process.<br/>
pkill [process-name]: Kills processes by name.<br/>
pgrep [pattern]: Searches for processes by name or pattern.<br/>
jobs: Lists jobs running in the background.<br/>
bg [job-id]: Resumes a background job.<br/>
fg [job-id]: Brings a background job to the foreground.<br/>
nice [command]: Starts a process with a specified priority.<br/>
renice [priority] [pid]: Changes the priority of an existing process.<br/>
## Package Management
### Debian-based (e.g., Ubuntu)
sudo apt update: Updates the list of available packages.<br/>
sudo apt upgrade: Upgrades installed packages to the latest version.<br/>
sudo apt install [package]: Installs a package.<br/>
sudo apt remove [package]: Removes a package.<br/>
sudo apt purge [package]: Removes a package and its configuration files.<br/>
apt list --installed: Lists all installed packages.<br/>
apt search [package]: Searches for a package.<br/>
### Red Hat-based (e.g., CentOS, Fedora)
sudo yum update: Updates the list of available packages.<br/>
sudo yum upgrade: Upgrades installed packages to the latest version.<br/>
sudo yum install [package]: Installs a package.<br/>
sudo yum remove [package]: Removes a package.<br/>
yum list installed: Lists all installed packages.<br/>
yum search [package]: Searches for a package.<br/>
## General
rpm -q [package]: Queries if a package is installed (RPM-based systems).<br/>
dpkg -l: Lists installed packages (Debian-based systems).<br/>
## Bash Scripting
#!/bin/bash: Shebang line to specify the script interpreter.<br/>
echo [text]: Prints text to the terminal.<br/>
read [variable]: Reads input from the user into a variable.<br/>
if [condition]; then ... fi: Conditional statement.<br/>
for [variable] in [list]; do ... done: Looping construct.<br/>
while [condition]; do ... done: Looping construct.<br/>
function [name] { ... }: Defines a function.<br/>
$?: Checks the exit status of the last command.<br/>
grep [pattern] [file]: Searches for a pattern within a file.<br/>
sed 's/[old]/[new]/g' [file]: Replaces text in a file.<br/>
awk '{print $1}' [file]: Processes and analyzes text files.<br/>
crontab -e: Edits the cron jobs for scheduling tasks.<br/>
chmod +x [script.sh]: Makes a script executable.<br/>

Kernel
Role: The core of the Linux operating system, managing system resources and communication between hardware and software.

Key Commands:

uname -r - Display the kernel version.
dmesg - Print kernel and boot messages.
lsmod - List loaded kernel modules.
/proc - Access kernel and process information.
Filesystem Hierarchy
Structure: Understanding the Linux directory structure is crucial for navigation and management.

Key Directories:

/ - Root directory.
/home - User home directories.
/etc - Configuration files.
/var - Variable data (logs, mail, etc.).
/tmp - Temporary files.
/usr - User binaries and libraries.
Key Commands:

df - Display filesystem disk space usage.
du - Estimate file and directory space usage.
ls - List directory contents.
find - Search for files and directories.
mount - Mount filesystems.
Package Management
Role: Installing, updating, and removing software packages.

Debian/Ubuntu:

apt-get install <package> - Install a package.
apt-get update - Update package index.
apt-get upgrade - Upgrade installed packages.
dpkg -i <package.deb> - Install a package from a .deb file.
RHEL/CentOS:

yum install <package> - Install a package.
yum update - Update all packages.
yum remove <package> - Remove a package.
rpm -i <package.rpm> - Install a package from an .rpm file.
User and Group Management
Role: Managing user accounts and permissions.

Key Commands:

useradd <username> - Add a new user.
usermod <options> - Modify a user account.
userdel <username> - Delete a user account.
groupadd <groupname> - Add a new group.
passwd <username> - Change user password.
chage - Change user password expiry information.
id <username> - Display user ID and group ID.
groups <username> - List groups a user belongs to.
File Permissions and Ownership
Role: Controlling access to files and directories.

Key Commands:

chmod <permissions> <file> - Change file permissions.
chown <owner>:<group> <file> - Change file ownership.
chgrp <group> <file> - Change file group ownership.
umask - Set default file creation permissions.
Networking
Role: Configuring and managing network interfaces and services.

Key Commands:

ifconfig/ip addr - Display or configure network interfaces.
netstat/ss - Network statistics and connections.
ping <host> - Test network connectivity.
traceroute <host> - Trace route to a network host.
route/ip route - Display or modify the IP routing table.
nmcli - Command-line tool for NetworkManager.
/etc/network/interfaces (Debian) or /etc/sysconfig/network-scripts/ (Red Hat) - Network configuration files.
System Monitoring and Performance
Role: Monitoring system performance and resource usage.

Key Commands:

top/htop - Display system processes and resource usage.
vmstat - Report virtual memory statistics.
iostat - Report CPU and I/O statistics.
sar - Collect, report, or save system activity information.
free - Display memory usage.
ps - Report process status.
uptime - Show how long the system has been running.
Service Management
Role: Managing system services and daemons.

Key Commands:

systemctl - Control the systemd system and service manager.
service <service> start|stop|restart - Manage services (SysV init).
journalctl - Query and display logs from systemd.
Log Management
Role: Monitoring and analyzing system logs.

Key Commands:

tail -f <logfile> - View live log file updates.
less <logfile> - View log file content.
grep <pattern> <logfile> - Search for patterns in log files.
logrotate - Manage log file rotation and compression.
Security
Role: Securing the system from unauthorized access and threats.

Key Components:

iptables/nftables - Manage firewall rules.
firewalld - Manage firewall with zones.
SELinux/AppArmor - Security modules for mandatory access control.
ssh - Secure Shell for remote access.
sudo - Execute commands with superuser privileges.
fail2ban - Protect against brute-force attacks.
Backup and Recovery
Role: Ensuring data is backed up and can be restored.

Key Commands and Tools:

rsync - Synchronize files and directories.
tar - Archive files and directories.
cron - Schedule periodic backups.
Backup utilities (e.g., Bacula, Amanda) - Manage and automate backups.
Automation and Scripting
Role: Automating routine tasks and managing system configurations.

Key Tools:

Shell Scripting: Write scripts in bash, sh for automation.
Configuration Management Tools: Use Ansible, Puppet, or Chef for managing configurations.
cron - Schedule tasks and scripts.
Package Compilation and Management
Role: Building and managing software from source code.

Key Commands:

make - Build executable programs and libraries from source code.
gcc - GNU Compiler Collection for compiling code.
configure - Prepare source code for compilation.
automake - Generate Makefile.in from Makefile.am.
Virtualization and Containers
Role: Managing virtual machines and containerized applications.

Key Tools:

Virtualization: Use KVM, VirtualBox for managing virtual machines.
Containers: Use Docker for containerized applications.
Orchestration: Use Kubernetes for managing container clusters.
System Configuration
Role: Configuring system settings and services.

Key Files:

/etc/fstab - Static information about filesystems.
/etc/hostname - System hostname configuration.
/etc/resolv.conf - DNS resolver configuration.
This document provides an overview of critical aspects of Linux system administration. For more detailed information, please refer to the official documentation or man pages for each command and tool.
