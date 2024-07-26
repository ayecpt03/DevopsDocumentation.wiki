`**# Linux Commands: Comprehensive Guide**`
This README provides a broad overview of essential and useful Linux commands, categorized for various tasks, including system navigation, file management, system monitoring, network management, disk management, and more.

**## Navigation**
pwd: Prints the current working directory.
ls [options] [path]: Lists files and directories.
ls -l: Long format.
ls -a: Includes hidden files.
cd [directory]: Changes the current directory.
pushd [directory]: Adds a directory to the stack and changes to it.
popd: Pops the top directory from the stack and changes to it.

**## File and Directory Operations**
cp [source] [destination]: Copies files or directories.
mv [source] [destination]: Moves or renames files or directories.
rm [file/directory]: Removes files or directories.
rm -r [directory]: Recursive removal.
rm -f [file]: Force removal without prompts.
mkdir [directory]: Creates a new directory.
rmdir [directory]: Removes an empty directory.
ln [source] [destination]: Creates a link to a file or directory.
ln -s [source] [destination]: Creates a symbolic link.

**## File Content and Editing**
cat [file]: Displays the content of a file.
less [file]: Views file content page-by-page.
more [file]: Views file content with pagination.
head [file]: Shows the first few lines of a file.
tail [file]: Shows the last few lines of a file.
tail -f [file]: Follows the file and displays new lines.
nano [file]: Edits a file using the nano text editor.
vi [file]: Edits a file using the vi text editor.
vim [file]: Edits a file using the vim text editor.
find [path] -name [filename]: Searches for files by name.
grep [pattern] [file]: Searches for patterns within a file.
sed [options]: Stream editor for filtering and transforming text.
awk [options]: Pattern scanning and processing language.

## **File Permissions**
chmod [permissions] [file]: Changes file permissions.
chmod +x [file]: Adds execute permission.
chown [user]:[group] [file]: Changes file ownership.
chgrp [group] [file]: Changes group ownership of a file.

## **System Information**
top: Displays real-time system processes.
htop: Interactive process viewer (requires installation).
df -h: Shows disk space usage in human-readable format.
du -h [directory]: Displays disk usage of a directory.
free -h: Shows memory usage in human-readable format.
uname -a: Displays system information.
uptime: Shows how long the system has been running.
dmesg: Displays kernel ring buffer messages.
vmstat: Reports virtual memory statistics.
iostat: Reports CPU and I/O statistics.

**## Process Management**
ps aux: Lists all running processes.
top: Interactive process viewer.
htop: Interactive process viewer with a user-friendly interface.
kill [PID]: Terminates a process by PID.
killall [name]: Terminates processes by name.
pkill [name]: Kills processes by name with pattern matching.
xkill: Allows killing a window by clicking on it.
nohup [command]: Runs a command immune to hangups.

## **Network**
ping [host]: Checks connectivity to a host.
ifconfig: Displays network interface configurations (deprecated, use ip).
ip addr: Shows network interface information.
netstat: Shows network connections and routing tables.
ss: Utility to investigate sockets (more modern than netstat).
traceroute [host]: Traces the route packets take to a network host.
wget [url]: Downloads files from the web.
curl [url]: Transfers data from or to a server using various protocols.
ftp [host]: Connects to an FTP server.
ssh [user@host]: Connects to a remote server using SSH.
scp [source] [user@host:destination]: Copies files over SSH.
rsync [options] [source] [destination]: Synchronizes files and directories.

**## Package Management**
apt-get update: Updates package index (Debian-based systems).
apt-get upgrade: Upgrades installed packages (Debian-based systems).
apt-get install [package]: Installs a package (Debian-based systems).
yum update: Updates packages (Red Hat-based systems).
yum install [package]: Installs a package (Red Hat-based systems).
dnf install [package]: Installs a package (Fedora-based systems).
pacman -S [package]: Installs a package (Arch-based systems).
zypper install [package]: Installs a package (openSUSE-based systems).

## **System Services**
systemctl status [service]: Checks the status of a service.
systemctl start [service]: Starts a service.
systemctl stop [service]: Stops a service.
systemctl restart [service]: Restarts a service.
systemctl enable [service]: Enables a service to start on boot.
systemctl disable [service]: Disables a service from starting on boot.
service [service] start: Starts a service (older init systems).
service [service] stop: Stops a service (older init systems).

**## User Management**
useradd [username]: Adds a new user.
passwd [username]: Changes the password for a user.
usermod [options] [username]: Modifies a user account.
groupadd [groupname]: Adds a new group.
gpasswd -a [username] [groupname]: Adds a user to a group.
deluser [username]: Removes a user (Debian-based systems).
userdel [username]: Removes a user (Red Hat-based systems).

## **Disk Management**
fdisk -l: Lists disk partitions.
lsblk: Lists information about block devices.
parted: Tool for managing disk partitions.

## **LVM Commands**

### Physical Volume (PV) Management
pvcreate [device]: Initializes a device for use as a physical volume.
pvdisplay: Displays information about physical volumes.
pvresize [device]: Resizes a physical volume (e.g., after resizing a partition).

### Volume Group (VG) Management
vgcreate [vgname] [devices]: Creates a new volume group.
vgdisplay: Displays information about volume groups.
vgextend [vgname] [devices]: Adds physical volumes to an existing volume group.
vgreduce [vgname] [device]: Removes a physical volume from a volume group.
vgresize [vgname]: Resizes a volume group (if needed after resizing physical volumes).

### Logical Volume (LV) Management
lvcreate -n [lvname] -L [size] [vgname]: Creates a new logical volume.
lvdisplay: Displays information about logical volumes.
lvextend -L [+size] [lvname]: Increases the size of a logical volume.
lvreduce -L [-size] [lvname]: Decreases the size of a logical volume (use with caution).
lvremove [lvname]: Removes a logical volume.

### Filesystem Resizing
resize2fs [device]: Resizes an ext2/ext3/ext4 filesystem.
xfs_growfs [mountpoint]: Increases the size of an XFS filesystem.
btrfs filesystem resize [size] [mountpoint]: Resizes a Btrfs filesystem.

## Miscellaneous
alias [name]='[command]': Creates an alias for a command.
history: Shows the command history.
chmod +x [file]: Makes a file executable.
tar -cvf [archive.tar] [files]: Creates a tarball archive.
tar -xvf [archive.tar]: Extracts a tarball archive.
gzip [file]: Compresses a file using gzip.
gunzip [file.gz]: Decompresses a gzip file.
zip [archive.zip] [files]: Creates a zip archive.
unzip [archive.zip]: Extracts a zip archive.
crontab -e: Edits the cron table for scheduling tasks.
at [time]: Schedules a command to run at a specified time.
