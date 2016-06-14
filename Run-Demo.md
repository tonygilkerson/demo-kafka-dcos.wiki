# Create TX Srevice

Create the txservice task in marathon. Be sure to replace the broker and zookeepr names to match the 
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
> variation on constraints : hostname:CLUSTER:192.168.65.141

# Fire up some console windows

First we need to get the hostname for the kafka broker and zookeeper by running the kafka connections command.  Make notes of the actual values for `<broker:port>` and `<zk:port>` they will be used below.


```
$  dcos kafka connection
{
    "address": [
        "192.168.65.131:9491"
    ],
    "dns": [
        "broker-0.kafka.mesos:9491"
    ],
    "zookeeper": "master.mesos:2181/kafka"
}

```

### Producer
open a git Bash console window and set the background to blue, ssh to m1.dcos and run the following
```
$ ssh vagrant@m1.dcos
$ [vagrant@m1 ~]$ docker run -it --rm txproducer:v1 /bin/bash -c " ./txProducer.sh broker-0.kafka.mesos:9729 3"

```

###Consumer
open a second git Bash console window and set the background to red, ssh to m1.dcos and run the following
```
$ ssh vagrant@m1.dcos
$ [vagrant@m1 ~]$ docker run -it --rm  mesosphere/kafka-client /bin/bash -c "echo group.id=StoreGroup > ./store.consumer.properties; ./kafka-console-consumer.sh --zookeeper master.mesos:2181/kafka --topic storeq --consumer.config ./store.consumer.properties; "
```

***

# Demo - Scale up for high Volume

* with the txService suspended
* publish 25 messages to the txq
* scale txService to 1
* time how long it takes to process all 25
* note the txService is designed to process one message a second 
* scale txService to 0, publish 25 messages to the txq
* scale txService to 3
* now we should get linear growth!
* repeat again with larger scale for more affect...


***

# hello world service

use the hello world service to play around with the scheduler and get introduced to mesos and marathon UI

* this is something like a mini VM running Linux centos
* the command specifies a few bash commands that endlessly loops and prints the time
* use this to show how tasks are created, deployed and monitored 

```
{
  "id": "aegecho",
  "cmd": "while true; do echo hi the time is `date`; sleep 3; done",
  "cpus": 0.02,
  "mem": 10,
  "disk": 0,
  "instances": 1,
  "container": {
    "type": "DOCKER",
    "docker": {
      "image": "centos:7",
      "network": "HOST"
    }
  }
}
```

