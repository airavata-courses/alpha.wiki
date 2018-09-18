# Welcome to the alpha wiki!

## Project Idea

A web based dashboard which displays widgets containing information from different sources like weather, stock, and sports updates on a single web page.

## Napkin diagram

![](https://github.com/airavata-courses/alpha/blob/master/napkin_diagram.png)

## Functionalities

1. Widgets are updated in real-time.
2. User can store his/her preferences for dashboard.
3. User can get notifications of any updates as per his/her preferences.

## Installation

### News Microservice:

Requirements:

1. python
2. pip

Steps:
```
1. pip install virtualenv
2. python -m virtualenv flask_env
3. pip install -r requirements.txt
4. Set environment variable NEWS_API_KEY with newsapi.org API key. 
   * EXPORT NEWS_API_KEY="<<API_KEY>>"
5. source flask_env/bin/activate
6. python app.py
```

### Stocks Microservice
Requirement: 

1. node 
2. npm

Steps:
```
1.cd stock-ms
2.node server.js
```

### Start Web Application
After starting all the three Microservice servers, follow below steps.
Requirement:

1. React
2. Node
3. npm

Steps:
```
1. cd react-ui/react-ui
2. npm install --save react-scripts 
3. npm start

