# System Description
### Dashboard for the web
Users want different types of live information, from different data sources. And they want it to be accessible easily. To cater to this want, we have built a web based dashboard. Dashboard is a common place where the user can 
view all the frequently accessed information easily. The data is displayed to the user in form of widgets. Currently, the system supports three types of information/widgets: Stocks, Weather and News. The information is refreshed on regular basis to provide live data.

User has to select preferences while signing up. User can select company for Stocks, city for weather, and country for news. Optionally, user can select if he/she wants to be notified of latest news via e-mail. Notification e-mail is sent every 30 minutes. 

# System Architecture - 

![](https://github.com/airavata-courses/alpha/blob/master/Architecture.png)

# System Implementation Decisions- 
### UI
### Database Microservice

### News Microservice
News Mircoservice is based on Python 3 and Flask framework. It fetches data from newsapi.org API for the country provided in the query parameter. The API key required for accessing newsapi.org is stored as environment variable.

News microservice also uses Redis as in-memory NoSQL for caching to provide faster response, and circumvent the need to send request to third party newsapi.org. To always provide latest news, the cache expires every 15 minutes. News is stored in cache per country basis. 
 
For service discovery, and registration python uses the multiprocessing module. It creates a thread, and sends heartbeat to the zookeeper server every 15 seconds. Multiprocessing module is used so that if the parent process dies or errors out, it kills the child too. Killing the child process is important, else the service will still be registered to zookeeper. 

### Weather Microservice
### Stocks Microservice
### Kafka Microservice

Kafka is used for user notifications via e-mail. If user has selected to be notified latest news, then the user has the subscribe flag set in the database. Kafka microservice connects to database to get a list of subscribed users. Using the list, Kafka generates messages and pushes them to the Kafka topic. The topic has one partition for the news messages. Each message on the queue contains the latest news, and the user e-mail from the database. Producer gets the database endpoint by sending request to zookeeper. It also caches the endpoint until any subsequent request fails. If request fails, then it sends service discovery request again to zookeeper.

Kafka consumer reads each message one by one from the topic, parses the news and e-mail data and sends the e-mail notification. 

### Load Balancing
### Kubernetes and Containerization

# System Evolution

### Stage 1:
Initially our system had three microservices for each of the widgets, and one application react front end. Application displayed data using default preferences set for each widget. CI was done using Travis. 
### Stage 2:
To support storing user preferences, we added user login and sign up. To store the preferences we used postgresql database. To access the database from different microservice, and front end we developed a database microservice using java. Every other microservice connects to this microservice to access the database. 
We also added asynchronous messaging for e-mail notifications using Kafka. Kafka producer and consumer both are developed in Python. Producer connects to the database service, to get user list and consumer consumes them to send e-mails. 
We shifted from Travis to Jenkins for CI, as we added CD using Jenkins. Jenkins master slave and build pipeline was used for CI/CD each of the module on different jetstream VM instances.
For service discovery, and load balancing we added zookeeper. Every microservice registers itself to zookeeper, and each microservice sends out service discovery request to the zookeeper. It then responds back with the appropriate microservice end point for consumption.
### Stage 3:
We evaluated how our system behaves to large number of requests, to find which part of the system is the bottle neck, and overall understand the system. Overall the system handled the load well, but because we requested data from the third party services the throughput was less. Also, because of large number of requests being sent to them, we reached our limit of number of requests allowed per minute. To tackle this problem, we built a solution using redis. We added redis to the Python microservice for caching of data, and bypass the need to send data to third party server. Thus, saving the extra overhead of sending a request, which resulted in better throughput. 
To check for load balancing we built a load balancer which cached the zookeeper data registry by connecting to it directly using the native client. We had three replicas of each microservice on each VM, and each of them registered themselves to the zookeeper. We sent huge number of requests to this load balancer, who then forwarded them to the respective services. It selected services from the available services in a round robin fashion. The load was distributed almost evenly. The load balancer cache also maintained the live state of the alive services as it was connected directly to the zookeeper, and updates itself instantly if one of the replicas stops working/ stops sending heartbeat.
For making the system fault tolerant, the request sent out from the react UI were contained among themselves. i.e if one the request to get widget data failed, then it won't take the whole system down, but instead only that widget won't show the data. 
But our system bottle neck was the database and the database access microservice. As every microservice accessed it for some data, and creating its replicas was difficult because of it being stateful. 
Performance metrics can be found [here](https://github.com/airavata-courses/alpha/wiki/Perfomance-Metrics)

### Stage 4

For easier deployment, we added Docker support to each of the microservice. All the microservice were containerized using Docker.

Kubernetess was used for orchestration

# Steps to Deploy System -
## Whole System:
