Kafka get list of Topics

1. Connect to the docker kafka use kafka and zoo keeper ip
	 docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -e HOST_IP=localhost:9092 -e ZK=localhost:2181 -i -t wurstmeister/kafka /bin/bash

2. find -name "kafka-topics.sh"

3. go to the location

4. Command for list of topics 
	 kafka-topics.sh --list --zookeeper localhost:2181

5. Command to delete the topic 
	 kafka-topics.sh --zookeeper localhost:2181 --delete --topic <topic_name>