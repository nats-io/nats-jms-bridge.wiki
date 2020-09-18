To extend the spring boot application, you need the following dependencies. 
	
#### pom.xml 

```xml
                <dependency>
			<groupId>io.nats.bridge</groupId>
			<artifactId>nats-jms-bridge-message</artifactId>
			<version>0.21.3-beta18</version>
		</dependency>

		<dependency>
			<groupId>io.nats.bridge</groupId>
			<artifactId>nats-jms-bridge</artifactId>
			<version>0.21.3-beta18</version>
		</dependency>

		<dependency>
			<groupId>io.nats.bridge</groupId>
			<artifactId>nats-jms-bridge-springboot-app</artifactId>
			<version>0.21.3-beta18</version>
		</dependency>
```

* nats-jms-bridge-message - holds transform and message builders, can be used in your client code as well and is needed for custom transformations
* nats-jms-bridge - the core library which implements the bridge code to bridge between NATS to/fro JMS (ActiveMQ and IBM MQ). 
* nats-jms-bridge-springboot-app - the spring boot admin application which implements health check points, integrates with Prometheus, allows administration of bridges, allows imports of csv files for IBM MQ, and provides a REST interface for controlling the NATS Bridge Admin 


