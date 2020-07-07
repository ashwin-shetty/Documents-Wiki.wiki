
****Linux Basic Commands****

#### 1. Check Linux Version : 
```sh 
cat /etc/system-release 

cat /etc/os-release
```
#### 2. Word count : 
```sh  
wc /etc/system-release
Output :  1  5 38 /etc/system-release 
(1 is number of lines(-l), 5 is number of words(-w) and 38 is number of characts(-c))
``` 

#### 3. Check current date 
```sh
 date 		
Add date  : date --date "40 days" (days, months, years)
Subtract date : date --date "40 days ago"
```
	
#### 4. Check Calender  
```sh
cal (cal -h for other options in calendeer)
cal 12 1992 (Calender for a 12th December 1992)
```
#### 5. To use Phython in shell for scripts and calculator  
```sh 
python   
 To exit python shell use exit() or ctrl+ D
``` 
#### 6. clear screan
```sh 
Ctrl + L or clear 
```

#### 7. tty : terminal you have connected to
``` 
tty  
```
#### 8. passing argument for ls : 
```sh 
ls -l $(tty) . tty is the argument. 
```

#### 9. Update operating system
```sh 
yum update 
```

#### 10. install multiple software with space in between
```sh 
yum install -y redhat-lsb-core net-tools 
``` 

#### 11. install group of tools 
```sh 
yum groupinstall -y "Development Tools"  
yum groupinstall -y "X Window System" "MATE Desktop" 
``` 

#### 12. Path of the Directory 
```sh 
 echo $PWD
``` 

#### 13. Go to Home
```sh
cd -
```
 ### Weblogic Domain Log File Location
    /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out	