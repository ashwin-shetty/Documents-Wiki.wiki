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

 #### 7. Command to run Tomcat and map to local Computer Port
    docker run -it --rm -p 8888:8080 tomcat:8.0

 #### 8. Command to get the Tomcat Docker IP to access tomcat in browser 
    docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' tender_joliot
 ###### Note : tender_joliot is the Container Name, We can also use container id.

 #### 9. Command to run multiple Instance of Tomcat Server and map to local Computer Port
    docker run -it --rm -p 8888:8080 --name devTomcat tomcat:8.0
    docker run -it --rm -p 8889:8080 --name qaTomcat tomcat:8.0
 ###### Note : devTomcat and qaTomcat are container name and First instance is mapped 8888 port and second one to 8889 port
#### 10. Command to stop Docker Container
docker stop dreamy_pike
#### 11. Command to remove Docker Container
docker rm dreamy_pikecon
###### Note : We need to stop container before removing it. Stop and Remove can have parameter as Container Id or Container Name
****Docker SpringBoot HelloWorld****
 #### 1. Clone GIT SpringBoot Repository Project in Eclipse or IntelliJ IDE
     git clone https://github.com/spring-guides/gs-spring-boot-docker.git
 #### 2. Excecute Below Command
     mvn clean
     mvn install dockerfile:build
###### Note : Use Java 8 for compiling application, Java 10 throws error like "Caused by: java.lang.ClassNotFoundException: javax.activation.DataSource"

#### Docker Compose Remove unused Containers
     docker-compose rm -svf

