# Create TX Srevice

Create the txservice task in marathon. Be sure to replace the broker and zookeepr names to matche the 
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

variation on constraints : hostname:CLUSTER:192.168.65.141

# Fire up some console windows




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

