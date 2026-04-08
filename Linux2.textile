
What is linux
-> Linux is a free , open-source operating system known for its flexibility, stability, and strong security.


Operating System - 
An operating system acts as an intermediary between the computer hardware and the user. 
It prevents the user from directly accessing the hardware and manages all system resources.

User
| 
Application
|
Operating System
|
Hardware


Different Operating systems (OS) -
Manage hardware and software, with major types including desktop (Windows, macOS, Linux)


Diff bw Windows and Linux
Linux - It is an open-source operating system.
Windows - It is not an open-source operating system.

Linux - Linux is free of cost.
Windows - Windows is paid and requires a license.


Linux distribution ,Types of distributions/versions
A Linux distribution is an operating system built on the Linux kernel, bundled with essential software, tools, and package managers, customized to serve different users like developers, enterprises, cybersecurity professionals, and general users.

distribution details are found in /etc/os-release.

Types -
Ubuntu - Easy installation, long-term support (LTS) versions, and a large software repository.
Kali Linux - It is specifically designed for cybersecurity tasks such as penetration testing, digital forensics
Debian - It is known for its stability and is often used as the base for other distros.
CentOS - It is based on Red Hat Enterprise Linux (RHEL) and is commonly used for server environments. It’s free and offers long-term stability, which is perfect for businesses and data centers.
Red Hat Enterprise Linux (RHEL): A commercial-grade distribution used for high-stability production servers and enterprise systems. - enterprise/paid version.


Kernel -
The kernel is the core of the Linux operating system that manages hardware resources and controls communication between software and hardware.

Check  kernel version -
uname -r: The quickest way to see just the kernel release number.
uname -a: Displays all system information, including the kernel version, hostname, and architecture.

Shell -
The shell is the command-line interface that allows users to communicate with the operating system by entering commands
.


Diff BW YUM and APT
YUM and APT are command-line package managers used to install, update, and remove software on Linux.

What is Package manager -
A package manager automates the process of installing, upgrading, configuring, and removing software packages.

YUM serving Red Hat-based systems (RHEL, CentOS, Fedora) using .rpm packages
APT serving Debian-based systems (Ubuntu, Debian) using .deb packages

Check installed packages 
packages contain executable programs, libraries, configuration files, and metadata required to run or support specific applications.

apt list --installed : This command lists all packages installed through APT.
rpm -qa : RedHat
yum list installed : list and manage installed packages efficiently.


------------------------------------------------------------------------------------------------------------------------------------------------------

COMMANDS 

ls - long list
ls : Listing files or directories.

ls -lt : list acc to time
ls -lrt : (In Reverse Order)
ls -a  : Show all files, including hidden (. files)

cd - Change Directory
cd dir - to change the directory
pwd - Show present working directory
mkdir dir - make directory

cat
cat file.txt  - Display file contents
cat file1.txt file2.txt > combined.txt - Combine multiple files into one
cat -n file.txt  -  print file content with line number
cat > newfile.txt  - Create a new file interactively
cat file1.txt >> file2.txt  - Append one file into another

Difference between more and cat command in Linux
cat - Displays the entire content instantly.
more - Displays content page-by-page.

more
more logfile.txt  - View a file page‑by‑page
Cat , less, vi ,nano  - to read files
Free -h 
head
head file.txt  - Display first 10 lines
head -5 file.txt  - Display first 5 lines
head -n -5 file.txt  - Display all lines except last N

tail
tail file.txt  - Display last 10 lines
tail -20 file.txt  -  Display last N lines
tail -f app.log  - Real‑time log monitoring 

touch
touch file.txt  - Create an empty file
touch -r source.txt target.txt  - Copy timestamp from another file
Uptime - uptime command shows how long the system has been running along with load information.

rm
rm file.txt  - Remove file
rm -i file.txt - Ask before every delete
rm -f file.txt  - Force delete
rm -rf mydir  -  Force remove directory


ifconfig - to check ip address

crontab
crontab -e - to edit/modify
crontab -l - to list


#! is called the shebang

/bin/bash tells the system:
Run this script using the Bash shell

set -e : add this in your shell script to run shell script in debug mode.

runtime command
bash -x script.sh   -- to run the script in debug mode

what is swap memory
Swap memory is disk space that we can use when the RAM is exhausted

sudoers files
This file controls which users or groups can run commands as root.

user‑management files
/etc/passwd  --> stores basic info about users  
( amisha:x:1001:1001:Amisha Chavhan:/home/amisha:/bin/bash)

/etc/shadow  -->stores the password and more details like expiry , aging ,locking 
 (amisha:$6$xyzHASH:19400:0:99999:7:::)

/etc/group  -->stores groups information, Which users belong to which group  
(developers:x:1002:amisha,shruti,samadhan)

what is the purpose of the /etc/fstab file?
-The /etc/fstab file contains information about file systems and their mount points, specifying how and where they should be mounted
	
 What is the purpose of the /etc/hosts file?
the /etc/hosts file maps hostnames to IP addresses, providing a way to associate names with IP addresses without using DNS.
	
managing users, groups
to create a user --> sudo useradd -m -G <group> <user>
-m
-G
to delete a user --> sudo userdel -r amisha
to create a group--> sudo groupadd developers
to delete a group --> sudo groupdel developers 
to change user password--> passwd
to change user password expiry information --> chage 

managing file permissions
chmod -R 421 filename/directory


managing file partitions
fdisk -l   --> list all partitions
lsblk   --> list block devices
mount /dev/sdb dirname  --> mounts a partition to a directory
umount   -->detached partition from a directory


managing services and processes
jobs -- to list running process
bg -- to list background process
fg -- to list foreground processes
ps -ef -- to see all processes
top --shows all running processes in interactive mode
free -h -- display the amount of free and used memory in the system
kill pid -- to kill  a process
kill -9 pid -- to forcefully kill the process
nice/renice -- to change the priority of the process
nice -n <nice value> <process name>  ex: nice -n 18 firefox


password less authentication
step 1: ssh-keygen  
  	~/.ssh/id_rsa        (private key)
	~/.ssh/id_rsa.pub    (public key)


step 2: Public key remote server var copy kara  
ssh-copy-id user@IP  
ssh-copy-id amisha@192.168.1.10

step 3: Test password‑less login
ssh amisha@192.168.1.10


scp command
scp -r filename user@ip:/dirpath/


networking commands
curl -l <url>
netstat -tuln -- to see which ports are currently listing on your machine
nslookup/dig -- troubleshoot DNS issue
ping -- to check connectivity bw servers


service management
systemctl start docker --> to start docker service
systemctl start service_name
systemctl stop service_name
systemctl restart service_name
systemctl status service_name
systemctl enable nginx ---> to enable a service

service service_name start
service service_name stop
service service_name restart
chkconfig nginx on ---> enable service at boot


Diff bw soft link and hard link
soft link: 
It is a shortcut/reference to the original file or directory
It stores the path of the original file
If the original file is deleted, the soft link breaks
ln -s filename link - Create symbolic link link to file

hard link: 
It is another name (reference) to the same inode as the original file
Both files are equal (no original or copy)
If the original file is deleted, the hard link still works
Works only for files (not directories)
ln original_file hardlink_name
