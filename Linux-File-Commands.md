****Linux Log Search Commands****
 #### 1. Search Content with trailing first 10 and last 10 lines 
    grep -B 10 -A 10 -iw "Post_Code" /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out

 #### 2. Search only that line
    grep  -iw "Post_Code" /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out


 #### 3.Tailing Logs 
    tail -f /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out

 #### 4.Putting log to another file
    tail -f  /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out | tee filtered_output.txt

 #### 5. Searching in Entire Directory 
    grep  -iw "Post_Code" /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/*

 #### 6. Searching in Directory with File Name and Without File Extension  
    grep  -iw "Post_Code" /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.*

 #### 7. Searching in Directory with File Extension and Without File Name
    grep  -iw "Post_Code" /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/*.out
 
 #### 8. Logging all the line which does not contain  /192.168.1.1
    tail -f /u01/app/servers/logs/app.log | grep -v "/192.168.1.1"

 #### 9. Logging all the line which does not contain  /192.168.1.1 or com.ashu.app or Employee
    tail -f /u01/app/servers/logs/app.log | grep -Ev "/192.168.1.1|com.ashu.app|Employee"

 #### 10. Search and Replace 
    grep -rl "orginal-string"  --exclude=\*.{log,out} | xargs sed -i 's/orginal-string/replaced-string/g'

	