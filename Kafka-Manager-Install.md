## **Step 1. Install Java** ##

Requiment Ram 2G up

Kafka is written in Java and Scala and requires jre 1.7 and above to run it. In this step, we will ensure Java is installed.


```
#!command ubuntu
sudo apt-get update
sudo apt-get install default-jdk
```

## **Step 2. Install scala** ##

```
#!command ubuntu
sudo apt-get install scala
```


## **Step 3. Install git** ##

Install git for clone git file in github

```
#!command ubuntu
sudo apt-get install git
```

## **Step 4. Install unzip** ##

Install unzip for unzip file build

```
#!command ubuntu
sudo apt-get install unzip
```

## **Step 5. Install Yahoo's Kafka Manager** ##

Refer page : [Yahoo's Kafka Manager](https://github.com/yahoo/kafka-manager)

```
#!command ubuntu
mkdir kafka-manager
cd kafka-manager
```

Command Git

```
#!command git
git clone https://github.com/yahoo/kafka-manager.git
cd kafka-manager
```

Build Kafka-manager

```
#!command ubuntu
./sbt clean dist
```

Wait for download finished ...........

* Change Config file build kafka-manager for build have error
Changing in build.sbt -Xmax-classfile-name form 240 to 140 or a bit lower should solve the problem.

```
#!command ubuntu
nano build.sbt
./sbt clean dist
```

## **Step 6. Setup Kafka-manager for use** ##

unzip & move file

```
#!command ubuntu
cd kafka-manager/kafka-manager/target/universal/

unzip kafka-manager-1.3.3.23.zip

mv kafka-manager-1.3.3.23 kafka-manager

sudo mv kafka-manager /opt/
 
```

run test kafka-manager

```
#!command ubuntu
cd /opt/kafka-manager/
./bin/kafka-manager -Dkafka-manager.zkhosts="localhost:2181"

```

## **Step 7. Launching Kafka-manager as a service on startup** ##

In order to launch Kafka-manager as a service on Ubuntu 16.04, we will create a unit file describing the service.

For this, we will create a unit file in /etc/systemd/system directory

```
#!command ubuntu
sudo nano /etc/systemd/system/kafka-manager.service
```

```
#!config
[Unit]
Description=Kafka Manager
After=network.target

[Install]
WantedBy=multi-user.target

[Service]
ExecStart=/opt/kafka-manager/bin/kafka-manager -Dkafka-manager.zkhosts="localhost:2181" 
Type=simple

```

When multiple cluster zookeeper

```
#!config
[Unit]
Description=Kafka Manager
After=network.target

[Install]
WantedBy=multi-user.target

[Service]
ExecStart=/opt/kafka-manager/bin/kafka-manager -Dkafka-manager.zkhosts="localhost:2181,192.168.1.152:2181,,192.168.1.149:2181" 
Type=simple

```


Start the newly created service

```
#!command ubuntu
sudo systemctl start kafka-manager.service
```

Next we will enable the service so that it auto starts on bootup

```
#!command ubuntu
sudo systemctl enable kafka-manager.service
```

Check status of the service by

```
#!command ubuntu
sudo systemctl status kafka-manager.service
```