# Welcome to the alpha wiki!

## Project Idea

A web based dashboard which displays widgets containing information from different sources like weather, stock, and sports updates on a single web page.

## Napkin diagram

![](https://github.com/airavata-courses/alpha/blob/master/napkin_diagram.png)

## Architecture 

![](https://github.com/airavata-courses/alpha/blob/master/Architecture.png)

## Functionalities

1. Stock widget is updated in real-time. News and Weather widgets are updated periodically every 5 minutes.
2. User can store his/her preferences for dashboard.
3. User can get notifications of any updates as per his/her preferences.

## Live Demo
To try out the application online, please go [here](http://149.165.157.99:3000/)  
To access the jenkins server and checking the build pipelines, please go [here](http://149.165.157.99:8080/). You will require credentials to access the jenkins server. Please contact any of us to receive the credentials. Our contact details are given at the end of this page.

## Installation

For Mac users, one click deployment can be done using Ansible. Ansible will start all the micro services, and open the homepage of the application automatically. Make sure Python3.x (and thus pip) is installed by running python3 on terminal checking the version. If it is not installed, then it can be installed using `brew install python3`.

```
1. pip install ansible
2. download the `ansible-mac.yml` file from the CI/CD branch.
3. Set environment variable WEATHER_API_KEY with openweathermap.org API key. 
   export WEATHER_API_KEY="<<API_KEY>>"
4. Set environment variable NEWS_API_KEY with newsapi.org API key. 
   export NEWS_API_KEY="<<API_KEY>>"
5. run the command "ansible-playbook ansible-mac.yml"
```

After running Ansible all the servers will be running on their respective ports. To free the ports once done, run `ps aux | grep 'ansible'` and kill the processes using `kill -9 <pid>`.

For other platforms(or if Ansible doesn't work on Mac), please follow the below steps:

### DB Microservice
[![Build Status](https://travis-ci.org/airavata-courses/alpha.svg?branch=ms-db)](https://travis-ci.org/airavata-courses/alpha/branches)  
  
To be able to use the database microservice, you need to have Java 8+, Apache Maven 3.5+ and PostgreSQL 9+ setup on your system. Make sure to start postgresql service after installing PostgreSQL.

Below commands should execute successfully printing out the versions.
```
1. java -version
2. mvn --version
3. psql --version
```

Now, replace username and password in the below script with the ones of your choice. I have given default values of 'demo' and 'p@ssw0rd'. Run the below script to get the microservice up and running on your system. You can then receive data from the microservice on port 9101.

```
echo 'export DB_USER="demo"' >> ~/.bashrc
echo 'export DB_PASSWORD="p@ssw0rd"' >> ~/.bashrc
mkdir ms-db
git clone https://github.com/airavata-courses/alpha --branch=ms-db ms-db
cd ms-db
sed -i 's/DB_USER/'"$DB_USER"'/' dbscripts.sql
sed -i 's/DB_PASSWORD/'"$DB_PASSWORD"'/' dbscripts.sql
sudo -u postgres psql < dbscripts.sql
mvn --quiet package
java -jar target/microservice-database-*.jar
```

### News Microservice:

Requirements:

1. Python: 3.x
2. pip:
   * Installing pip 
     * MacOS: `brew install pip`
     * Debain Linux: `sudo apt-get install python-pip` / `sudo apt-get install python3-pip` (Python3.x)
     * RHEL Linux: `sudo yum install python-pip python-wheel` / `sudo yum install python3 python3-wheel` (Python3.x)
 

Steps:
```
1. pip install virtualenv
2. python -m virtualenv flask_env
3. source flask_env/bin/activate
4. pip install -r requirements.txt
5. Set environment variable NEWS_API_KEY with newsapi.org API key. 
   export NEWS_API_KEY="<<API_KEY>>"
6. python app.py
```

### Stocks Microservice
Requirement: 

1. node
2. npm
  
  * Both can be installed by installing node:
     * MacOS: `brew install npm`
     * Debian Linux: `sudo apt-get install nodejs` 
     * RHEL Linux: `sudo yum -y install nodejs`

Steps:
```
1.cd stock-ms
2.node server.js
```


### Weather Microservice
Requirement: 

1. java 
  * MacOS: `brew cask install java`
  * Debian Linux: `sudo apt install default-jdk`
  * RHEL: `sudo yum install java-1.8.0-openjdk-devel`
2. maven
   * MacOS: `brew install maven`
   * Debian Linux: `sudo apt-get install maven`
   * RHEL: Follow this [link](https://www.rosehosting.com/blog/install-apache-maven-3-5-on-centos-7/)

Steps:
```
1. Set environment variable WEATHER_API_KEY with openweathermap.org API key. 
   export WEATHER_API_KEY="<<API_KEY>>"
2. mvn clean package
3. java -jar target/microservice-weather-*.jar

```

### Notification Microservice

Requirements:

1. Python: 3.x
2. pip:
   * Installing pip 
     * MacOS: `brew install pip`
     * Debain Linux: `sudo apt-get install python-pip` / `sudo apt-get install python3-pip` (Python3.x)
     * RHEL Linux: `sudo yum install python-pip python-wheel` / `sudo yum install python3 python3-wheel` (Python3.x)
 

Steps:
```
1. Get Kafka: wget https://www-us.apache.org/dist/kafka/2.0.0/kafka_2.11-2.0.0.tgz 
2. Unzip the tar file and cd to it
3. Start Zookeeper: bin/zookeeper-server-start.sh config/zookeeper.properties
4. Start Broker: bin/kafka-server-start.sh config/server.properties
5. Create topic: bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic topic_news --config retention.ms=6000 
6. pip install virtualenv
7. python -m virtualenv kafka_env
8. source kafka_env/bin/activate
9. pip install -r requirements.txt
10. Set the details in the config.json.example file and rename it to config.json. Topic name should be the same as specified in step 5.
11. Start the producer: python producer.py
12. Start the producer: python consumer.py

PS: This starts everything on one server. Consumer and Producer can be ran on different servers without installing Kafka. Only the Python setup part would be required. 
Similarly, Kafka Zookeeper and broker can be started on different servers without following the Python installation steps.

```



### Start Web Application
After starting all the three Microservice servers, follow below steps.
Requirement:

1. React
   * Install for Mac/Debian Linux/RHEL : `npm install -g create-react-app`
2. Node
3. npm

Steps:
```
1. cd react-ui/react-ui
2. npm install
3. npm install --save react-scripts 
4. npm start
```
## Contacts
Contact any of us if you need any help.  
Aishwarya Dhage - adhage@iu.edu  
Hardik Rakholiya - hrakholi@iu.edu  
Siddharth Pathak - sidpath@iu.edu  

[contacts](## Contacts)