
****Linux Basic Commands****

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

#### 6. To use Phython in shell for scripts and calculator  
```sh 
python   
 To exit python shell use exit() or ctrl+ D
``` 
#### 6. Short Cut for SSH
```sh 
 vi ~/.ssh/config
-- 
  Host local-centos-1
       Hostname 192.168.1.2
       User dev
--
``` 




 ### Weblogic Domain Log File Location
    /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out	