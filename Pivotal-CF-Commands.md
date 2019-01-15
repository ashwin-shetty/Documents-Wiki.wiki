[Contents](#)
 1.   [Basic Commands](#1--command-to-push-application-without-starting-it)
 1.   [Log Commands](#2-command-to-log-command)

### 1. Basic Commands
#### 1.  Command to push application without starting it  
    cf push appName -p ./app-0.01.snapshot.jar -m 512M --random-route --no-start 
 ###### push is used deploy application
 ###### -p is path of application 
 ###### --random-route to specify  route automatically
 ###### --no-start  Not to start application by default
	

### 2. Log Commands
#### 2. Command to log command
	 cf logs  appName
	
#### 3. Command to grep particular word in log
	 cf logs appName | grep "API\Cell"

#### 4. Command to Start Application
	 cf start appName
	
#### 5. Scaling Application Vertically 
	 cf  scale appName -m 1G
	Note : Earlier Container is destroyed and new container with 1 GB is created. For MB -m 512M
	
#### 6. Scaling Application Horizontally
	 cf scale appName articulate  -i   3 
	  Note : here 3 instance is created  without downtime they can be differentiated with Container Address and Cell    Address. 
	
#### 7.  Audit Trail of Application
	 cf events appName 
	Note : It will give application History regarding health of Application and other events
	
#### 8. Get info about Application
	 cf app appName
	
#### 9. Getting details of Market Place
	 cf m
	 
#### 10. Getting or Provisioning  MySQL Database 
	cf create-service p-mysql 100mb-dev attendee-mysql
	 Note : p-mysql is service name, 100mb-dev is plan name, attendee-mysql is database name
	
#### 11. Binding Services to Application
	 cf bind-service attendee-service attendee-mysql
	 Note : bind-service is command, attendee-service is application Name, attendee-mysql is the service which is binding (MySQL database in this case) . If service is not working then run cf restage appName Command  or  cf restart 
	
#### 12. Get Environment  variables set for the applications
	 cf env attendee-service
	Note  : attendee-service is application name
	
#### 13. Creating user provided Services
	 i.  cf create-user-provided-service attendee-service -p uri
	Then url> http://attendee-service.pivotal.io
	Note : create-user-provided-service is the command, attendee-service is the service name 
	In url give the application url from cf-apps 
	ii.  cf  bind-service appName attendee-service
	iii. cf restart appName
	
	
#### 14. Pivotal Search a Command 
	 cf | grep manifest
	Note : It will search all commands starting with manifest
	
#### 15. Creating manifest 
	cf create-app-manifest attendee-service -p ./manifest.yml
	It will create the file. You can look at the content by using command
	 cat manifest.yml 
	
#### 16. Info about space like url, org and space
	 cf t 
	
#### 17. To check security level of the space 
	 cf security-groups
	
#### 18. Application Autoscaler, Performance Monitor, and Metrics: Application AutoscalerTo Give Security info based on group name
	cf security-groups all_open
	 
#### 19. Application Autoscaler, Performance Monitor, and Metrics: Application Autoscaler
	cf m -s Service -> will give details of the specific service
	
#### 20. Application Autoscaler, Performance Monitor, and Metrics: Application Autoscaler
        cf apps -> Gives details of all applications running
	cf push -> used to deploy application

#### 21. Buildpacks and Service Brokers: Buildpack
        cf push -b -> used to deploy application with build pack specified
	cf buildpacks -> get list of build packs


#### 22.Buildpacks and Service Brokers: Buildpack - Recap
	cf restart empApps -> restart the applications

#### 23. Command used to get information endpoint,user,org and space
       cf t