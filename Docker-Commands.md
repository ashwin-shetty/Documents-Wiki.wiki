****Docker Commands****
 #### 1. Command to install Docker
    sudo apt -get install docker-ce

 #### 2. Command to Login Sudo user to avoid access denied error
    sudo usermod -a -G $USER

 #### 3. Command to Login to Docker Hub
    docker login

 #### 4. Command to create Hello World Program in Docker
    docker run hello-world
 ###### Note : Create Docker account in Docker hub to run this command
 
 #### 5. Command to check all the running dockers and its state,id and other info
    docker ps

 #### 6. Command to run Tomcat Container
    docker run -it --rm tomcat:8.0

 #### 7. Command to run Tomcat Container and map to Computer Port
    docker run -it --rm -p 8888:8080 tomcat:8.0

 #### 8. Command to get the Tomcat Docker IP to access tomcat in browser 
    docker inspect tender_joliot | grep "IPAddress"
 ###### Note : tender_joliot is the Container Name, We can also use container id.