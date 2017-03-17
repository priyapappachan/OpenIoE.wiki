OpenIoE is Open-source middleware platform for building, managing, and integrating connected products with the Internet of Everything. It enables you to subscribe to data streams and get data from the sensors and store them. The application was generated using JHipster application generator. 

## Main Features

*   A high-perfomance Java server side with Spring Boot capable of storing data of IoT devices
*   Message broker support with ActiveMQ Artemis
*   Multi Protocol support (MQTT, AMQP)
*   NoSQL data storage for sensor data using Cassandra
*   Frontend for the IoT server which can show data and manage devices 
*   Support for timeline series modelling

## Installation
### Clone the Github repository
### Install and configure cassandra
#### Prerequistes
1. The latest version of Java 8, either the Oracle Java Standard Edition 8 or OpenJDK 8. To verify that you have the correct version of java installed, type java -version.
2. For using cqlsh, the latest version of Python 2.7. To verify that you have the correct version of Python installed, type python --version.

#### Cassandra installation steps

1. Add the Apache repository of Cassandra to /etc/apt/sources.list.d/cassandra.sources.list, for example for version 3.6:
echo "deb http://www.apache.org/dist/cassandra/debian 36x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
2. Add the Apache Cassandra repository keys: curl https://www.apache.org/dist/cassandra/KEYS | sudo apt-key add -
3. Update the repositories: sudo apt-get update
4. Install Cassandra: sudo apt-get install cassandra

## Usage
### Make sure Cassandra server is up
You can start Cassandra with sudo service cassandra start and stop it with sudo service cassandra stop. However, normally the service will start automatically. For this reason be sure to stop it if you need to make any configuration changes. Verify that Cassandra is running by invoking nodetool status from the command line.






