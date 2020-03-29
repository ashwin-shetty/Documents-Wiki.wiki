### Content
* [1. Create New User](#create-new-user)
* [2. Setup Java & WGET](#setup-java-8--wget)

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