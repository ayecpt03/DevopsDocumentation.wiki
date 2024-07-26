# Linux Commands: Comprehensive Guide
This README provides a broad overview of essential and useful Linux commands, categorized for various tasks, including system navigation, file management, system monitoring, network management, disk management, and more.<br/>

## Navigation 
**pwd**: Prints the current working directory.    
**ls** [options] [path]: Lists files and directories.<br/>
ls -l: Long format.<br/>
ls -a: Includes hidden files.<br/>
cd [directory]: Changes the current directory.<br/>
pushd [directory]: Adds a directory to the stack and changes to it.<br/>
popd: Pops the top directory from the stack and changes to it.<br/>
## File and Directory Operations
cp [source] [destination]: Copies files or directories.<br/>
mv [source] [destination]: Moves or renames files or directories.<br/>
rm [file/directory]: Removes files or directories.<br/>
rm -r [directory]: Recursive removal.<br/>
rm -f [file]: Force removal without prompts.<br/>
mkdir [directory]: Creates a new directory.<br/>
rmdir [directory]: Removes an empty directory.<br/>
ln [source] [destination]: Creates a link to a file or directory.<br/>
ln -s [source] [destination]: Creates a symbolic link.<br/>

## File Content and Editing
cat [file]: Displays the content of a file.<br/>
less [file]: Views file content page-by-page.<br/>
more [file]: Views file content with pagination.<br/>
head [file]: Shows the first few lines of a file.<br/>
tail [file]: Shows the last few lines of a file.<br/>
tail -f [file]: Follows the file and displays new lines.<br/>
nano [file]: Edits a file using the nano text editor.<br/>
vi [file]: Edits a file using the vi text editor.<br/>
vim [file]: Edits a file using the vim text editor.<br/>
find [path] -name [filename]: Searches for files by name.<br/>
grep [pattern] [file]: Searches for patterns within a file.<br/>
sed [options]: Stream editor for filtering and transforming text.<br/>
awk [options]: Pattern scanning and processing language.<br/>

## File Permissions
chmod [permissions] [file]: Changes file permissions.<br/>
chmod +x [file]: Adds execute permission.<br/>
chown [user]:[group] [file]: Changes file ownership.<br/>
chgrp [group] [file]: Changes group ownership of a file.<br/>

## System Information
top: Displays real-time system processes.<br/>
htop: Interactive process viewer (requires installation).<br/>
df -h: Shows disk space usage in human-readable format.<br/>
du -h [directory]: Displays disk usage of a directory.<br/>
free -h: Shows memory usage in human-readable format.<br/>
uname -a: Displays system information.<br/>
uptime: Shows how long the system has been running.<br/>
dmesg: Displays kernel ring buffer messages.<br/>
vmstat: Reports virtual memory statistics.<br/>
iostat: Reports CPU and I/O statistics.<br/>

## Process Management
ps aux: Lists all running processes.<br/>
top: Interactive process viewer.<br/>
htop: Interactive process viewer with a user-friendly interface.<br/>
kill [PID]: Terminates a process by PID.<br/>
killall [name]: Terminates processes by name.<br/>
pkill [name]: Kills processes by name with pattern matching.<br/>
xkill: Allows killing a window by clicking on it.<br/>
nohup [command]: Runs a command immune to hangups.<br/>
## Network
ping [host]: Checks connectivity to a host.<br/>
ifconfig: Displays network interface configurations (deprecated, use ip).<br/>
ip addr: Shows network interface information.<br/>
netstat: Shows network connections and routing tables.<br/>
ss: Utility to investigate sockets (more modern than netstat).<br/>
traceroute [host]: Traces the route packets take to a network host.<br/>
wget [url]: Downloads files from the web.<br/>
curl [url]: Transfers data from or to a server using various protocols.<br/>
ftp [host]: Connects to an FTP server.<br/>
ssh [user@host]: Connects to a remote server using SSH.<br/>
scp [source] [user@host:destination]: Copies files over SSH.<br/>
rsync [options] [source] [destination]: Synchronizes files and directories.<br/>

## Package Management
apt-get update: Updates package index (Debian-based systems).<br/>
apt-get upgrade: Upgrades installed packages (Debian-based systems).<br/>
apt-get install [package]: Installs a package (Debian-based systems).<br/>
yum update: Updates packages (Red Hat-based systems).<br/>
yum install [package]: Installs a package (Red Hat-based systems).<br/>
dnf install [package]: Installs a package (Fedora-based systems).<br/>
pacman -S [package]: Installs a package (Arch-based systems).<br/>
zypper install [package]: Installs a package (openSUSE-based systems).<br/>

## System Services
systemctl status [service]: Checks the status of a service.<br/>
systemctl start [service]: Starts a service.<br/>
systemctl stop [service]: Stops a service.<br/>
systemctl restart [service]: Restarts a service.<br/>
systemctl enable [service]: Enables a service to start on boot.<br/>
systemctl disable [service]: Disables a service from starting on boot.<br/>
service [service] start: Starts a service (older init systems).<br/>
service [service] stop: Stops a service (older init systems).<br/>

## User Management
useradd [username]: Adds a new user.<br/>
passwd [username]: Changes the password for a user.<br/>
usermod [options] [username]: Modifies a user account.<br/>
groupadd [groupname]: Adds a new group.<br/>
gpasswd -a [username] [groupname]: Adds a user to a group.<br/>
deluser [username]: Removes a user (Debian-based systems).<br/>
userdel [username]: Removes a user (Red Hat-based systems).<br/>

## Disk Management
fdisk -l: Lists disk partitions.<br/>
lsblk: Lists information about block devices.<br/>
parted: Tool for managing disk partitions.<br/>

## LVM Commands
### Physical Volume (PV) Management
pvcreate [device]: Initializes a device for use as a physical volume.<br/>
pvdisplay: Displays information about physical volumes.<br/>
pvresize [device]: Resizes a physical volume (e.g., after resizing a partition).<br/>

### Volume Group (VG) Management
vgcreate [vgname] [devices]: Creates a new volume group.<br/>
vgdisplay: Displays information about volume groups.<br/>
vgextend [vgname] [devices]: Adds physical volumes to an existing volume group.<br/>
vgreduce [vgname] [device]: Removes a physical volume from a volume group.<br/>
vgresize [vgname]: Resizes a volume group (if needed after resizing physical volumes).<br/>

### Logical Volume (LV) Management
lvcreate -n [lvname] -L [size] [vgname]: Creates a new logical volume.<br/>
lvdisplay: Displays information about logical volumes.<br/>
lvextend -L [+size] [lvname]: Increases the size of a logical volume.<br/>
lvreduce -L [-size] [lvname]: Decreases the size of a logical volume (use with caution).<br/>
lvremove [lvname]: Removes a logical volume.<br/>

### Filesystem Resizing
resize2fs [device]: Resizes an ext2/ext3/ext4 filesystem.<br/>
xfs_growfs [mountpoint]: Increases the size of an XFS filesystem.<br/>
btrfs filesystem resize [size] [mountpoint]: Resizes a Btrfs filesystem.<br/>

### Miscellaneous
alias [name]='[command]': Creates an alias for a command.<br/>
history: Shows the command history.<br/>
chmod +x [file]: Makes a file executable.<br/>
tar -cvf [archive.tar] [files]: Creates a tarball archive.<br/>
tar -xvf [archive.tar]: Extracts a tarball archive.<br/>
gzip [file]: Compresses a file using gzip.<br/>
gunzip [file.gz]: Decompresses a gzip file.<br/>
zip [archive.zip] [files]: Creates a zip archive.<br/>
unzip [archive.zip]: Extracts a zip archive.<br/>
crontab -e: Edits the cron table for scheduling tasks.<br/>
at [time]: Schedules a command to run at a specified time.<br/>
