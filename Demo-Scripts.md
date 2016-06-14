# hello world service

Let's start with a hello world service just get introduced to mesos and marathon UI

* this is something like a mini VM running Linux centos
* the command is a few bash commands that endlessly loops and prints the time
* use this to show how tasks are created, deployed and monitored (use nodes UI to view logs)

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

