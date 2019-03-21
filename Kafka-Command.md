## Kafka ##

**View Document** 
[https://kafka.apache.org/documentation/](Link URL)

## Kafka Config ##


```
#!sh

auto.offset.rest
```
**Description**
ค่า Default คือ lastest

1.  **lastest** เมื่อ Consumer Group join เข้าไป Topic จะรับ Message จาก Kafka เมื่อมี Message ใหม่เข้ามาตัว offset index ล่าสุดกรณีที่สร้าง topic partion มากกว่า Consumer Group Thead ตอนเริ่มแรกกรณีที่ partion ไม่มี message อยู่ อาจจะทำให้เกิด Message loss ได้ ต้องไปใช้ earliest

2.  **earliset** เมื่อ Consumer Group join ใหม่ เข้าไป Topic จะทำรับ message จาก offset index ตั้งแต่เริ่มต้น (เมื่อมีการ join group ใหม่) หลังจากนั้นก็จะทำการรับ Message เหมื่อน lastest

---

## Kafka Information ##
* **Kafka**

```
#!sh

# Kafka directory
cd /opt/kafka

# Log directory
cd /opt/kafka/logs

# Config directory
cd /opt/kafka/config

# Bin directory
cd /opt/kafka/bin

# Kafka service address
cat /lib/systemd/system/kafka.service 
```

* **Kafka Manager**

```
#!sh

# Directory
cd /opt/kafka-manager

# Start Service
sudo service kafka-manager start

# Check Service Status
sudo service kafka-manager status

# Restart Service
sudo service kafka-manager restart

# Stop Service
sudo service kafka-manager stop
```


---

## **COMMANDS**

## **Start**

```
#!shell

# Start kafka service
service kafka start

# Stop kafka service
service kafka stop

# Check status kafka service
service kafka status

# Start Kafka interactive
sudo /opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties

```


###**Topic**

```
#!shell

# Create Topic
/opt/kafka/bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 3 --topic authoriseMessage

# Check list all topic Kafka
/opt/kafka/bin/kafka-topics.sh --list --zookeeper localhost:2181

# Check Partition of Topic
/opt/kafka/bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic authoriseMessage

# Delete topic
/opt/kafka/bin/kafka-topics.sh --delete --zookeeper localhost:2181 --topic authoriseMessage


```


### **Producer** ###

```
#!shell
# Test producer for send message
/opt/kafka/bin/kafka-console-producer.sh --broker-list localhost:9092 --topic authoriseMessage

```



### **Consumer** ###

```
#!shell

# Test comsumer for describe
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic authoriseMessage --from-beginning

# Reset consumer offset
/opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group Consumer-Campaign --topic authoriseMessage --reset-offsets --to-earliest

# Describe consumer group
/opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group Consumer-Campaign --describe

# Get list consumer group
/opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list
```