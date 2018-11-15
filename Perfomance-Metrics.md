### High Availability: 

In the current system if one of the three microservices - weather, news, stocks - fail then the whole system won't stop working. Because the React application server sends three independent requests, and if one of them fails, it doesn't affect the other parts of the webpage. If the DB service stops working, then the whole system will fail, as the application server uses DB for user login, and other microservices also connect to it. Thus, the point of failure in our current system is the Database microservice along with the application server. 

Making replicas of the Database microservice, and database will solve this problem. Replication solves the problem of availability, but they introduce couple of other problems: data consistency and load balancing. If there are multiple databases instances, then the data across everyone of them should be consistent. In case if one of them fails, other database instances can be used without any data loss.
Other microservices can also have multiple replicas for high availability, and traffic distribution. 

For managing multiple replicas, and routing traffic a load balancer is needed. The load balancer will balance load between the application server replicas. Load balancing between the microservices will be managed by zookeeper. But adding a load balancer makes the load balancer itself a single point of failure. In such scenario multiple load balancers should be connected as clusters with each one capable of failure detection.

### Load Balancing: 

Our all microservices apart from the Database are stateless, thus not requiring to maintain a session. One of the replicas of microservice can take place of a failed/crashed microservice instance instantly. In case of database, all the microservices should connect to database which has consistent data. 
Currently we tested load balancing for three miscroservices - news, stocks, and weather. News and Stocks each have three instances, while weather has two. 

![Multiple instances](https://github.com/airavata-courses/alpha/blob/documentation/load_balancing.png)


We have a load balancer which connects with zookeeper and keeps the endpoints of each of the instances in memory and keeps checking for updates from zookeeper. Load balancer distributes load almost evenly. 
We plan to have replicas of our app server connected to the load balancer instead. And once the load balancer connects responds responds with an app server endpoint, the JavaScript running on client's machine will connect to zookeeper for service discovery. In this scenario, the load balancing of app server will be managed by the load balancer, and load balancing between the microservice's multiple instances will be managed by zookeeper.

| ![](https://github.com/airavata-courses/alpha/blob/documentation/news.png) | 
|:--:| 
|News|

| ![](https://github.com/airavata-courses/alpha/blob/documentation/stock.png) | 
|:--:| 
|Stock|

| ![](https://github.com/airavata-courses/alpha/blob/documentation/weather.png) | 
|:--:| 
|Weather|

### Throughput: 

We calculated the throughput of the load balancer using JMeter. The average throughput over 5000 samples was 16 requests per second. 

| ![](https://github.com/airavata-courses/alpha/blob/documentation/JMeter_throughput.png) | 
|:--:| 
|JMeter Stats|







