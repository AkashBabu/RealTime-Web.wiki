# Welcome to the RealTime-Web wiki!

### RoadMap

* [x] Setup AMQP on any of the PIs and connect it to Public MQTT Broker over a `Unique` Topic
* [x] Create a echo server for all mqtt Topics (after `Unique` topic)
* Implement a client over Web Sockets to provide an interface similar to http, but over Mqtt
* Check for compatibility with different browsers
* Create Mqtt Web (Alternative for HTTP Web)
* Connect it for Different Public Brokers
* Create a DNS for Mqtt, which tells u where to find the Server (The broker address, Server is currently connected to) and connect to the same broker. 
* By that way anybody can host their own server globally, like say on a Raspberry pi, etc.
