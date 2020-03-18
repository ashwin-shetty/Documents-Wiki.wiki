#### Dockerized Kafka

1. **Connect to the docker kafka use kafka and zoo keeper ip**
```sh
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -e HOST_IP=localhost:9092 -e ZK=localhost:2181 -i -t wurstmeister/kafka /bin/bash
```

2. **Find file and go to it's directory**
```sh
cd $(find -name "kafka-topics.sh" | sed 's|/[^/]*$||')
```

3. **List of topics**
```sh
kafka-topics.sh --list --zookeeper localhost:2181
```

4. **Delete the topic**
```sh	 
kafka-topics.sh --zookeeper localhost:2181 --delete --topic <topic_name>
```
Note : if localhost:2181 doesn't work then use zookeeper server IP