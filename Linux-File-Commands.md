
****Linux Basic Commands****
### Content
* [1. Basics ](#Basics)
* [2. Update & Install](#2-update--install)
* [3. Folder & file List](#3-folder--file-list)
* [4. Date & Calendar](#4-date--calendar)
* [5. Word count](#5-word-count-)
* [6. To use Phython](#6-to-use-phython)
* [7. Short Cut for SSH](#7-short-cut-for-ssh)
* [8. Check File Size](#8-check-file-list-size)
* [9. Check port is Open via Bash](#9-check-port-is-open-via-bash)


####  Basics 
```sh 
# Linux Version
 cat /etc/system-release 
 cat /etc/os-release

# Path of current Directory 
 echo $PWD
 pwd

# Go to Home Directory
 cd -

# Clear screan
 Ctrl + L or clear 

# Terminal Connected
 tty

```

#### 2. Update & Install
```sh 
# Update Operating System
yum update 

# Install multiple Software with space in between
yum install -y redhat-lsb-core net-tools 

# Uninstall group of tools 
yum groupinstall -y "Development Tools"  
yum groupinstall -y "X Window System" "MATE Desktop" 
```

#### 3. Folder & file List 
```sh
# Check Folder Size
du -hs folername

# Filter Filename from the list
ls -d ashw*

# Passing argument to ls
```sh 
ls -l $(tty)  [tty is the argument] 
```

#### 4. Date & Calendar  
```sh
 date 		
# Add date  : date --date "40 days" (days, months, years)
# Subtract date : date --date "40 days ago"

cal (cal -h for other options in calendeer)
cal 12 1992 (Calender for 12th month of 1992)

```

#### 5. Word count : 
```sh  
wc /etc/system-release
Output :  1  5 38 /etc/system-release 
(1 is number of lines(-l), 5 is number of words(-w) and 38 is number of characts(-c))
``` 

#### 6. To use Phython
```sh 
python   
 To exit python shell use exit() or ctrl+ D
``` 
#### 7. Short Cut for SSH
```sh 
 vi ~/.ssh/config
-- 
  Host local-centos-1
       Hostname 192.168.1.2
       User dev
--
``` 

#### 8. Check File List Size
```sh 
[root@linux-ashu ~]# du -sh /home/* | sort -h
0       /home/dev
5.9G    /home/ashwin
``` 

#### 9. Check port is Open via Bash
```sh
timeout 1 bash -c '</dev/tcp/example.local/389 && echo Port is open || echo Port is closed' || echo Connection timeout

# timeout 1 bash -c '</dev/tcp/{ip-address}/{port} && echo Port is open || echo Port is closed' || echo Connection timeout
```


 ### Weblogic Domain Log File Location
    /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out	