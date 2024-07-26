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
