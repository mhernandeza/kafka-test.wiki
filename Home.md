#Apache Kafka - Distributed Streaming Platform

Apache Kafka lets you publish and subscribe to streams of records, including a fault-tolerant storage of those messages so that information is not lost while being communicated. It allows live processing of data, as well as temporary storage and processing when consumers become active. 

- It is used for 2 kinds of application:
1. Get data between systems or applications. 
2. Applications that react to streams of data.

It runs as a cluster in one or several servers. It stores **records** (messages) in different categories called **topics**. Each *record* contains a **key**, a **value**, and a **timestamp**. There are 4 core APIs to work with Kafka on Java:
1. **Producer**: Publishes streams of records to various topics.
2. **Consumer**: Subscribes applications to topics and process it's streams. 
3. **Streams**: Live processing of streams consuming from different topics and outputting to different topics.
4. **Connector**: Building and runninh producers and consumers that connect Kafka topics to existing apps or systems (databases).

###Topics
A topic is an abstraction for a stream of records, basically a way of cathegorizing them. It can have 0..N subscribers and/or consumers. Records can be retained by Kafka following a given policy, performance is constant regardless of the data size that is stored. Nevertheless, ideally, Kafka won't be used as a storage system since its purpose is speeding up the transmision of data, not its storage. For each topic, Kafka stores a partitioned log.

The logs are partitioned so that the topics can be big, and can be stored in a distributed manner. Furthermore, partitions are replicated between servers. There will be 1 lead server with reading and writing (R/W) permissions and multiple followers. 

###Producers
Producers publish data to topics. The producer can decide to which partition to write; by default, it does this in a round-robin manner to keep the balance between the amount of information contained in each partition. 


###Consumers
Consumers usually belong to a **consumer group**. Whenever a topic gets consumed, the records will be consumed in a balanced manner by that consumer group. If the topic *one* has 4 partitions and is consumed by the consumer group *group-one* which contains 4 consumers, then each consumer will get records from each partition. If the group had 2 consumers then each consumer would get records from 2 partitions. 

---
###Additional learning resources
In order to get more details from what was summarized in these notes I recommend the following resources:

1. [Kafka Documentation](https://kafka.apache.org/intro): Basically from where I summarized this little introduction.
2. [Kafka Quickstart](https://kafka.apache.org/quickstart) - I do recommend you follow it before implementing any Kafka code on Java. It gives you a good idea of producers, consumers, replications, and partitions. Also, its the introduction to setting up your Zookeeper and Kafka servers.
3. Some YouTube videos: 	 
- [What is Apache Kafka?](https://www.youtube.com/watch?v=mAgmwHHR6xY)
- [How does Apache Kafka work?](https://www.youtube.com/watch?v=EiWsPd6JDoo) 
- [Apache Kafka Use Cases](https://www.youtube.com/watch?v=4IqDrNVhtqE)

###Implementing your Java Producer and Consumer
If you followed the quickstart now you have an appropriate environment to implement a Kafka consumer and producer on Java. If you didn't follow it, follow [it](https://kafka.apache.org/quickstart). Remember, Kafka uses Zookeeper to manage it's tasks, so before you run any sort of consumer or producer you first have to be sure you can run both a Zookeeper server and (at least) a kafka server. I recommend running first a single producer on Java, and consuming it from the temrinal. Then, running a consumer on Java, and producing the messages from the terminal. Finally, you might also want to run the overall program contained in [this](https://github.com/mhernandeza/kafka-test) repository which lets you run a producer and a couple of consumers simultaneously.
