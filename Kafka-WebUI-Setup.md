docker-compose.yml file for Kaka WebUI
```yml
version: "3.2"
services:
  kafka-webview:
    image: sourcelaborg/kafka-webview:latest
    container_name: kafka-webview
    ports:
      - "8081:8080" #here 8080 docker port is mapped to 8081 port of local machine
    volumes:
      - ./data:/app/data #folder name 'data' is created to persist application data

```