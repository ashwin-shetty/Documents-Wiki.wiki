### Content
* [1. Create New User](#create-new-user)
* [2. Setup Java & WGET](#setup-java-8--wget)
* [3. Tomcat Server](#tomcat-server)
* [4. DNS & Host Name Change](#dns--host-name-change)
* [5. Add Machine to Active Directory](#add-machine-to-active-directory)
* [6. Docker Issues](#docker-issues)
* [7. Kerberos Command](#kerberos-command)


### Create New User
System IP : 11.0.16.51,
Existing username : 'ashu',
New User : 'monika'
 
#### 1. Login to CentOs from bash client (Git Bash)
```sh 
	ssh ashu@11.0.16.51
```
#### 2. Change user pemission to root access 
```sh 
	sudo su
```	
#### 3. Create User name and password
```sh 
# Create a user name
	adduser monika
# Setup password for created user
	passwd monika
```
####  4. Add user to 'root access or sudo' group
```sh 
# In CentOs root access group name is wheel
	usermod -aG wheel monika
```
#### 5. Test 
```sh
# This is switch user command 
su monika
# OR
# Login to bash with new user to validate 
ssh monika@11.0.16.51
```
### Setup Java 8 & WGET
#### 1. Install Java 8
```sh
# Install Java 8
sudo yum install java-1.8.0-openjdk.x86_64
# Check Java version 
java -version
```
#### 2. Install WGET
```sh
 sudo yum install wget
```
### Tomcat Server
#### 1. Prerequisite 
Install java and wget

#### 2. Create tomcat user
Tomcat server needs to have its own user to execute the server  
```sh
# Create a sub folder in 'opt'. 'opt' is a folder where we install all third part software's 
  sudo mkdir /opt/tomcat
# Create a group with name 'tomcat'
  sudo groupadd tomcat
# Create a user with name 'tomcat' with no login 
  sudo useradd -s /bin/nologin -g tomcat -d /opt/tomcat tomcat
```
 
#### 3. Download tomcat and folder creation 
```sh
# Download tomcat from server. Check for the link from browser
 wget https://apache.uib.no/tomcat/tomcat-9/v9.0.33/bin/apache-tomcat-9.0.33.tar.gz 
# Unzip the content to '/opt/tomcat' folder 
 sudo tar xf apache-tomcat-9*.tar.gz -C /opt/tomcat
```

#### 4. Create a soft link 
```sh
# Optional step it helps when we have to upgrade tomcat version 
 sudo ln -s /opt/tomcat/apache-tomcat-9.0.33 /opt/tomcat/latest
```
 
#### 5. Change the ownership of folders to tomcat and give execute permission to scripts in bin folder 
```sh 
# Change tomcat folder owner to 'tomcat' user
 sudo chown -RH tomcat: /opt/tomcat/latest
# Give executable permission to shell scripts inside bin folder 
 sudo sh -c 'chmod +x /opt/tomcat/latest/bin/*.sh'
```
 
#### 6. Setting up tomcat.service 
Create a tomcat.service file and make sure JAVA_HOME has a correct path
```service
[Unit]
Description=Tomcat 9 servlet container
After=network.target

[Service]
Type=forking

User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/jre"
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom -Djava.awt.headless=true"

Environment="CATALINA_BASE=/opt/tomcat/latest"
Environment="CATALINA_HOME=/opt/tomcat/latest"
Environment="CATALINA_PID=/opt/tomcat/latest/temp/tomcat.pid"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC"

ExecStart=/opt/tomcat/latest/bin/startup.sh
ExecStop=/opt/tomcat/latest/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
```
Shell Script commands
```sh 
# copy file to 'etc/systemd/system'
 cp /home/ashu/tomcat.service /etc/systemd/system/tomcat.service
# give permission to the file
 chmod -R 777 /etc/systemd/system/tomcat.service
# reload configuration
sudo systemctl daemon-reload
``` 
```sh 
# Test commands
# start tomcat
 sudo systemctl start tomcat
# status of tomcat
 sudo systemctl status tomcat
# stop tomcat
 sudo systemctl stop tomcat
 ```
#### 7. Enable Firewall
By Default centOs firewall is enabled. if so we need white list the port 
```sh 
# start tomcat
# white list port 8080 for tomcat
 sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp
# reload firewall config
 sudo firewall-cmd --reload
```
#### 8. Testing
```sh
# Type server IP and port in browser to access tomcat server home page 
 http://11.0.16.51:8080 #my IP
 http://[CENTOS_SERVER_IP]:8080
```
### DNS & Host Name Change
Add DNS and hostname to Machine
#### 1. Open nmtui
```sh
# nmtui command triggers GUI to change network related configuration
sudo nmtui 
```
#### 2. Edit Connection 
```sh
 Select 'Edit a Connection' in GUI and change the dns IP to same IP as of Active Directory
```
#### 3. Change host name
```sh 
 Select 'Set system hostname'
# here 'linux-ashu' is the hostname of my system 'example.local' is my windows active directory server name
linux-ashu.example.local
```
#### 4. Restart the hostnamed
```sh 
sudo systemctl restart systemd-hostnamed
```
5. Verify the change 
```sh 
hostname
```
### Add Machine to Active Directory
#### 1. Install modules
```sh 
yum install realmd sssd oddjob oddjob-mkhomedir samba-common-tools ntp ntpdate
```
#### 2. Join to Domain
```sh 
# 'example.local' is my windows active directory
# user1 is the Active Directory user name 
# We need to enter user1 credentials
realm join --user=user1 example.local
```
#### 3. Test AD Connectivity 
```sh 
# List the connection details of Active Directory
 realm list
```

#### 4.  Sync time with Active Directory 
```sh 
#'example.local' is my windows active directory name
ntpdate example.local
```
#### 5. Test Time
```sh 
# Display the local time compare with time of active directory
date
```
### Docker Issues
#### 1. Adding existing user to docker user group 
```sh 
# When new user is created user needs to be added to docker user group
# Check if group is already exist. if not then docker has not been installed
$ sudo groupadd docker
# Add the logged in user to docker group
$ sudo usermod -aG docker $USER
# newgrp command configures the group membership with which a user wil log in
$ newgrp docker
# test if added group works
$ docker ps
```

#### 2. Getting Inside Docker Container 
```sh 
docker exec -it <container_name> bash
docker exec -it <container_name> /bin/sh
#Check images
docker images
```

#### 3. Copy Image from one machine to another 
```sh 
 --- Copy image from one machine to another 
 --- Docker save image to tar
 docker save -o image/ad-images.tar ad:0.1
 
 --- Copy tar file to another machine and execute 
 docker load -i ad-images.tar
```


### Kerberos Command
#### 1. Kerberos Initialise
```sh
kinit -kt /usr/local/tomcat/conf/tomcat.keytab HTTP/myapp.example.local@EXAMPLE.LOCAL
```
#### 2. Kerberos Info about Tickets
```sh
 klist 
# OUTPUT
# Ticket cache: FILE:/tmp/krb5cc_0
# Default principal: HTTP/myapp.example.local@EXAMPLE.LOCAL

# Valid starting     Expires            Service principal
# 04/03/20 14:38:23  04/04/20 00:38:23  krbtgt/EXAMPLE.LOCAL@EXAMPLE.LOCAL
#         renew until 04/04/20 14:38:23
```
#### 3. Kerberos Check Encryption Used
```sh
 klist -kte
# OUTPUT
# Keytab name: FILE:/usr/local/tomcat/conf/tomcat.keytab
# KVNO Timestamp         Principal
# ---- ----------------- --------------------------------------------------------
#   0 01/01/70 00:00:00 HTTP/myapp.example.local@EXAMPLE.LOCAL (aes256-cts-hmac-sha1-96)
```

#### 4. Kerberos Check Principal name in keytab
```sh
[ashwin@linux-ashu conf]$ ktutil
ktutil:  read_kt tomcat.keytab
ktutil:  list
slot KVNO Principal
---- ---- ---------------------------------------------------------------------
   1    0 HTTP/myapp.example.local@EXAMPLE.LOCAL
   2    0 HTTP/myapp.example.local@EXAMPLE.LOCAL
   3    0 HTTP/myapp.example.local@EXAMPLE.LOCAL
   4    0 HTTP/myapp.example.local@EXAMPLE.LOCAL
   5    0 HTTP/myapp.example.local@EXAMPLE.LOCAL
```
#### 4. Kerberos Check port is Open via Bash
```sh
timeout 1 bash -c '</dev/tcp/example.local/389 && echo Port is open || echo Port is closed' || echo Connection timeout
```