****Linux Custom Shortcut****

1. Open the .bashsrc file
 vi  ~/.bashrc
 
2. add the command in the file append with new line at the end of the last content of the file and save and exit

	E.g., : 
	`alias dcu='docker-compose up -d'`

      E.g., : With parameter. (search hello)
        `search() { grep -r -n "" --exclude=\*.{log*,out*}; }`

3. Execute file (Make sure of there is space between "." and "~/.bashrc")
		 `. ~/.bashrc`

4. Check the command in our current case `"dcu"`

****Linux Basic Commands****

#### 1. Check Linux Version : 
``` 
cat /etc/system-release 
```
#### 2. Word count : 
```  
wc /etc/system-release
Output :  1  5 38 /etc/system-release 
(1 is number of lines(-l), 5 is number of words(-w) and 38 is number of characts(-c))
``` 

#### 3. Check current date 
```
 date 		
Add date  : date --date "40 days" (days, months, years)
Subtract date : date --date "40 days ago"
```
	
#### 4. Check Calender  
```
cal (cal -h for other options in calendeer)
cal 12 1992 (Calender for a 12th December 1992)
```
#### 5. To use Phython in shell for scripts and calculator  
``` python   
 To exit python shell use exit() or ctrl+ D
``` 
#### 6. clear screan
``` 
Ctrl + L or clear 
```

#### 7. tty : terminal you have connected to
``` 
tty  
```
#### 8. passing argument for ls : 
``` 
ls *l $(tty) . tty is the argument. 
```

#### 9. Update operating system
``` 
yum update 
```

#### 10. install multiple software with space in between
``` 
yum install -y redhat-lsb-core net-tools 
``` 

#### 11. install group of tools 
``` 
yum groupinstall -y "Development Tools"  
yum groupinstall -y "X Window System" "MATE Desktop" 
``` 

#### 12. Path of the Directory 
``` 
 echo $PWD
``` 

****Linux Log Search Commands****
 #### 1. Content with trailing first 10 and last 10 lines 
    grep -B 10 -A 10 -iw "Post_Code" /logs/application.out

 #### 2. Exact line
    grep  -iw "Post_Code" /logs/application.out


 #### 3. Tailing Logs 
    tail -f /logs/application.out

 #### 4. Copy result to another file
    tail -f  /logs/application.out | tee filtered_output.txt

 #### 5. All Files in Directory 
    grep  -iw "Post_Code" /logs/*

 #### 6. File Name without File Extension  
    grep  -iw "Post_Code" /logs/application.*

 #### 7. File extension without File name
    grep  -iw "Post_Code" /logs/*.out
 
 #### 8. All the line which does not contain  /192.168.1.1
    tail -f /logs/app.log | grep -v "/192.168.1.1"

 #### 9. All the line which does not contain  /192.168.1.1 or com.ashu.app or Employee
    tail -f /logs/app.log | grep -Ev "/192.168.1.1|com.ashu.app|Employee"

 #### 10. Search and Replace 
    grep -rl "orginal-string"  --exclude=\*.{log,out} | xargs sed -i 's/orginal-string/replaced-string/g'

 ### Weblogic Domain Log File Location
    /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out	