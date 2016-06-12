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



