[txConsume.sh](../../blob/master/scripts/txConsumer.sh)

# Install DC/OS on Vagrant

For detail instructions see https://dcos.io/docs/1.7/administration/installing/local/ 

 1. Install vagrant
 2. Download DC/OS Installer
 3. Install DC/OS Vagrant

# Clone this repo 

Clone this repo for easy access to example config files and scripts.

```
//This is the location I will use in my sample commands below
$ cd ~/Documents/GitHub/demo-kafka-dcos 
$ git clone https://github.com/tonygilkerson/demo-kafka-dcos
```

 
```
$ vagrant up m1 a1 a2 a3 a4 p1 boot
```


# Kafka Setup

see:  https://dcos.io/docs/1.7/usage/tutorials/kafka/#install-kafka

use git bash and login to dcos CLI

```
 $ dcos auth login
```

To start a minimal cluster with a single broker, create a JSON options file named ```kafka-minimal.json``` :

```
{
    "brokers": {
	"count": 1,
	"mem": 512,
	"disk": 1000
    }
}
```


Install Kafka

```
tonyg@ADMINIB-H00357J MINGW64 ~/Documents/GitHub/demo-kafka-dcos/config (master)
$ dcos package install kafka --options=./kafka-minimal.json
```

After a few seconds you should see the following but it may take longer for the install to complete over the cluster.  To verify the install make sure the kafka task in marathon is healthy. 

```
$ dcos package install kafka --options=kafka-minimal.json
Installing Marathon app for package [kafka] version [1.0.9-0.10.0.0]
Installing CLI subcommand for package [kafka] version [1.0.9-0.10.0.0]
New command available: dcos kafka.exe
DC/OS Kafka Service is being installed.

        Documentation: https://docs.mesosphere.com/usage/services/kafka/
        Issues: https://docs.mesosphere.com/support/
```


#Create Topics

Open git bash and use DCOS CLI to create the kafka topics.  Notice the ` txq `  gets 10 partitions. This will allow us to scale up the consumer group on that queue and have up to 10 concurrent consumers.  That should make for a fun demo.   

```
$ dcos kafka topic create txq --partitions 10 --replication 1  
$ dcos kafka topic create storeq --partitions 1 --replication 1
$ dcos kafka topic create erp --partitions 1 --replication 1  
```

Use the new kafka subcommand ` connection ` to list the location of the broker and zookeeper. This will be needed for the produce and consume scripts later on.

```
$ dcos kafka connection
{
    "address": [
        "192.168.65.121:9729"
    ],
    "dns": [
        "broker-0.kafka.mesos:9729"
    ],
    "zookeeper": "master.mesos:2181/kafka"
}

```

#Install kafka-manager

```
tonyg@ADMINIB-H00357J MINGW64 ~/Documents/GitHub/demo-kafka-dcos/config (master)
$ dcos package install kafka-manager --options=./kafka-manager-config.json
```

Note zk must match the zookeeper value from above.  Also, 1024 memory is required, as a result I had to add memory to one of my agent nodes.  When I fist tried the install got stuck in the waiting state because of not enough resources. 

```
$ cat kafka-manager-config.json
{
  "service": {
    "name": "kafka-manager"
  },
  "kafka-manager": {
    "cpus": 1,
    "mem": 1024,
    "zk": "master.mesos:2181",  // must match kafka connection from above
    "instances": 1,
    "application_secret": "password"
  }
}
```

***

# Create producer and consumer apps

Before we get started let's verify that we can put\get messages on the ` txq ` and `storeq`. Do this work on the `m1.dcos` node

```
$ ssh vagrant@m1.dcos
[vagrant@m1 ~]$ 

```	
## adhock produce and consume
	
Run the following commands making sure you use the correct values for the broker-list and zookeeper host.
```
//place message on txq
$  docker run -it --rm mesosphere/kafka-client /bin/bash -c "echo Test TX Message | ./kafka-console-producer.sh --broker-list broker-0.kafka.mesos:9729 --topic txq;"

//read message from txq (best if done in seperate window)
$ docker run -it --rm  mesosphere/kafka-client /bin/bash -c "echo group.id=TxGroup > ./tx.consumer.properties; ./kafka-console-consumer.sh --zookeeper master.mesos:2181/kafka --topic txq --consumer.config ./tx.consumer.properties; "

//place message on storeq
$  docker run -it --rm mesosphere/kafka-client /bin/bash -c "echo Test Store Message | ./kafka-console-producer.sh --broker-list broker-0.kafka.mesos:9729 --topic storeq;"

//read message from storeq (best if done in seperate window)
$ docker run -it --rm  mesosphere/kafka-client /bin/bash -c "echo group.id=StoreGroup > ./store.consumer.properties; ./kafka-console-consumer.sh --zookeeper master.mesos:2181/kafka --topic storeq --consumer.config ./store.consumer.properties; "

	
//place multiple messages on txq (after you creat the txProduce.sh script below you will be able to do this
$ docker run -it --rm txproducer:v1 /bin/bash -c " ./txProducer.sh broker-0.kafka.mesos:9729 3"
	
```

## txProducer.sh

We are going to create a script that will create messages for the ` txq ` and then save that as a new docker image. We will do this manually for now, eventually I hope to replace this with a dockerfile build.  

Modify the base image
```
[vagrant@m1 ~]$ docker run -it mesosphere/kafka-client /bin/bash
```
Install vi
```	
root@20a0b92a0925:/bin# apt-get update; apt-get install vim
```

Create the txProducer.sh script
```
root@20a0b92a0925:/bin# vim txProducer.sh
root@20a0b92a0925:/bin# chmod +x txProducer.sh 
```

todo - see if you can link to this source.. 
~/Documents/GitHub/demo-kafka-dcos/script/txProducer.sh

```
#!/bin/bash

#
# $1 - broker-list
# $2 - number of messages to publish
#
# usage:
#  txProducer.sh broker-0.kafka.mesos:9729 3
#
for i in `seq 1 $2`; do

        cmd="echo 'Message ${i}' | ";
        cmd+="./kafka-console-producer.sh --broker-list ${1} --topic txq;";


        echo $cmd
        eval $cmd;


done;
```

commit the changes to create a new image:
```
[vagrant@m1 ~]$ docker commit -m "Add txProducer.sh" -a "Tony Gilkerson" 6d0d1c1df87c  txproducer:v1
```

to run it do something like this, in this example I am producing 10 orders:
```
$ docker run -it --rm txproducer:v1 /bin/bash -c " ./txProducer.sh broker-0.kafka.mesos:9729 3"
```	


***

## txConsumer.sh

We are going to create a script that will consume messages for the ` txq `, transform the messages and place the new transformed message on the ` storeq `.  After that we will save it as a new docker image. We will do this manually for now, eventually I hope to replace this with a dockerfile build.  

Modify the base image
```
[vagrant@m1 ~]$ docker run -it mesosphere/kafka-client /bin/bash
```
Install vi
```	
root@20a0b92a0925:/bin# apt-get update; apt-get install vim
```

Create the txProducer.sh script
```
root@20a0b92a0925:/bin# vim txConsumer.sh
root@20a0b92a0925:/bin# chmod +x txConsumer.sh 
```


[aegtodo txConsume.sh](demo-kafka-dcos/blob/master/scripts/txConsumer.sh)
todo - see if you can link to this source.. 
~/Documents/GitHub/demo-kafka-dcos/script/txConsume.sh

```
#!/bin/bash
#
# $1 - broker list
# $2 - zookeeper host
#
# usage
#   txConsumer broker-0.kafka.mesos:9729 master.mesos:2181/kafka
#

echo consuming from txq and producing to storeq now....;
echo group.id=TxGroup > ./tx.consumer.properties;


while true;
do
        ./kafka-console-consumer.sh \
                --zookeeper $2 \
                --topic txq \
                --consumer.config ./tx.consumer.properties \
                --max-messages 1 \
                > ./txConsumerIn.tmp;

        #
        # append something to the end so we know it has been through the translator process
        #
        while read m; do
                echo $m - TX > txConsumerOut.tmp
        done <txConsumerIn.tmp

        echo Produce message... `cat txConsumerOut.tmp`;
        cat txConsumerOut.tmp | ./kafka-console-producer.sh --broker-list $1 --topic storeq ;


        echo `date` - sleep for 1 second ZZZzzz...;
        sleep 1;
done;

```

Commit changes:
```	
[vagrant@m1 ~]$ docker commit -m "Add txConsume.sh" -a "Tony Gilkerson" 69efe71fa8a4 txconsumer:v1
```	

to run it do something like this:
```
$ docker run -it --rm txconsumer:v1 /bin/bash -c " ./txConsumer.sh broker-0.kafka.mesos:9729 master.mesos:2181/kafka"
```	

## txConsumer.sh v2

Modify v1 image to make a v2 image so I can demo upgrades.  Boy I really need to do a docker build instead :-)
```
[vagrant@m1 ~]$ docker run -it txconsumer:v1 /bin/bash
```
	
Modify the script:
```
root@20a0b92a0925:/bin# vim txConsumer.sh

…
 #echo $m - TX > txConsumerOut.tmp;
 echo $m - TXv2 > txConsumerOut.tmp;
	
…
	
```

Commit changes:
```
[vagrant@m1 ~]$ docker commit -m "update txConsume.sh" -a "Tony Gilkerson" 62f693e79a10 txconsumer:v2
```

to run it do something like this:
```
$ docker run -it --rm txconsumer:v2 /bin/bash -c "./txConsumer.sh broker-0.kafka.mesos:9729 master.mesos:2181/kafka"
```	

### Save the images

Save the docker images from the local repository on m1.dcos to a tar file
```
[vagrant@m1 ~]$ docker save txproducer:v1 > txproducerv1.tar
[vagrant@m1 ~]$ docker save txconsumer:v1 > txconsumerv1.tar
[vagrant@m1 ~]$ docker save txconsumer:v2 > txconsumerv2.tar

```

Copy the saved image from the m1.dcos VM to my laptop

```
tonyg@ADMINIB-H00357J MINGW64 /
$ cd

tonyg@ADMINIB-H00357J MINGW64 ~
$ mkdir dcos-saved-docker-images

tonyg@ADMINIB-H00357J MINGW64 ~
$ cd dcos-saved-docker-images/

tonyg@ADMINIB-H00357J MINGW64 ~/dcos-saved-docker-images
$ scp vagrant@m1.dcos:~/txproducerv1.tar ./
$ scp vagrant@m1.dcos:~/txconsumerv1.tar ./
$ scp vagrant@m1.dcos:~/txconsumerv2.tar ./
```

copy saved images from my laptop to each agent node
```
tonyg@ADMINIB-H00357J MINGW64 ~/dcos-saved-docker-images
$ cd ~/dcos-saved-docker-images
	
tonyg@ADMINIB-H00357J MINGW64 ~/dcos-saved-docker-images
$ scp *.tar vagrant@a1.dcos:~/
$ scp *.tar vagrant@a2.dcos:~/
$ scp *.tar vagrant@a3.dcos:~/
$ scp *.tar vagrant@a4.dcos:~/
$ scp *.tar vagrant@p1.dcos:~/
```	
ssh to each agent and load the saved images
```
tonyg@ADMINIB-H00357J MINGW64 /
$ ssh vagrant@a1.dcos
[vagrant@a1 ~]$ docker load < txconsumerv1.tar; docker load < txconsumerv2.tar;docker load < txproducerv1.tar; docker images | grep tx

#
# do for a1, a2, a3, a4 and p1
#
```

### Create marathon task:
```
{
  "id": "/txservice",
  "cmd": "./txConsumer.sh broker-0.kafka.mesos:9729 master.mesos:2181/kafka",
  "cpus": 1,
  "mem": 250,
  "disk": 0,
  "instances": 0,
  "constraints": [],
  "container": {
    "type": "DOCKER",
    "volumes": [],
    "docker": {
      "image": "txconsumer:v1",
      "network": "HOST",
      "privileged": false,
      "parameters": [],
      "forcePullImage": false
    }
  },
  "portDefinitions": [
    {
      "port": 10001,
      "protocol": "tcp",
      "labels": {}
    }
  ]
}
```
variation : hostname:CLUSTER:192.168.65.141


	
	


