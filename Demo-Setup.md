# Install DC/OS on Vagrant

For detail instructions see https://dcos.io/docs/1.7/administration/installing/local/ 

 1. Install vagrant
 2. Download DC/OS Installer
 3. Install DC/OS Vagrant
 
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
$ dcos package install kafka --options=kafka-minimal.json
```




