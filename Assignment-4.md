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
 
For service discovery, and registration python uses the multiprocessing module. It creates a thread, and sends heartbeat to the zookeeper server every 15 seconds. 

### Weather Microservice
### Stocks Microservice
### Kafka Microservice
### Load Balancing
### Kubernetes and Containerization

# System Evolution

# Steps to Deploy System -
## Whole System:

## Individual Microservice:
### UI
### Database Microservice
### News Microservice
### Weather Microservice
### Stocks Microservice
### Kafka Microservice
