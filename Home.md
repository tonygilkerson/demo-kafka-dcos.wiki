Welcome to the demo-kafka-dcos wiki!

***

![flow 1](https://raw.githubusercontent.com/tonygilkerson/demo-kafka-dcos/master/images/demo-kafka-demo-flow1.PNG)

For this demo I am going to show a hypothetical order processing flow. 
 
1. An order is created sent via web service
2. The _Edge Service_ accepts the orders over the internet and places them in a _tx-queue_
3. The _Tx Service_ consumes the orders from the _tx-queue_, transforms them and places the results on a downstream queue

The demo will be focused on deploying, scaling, monitoring and upgrading the _Tx Service_

***

[Demo-Setup](Demo-Setup)





***

example "[test](../blob/master/images/<source code>)"
