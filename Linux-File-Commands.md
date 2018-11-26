****Linux Log Search Commands****
 #### 1. Search Content with trailing first 10 and last 10 lines 
    grep -B 10 -A 10 -iw "Post_Code" /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out

 #### 2. Search only that line
    grep  -iw "Post_Code" /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out


 #### 3.Tailing Logs 
    tail -f /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out

 #### 4.Putting log to another file
    tail -f  /u01/app/oracle/fusion/user_projects/domains/qaserver/servers/clustername/logs/application.out | tee filtered_output.txt