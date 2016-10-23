
#Forecast Milestone 2

Forecast is run based on the KML received as input from Forecast Detector and stores the forecast in KML file Forecast is invoked by Forecast Detector microservice. 

**Forecast Detector API:** 

Production Server URL : http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:64000/forecast/json

Test Server URL : http://ec2-35-160-137-157.us-west-2.compute.amazonaws.com:64000/forecast/json

**HTTP Method:** POST

**Request Parameters**

*userId: ID of the user logged in*

*reqID: request ID*

*text: KML content. Based on the KML content, forecast will be run*


**Example Request Body**
````
    {
       "userId":"Oa1FeG5",
       "reqId":200,
       "text":"<?xml version="1.0" encoding="UTF-8"?>",
    }
````

**Response**
1. When forecast is successful.
````
{
  "result": "forecast_ran"
}
````


##Docker

**Forecast Dockerhub Link:** https://hub.docker.com/r/kedargn/forecastrun/

For milestone 2, Forecast is running inside Docker container. 
* Dockerfile contains the instructions for docker image.
* Travis CI build the docker image according the Dockerfile and pushes it to Dockerhub.
* Travis CI invokes Amazon Code Deploy. Amazon Code Deploy in turn invokes scripts/install.sh & scripts/before_install.sh script. 
* scripts/before_install.sh kills the removes Forecast's docker image and container, if it exists.
* scripts/install.sh script pulls the docker image from Dockerhub and runs it inside docker container in Amazon EC2 instance.


