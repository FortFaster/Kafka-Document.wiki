## **Step 1. Install Java** ##

Kafka is written in Java and Scala and requires jre 1.7 and above to run it. In this step, we will ensure Java is installed.


```
#!command ubuntu
sudo apt-get update
sudo apt-get install default-jre
sudo apt-get install default-jdk
```

## **Step 2. Install Zookeeper** ##

ZooKeeper is a centralized service for maintaining configuration information, naming, providing distributed synchronization, and providing group services. Kafka uses Zookeeper for maintaining heart beats of its nodes, maintain configuration, and most importantly to elect leaders.

```
#!command ubuntu
sudo apt-get install zookeeperd
```

we will now check if Zookeeper is alive and if it’s OK 😛

```
#!command ubuntu
telnet localhost 2181
```
at Telnet prompt, we will enter
```
#!command ubuntu
ruok
```
(are you okay) if it’s all okay it will end telnet session and reply with

## **Step 3. Create a service User for Kafka** ##

As Kafka is a network application creating a non sudo user specifically for Kafka minimizes the risk if the machine is to be compromised.

```
#!command ubuntu
sudo adduser --system --no-create-home --disabled-password --disabled-login kafka
```

## **Step 4. Installing Kafka** ##

Download Kafka

```
#!command ubuntu
cd ~
wget "http://www-eu.apache.org/dist/kafka/1.0.2/kafka_2.12-1.0.2.tgz"
```
Optionally check the integrity of the downloaded file

```
#!command ubuntu
curl http://kafka.apache.org/KEYS | gpg --import
wget http://www-eu.apache.org/dist/kafka/1.0.2/kafka_2.12-1.0.2.tgz.asc
gpg --verify kafka_2.12-1.0.2.tgz.asc kafka_2.12-1.0.2.tgz
```
Create a directory for extracting Kafka

```
#!command ubuntu
sudo mkdir /opt/kafka
sudo tar -xvzf kafka_2.12-1.0.2.tgz --directory /opt/kafka/ --strip-components 1
```

Optionally delete Kafka tarball and .asc file

```
#!command ubuntu
rm -rf kafka_2.12-1.0.2.tgz kafka_2.12-1.0.2.tgz.asc
```

## **Step 5. Configuring Kafka Server** ##

Kafka persists data to disk so we will now make a directory for it.

```
#!command ubuntu
sudo mkdir /var/lib/kafka
sudo mkdir /var/lib/kafka/data
```

open /opt/kafka/config/server.properties in your favourite editor.

```
#!command ubuntu
sudo nano /opt/kafka/config/server.properties
```

By default, Kafka doesn’t allow us to delete topics. 
To be able to delete topics, add line follow image

```
#!command ubuntu
delete.topic.enable = true
```
next, we will change log directory

```
#!command ubuntu
log.dirs=/var/lib/kafka/data
```

Kafka auto-deletes oldest logs after a particular time period or after logs reach a certain size. To adjust it according to the time change the line below

```
#!command ubuntu
log.retention.hours=168  #other accepted keys are(log.retention.ms, log.retention.minutes) 
```
Or according to disk size.

```
#!command ubuntu
log.retention.bytes=104857600
```

## **Step 6. Ensure Permission of Directories** ##

First, we will ensure kafka user which we created at 3rd step has permission to all of the Kafka related directories.

```
#!command ubuntu
sudo chown -R kafka:nogroup /opt/kafka
sudo chown -R kafka:nogroup /var/lib/kafka
```

## **Step 7. Testing installation** ##

In a terminal start a kafka server

```
#!command ubuntu
sudo /opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties
```

New terminal
In another terminal create a topic

```
#!command ubuntu
/opt/kafka/bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic testTopic
```

List all topics with the command below and it will print test the topic we just created

```
#!command ubuntu
/opt/kafka/bin/kafka-topics.sh --list --zookeeper localhost:2181
```

Let’s start publishing messages on test topic

```
#!command ubuntu
/opt/kafka/bin/kafka-console-producer.sh --broker-list localhost:9092 --topic testTopic
```

We will now create a subscriber on test topic and listen from the beginning of the topic.

```
#!command ubuntu
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic testTopic --from-beginning
```

## **Step 8. Launching Kafka as a service on startup** ##

In order to launch Kafka as a service on Ubuntu 16.04, we will create a unit file describing the service.

For this, we will create a unit file in /etc/systemd/system directory

```
#!command ubuntu
sudo nano /etc/systemd/system/kafka.service
```

```
#!config
[Unit]
Description=High-available, distributed message broker
After=network.target
[Service]
User=kafka
ExecStart=/opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties
[Install]
WantedBy=multi-user.target
```

Start the newly created service

```
#!command ubuntu
sudo systemctl start kafka.service
```

Next we will enable the service so that it auto starts on bootup

```
#!command ubuntu
sudo systemctl enable kafka.service
```

Check status of the service by

```
#!command ubuntu
sudo systemctl status kafka.service
```

เกิดถ้าไม่สามารถ start service kafka ได้ให้ให้สิทธิ ไฟล์ดังนี้

```
#!command ubuntu
sudo chown -R kafka:nogroup /opt/kafka/logs
sudo chown -R kafka:nogroup /var/lib/kafka
sudo systemctl restart kafka.service
sudo systemctl status kafka.service
```

## **Step 9. Setting up multi-node cluster** ##

Although Kafka can run on a single node, we can run it on multiple nodes for data redundancy and accidentally failover.

For ease of understanding let’s assume the first node we installed in is

```
#!command ubuntu
node-1 with ip 192.xxx.x.xxx
```
And nodes we will install next is  

```
#!command ubuntu
node-2 with ip 192.xxx.x.xxx
node-3 with ip 192.xxx.x.xxx
```
For setting up a multi-node cluster we will first follow step 1 through step 5 and in step 5 with other settings in

```
#!command ubuntu
sudo nano /opt/kafka/config/server.properties 
```

We will change the following settings.

broker.id should be unique for each node in the cluster.

```
#!command ubuntu
for node-2 broker.id=1
for node-3 broker.id=2
```

change zookeeper.connect value to have such that it lists all zookeeper hosts with port

```
#!command ubuntu
zookeeper.connect=10.0.0.1:2181,10.0.0.2:2181,10.0.0.3:2181
```
![Screenshot from 2019-03-18 11-26-19.png](https://bitbucket.org/repo/akEgkRM/images/2046567997-Screenshot%20from%202019-03-18%2011-26-19.png)

Note: Although Zookeeper is not required on every node it’s a good practice

We will also require changing zookeeper settings in

```
#!command ubuntu
sudo nano /etc/zookeeper/conf/zoo.cfg
```

to mention all the nodes of zookeeper

```
#!command ubuntu
server.0=192.xxx.x.xxx:2181:2181
server.1=192.xxx.x.xxx:2181:2181
server.2=192.xxx.x.xxx:2181:2181
```
![Screenshot from 2019-03-18 11-31-05.png](https://bitbucket.org/repo/akEgkRM/images/2213891075-Screenshot%20from%202019-03-18%2011-31-05.png)

Restart zookeeper

```
#!command ubuntu
sudo systemctl restart zookeeper.service
sudo systemctl restart kafka.service
```

When Error
Clean data
To delete manually:

Shutdown the cluster
Clean kafka log dir (specified by the log.dir attribute in kafka config file ) as well the zookeeper data
Restart the cluster
For any given topic what you can do is

Stop kafka
Clean kafka log specific to partition, kafka stores its log file in a format of "logDir/topic-partition" so for a topic named "MyTopic" the log for partition id 0 will be stored in /tmp/kafka-logs/MyTopic-0 where /tmp/kafka-logs is specified by the log.dir attribute
Restart kafka 

```
#!command ubuntu
sudo rm -rf /var/lib/kafka/data
sudo systemctl restart kafka.service
```