# create cluster

todo say how to setup the cluster, something like:

 1. install vagrant <include link>
 2. install virtualbox <include link>
 
```
$ vagrant up m1 a1 a2 a3 a4 p1 boot
```

***


# kafka setup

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

Install the Kafka cluster
```
$ dcos package install kafka --options=kafka-minimal.json
```



