### Content
* [1. Install Docker](#docker-installation)
* [2. Basic Commands](#basic-commands)
* [3. Docker Tomcat](#docker-tomcat)
* [*. Docker Commands](#docker-commands)
* [*. Spring Boot](#springBoot-helloWorld)
* [*. Docker Compose](#docker-compose-remove-unused-containers)



### Docker Installation
 ###### Note : Create Docker account in Docker hub to access public repository
 #### 1. Install Docker
    sudo apt -get install docker-ce

 #### 2. Add user to group
    sudo usermod -a -G $USER

 #### 3. Login with Docker Hub Credentials
    docker login

 #### 4. Test Docker 'hello world'
    docker run hello-world

### Basic Commands

#### 1. Info about Containers & Images
```sh 
   #  Running docker image 
    docker ps
   # Saved images
    docker images
```
#### 2. Stop and remove Container
```sh 
   # Stop 
    docker stop dreamy_pike
   # Remove 
    docker rm dreamy_pike 
   // dreamy_pike is a container name and can be replaced with id
```  

### Docker Tomcat
 #### 1. Run Tomcat Container
```sh 
   # 1.Single Container 
	docker run -it --rm tomcat:8.0
   # 2. Single Container mapped to local computer port 
	docker run -it --rm -p 8888:8080 tomcat:8.0
   # 3. Multiple Instance and mapped to different local Port
        docker run -it --rm -p 8888:8080 --name devTomcat tomcat:8.0
        docker run -it --rm -p 8889:8080 --name qaTomcat tomcat:8.0
```
###### Note : devTomcat and qaTomcat are container name and first instance is mapped 8888 |and second one to 8889 port 


### Docker Commands

 #### 1. Get IP of the Container 
    docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' tender_joliot
 ###### Note : tender_joliot is the Container Name, We can also use container id.

### SpringBoot HelloWorld
 #### 1. Clone GIT SpringBoot Repository Project in Eclipse or IntelliJ IDE
     git clone https://github.com/spring-guides/gs-spring-boot-docker.git
 #### 2. Excecute Below Command
     mvn clean
     mvn install dockerfile:build
###### Note : Use Java 8 for compiling application, Java 10 throws error like "Caused by: java.lang.ClassNotFoundException: javax.activation.DataSource"

#### Docker Compose Remove unused Containers
     docker-compose rm -svf

