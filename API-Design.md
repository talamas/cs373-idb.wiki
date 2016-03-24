## Introduction
We made the design of our API using Apiary. Apiary is a tool that lets you create a blueprint of your API and lets your teammates test the API using Apiary's mock data server without you having to implement the actual API. This speeds up the development of a product considerably. 
<br>To get started, you need to sign in using your GitHub account. After you sign in, you can start writing your API's blueprint which will look something like this:

![](https://github.com/talamas/cs373-idb/blob/master/app/static/img/blueprint.png)

As shown in the image above, you can specify the routing for your API. For example, when someone does a Get request to the root of our API he will get a JSON response specifying the urls for the different requests he can make using our API. 
<br>Another nice thing about Apiary is that as you go writing the blueprint, Apiary will automatically create a documentation for it. To see our documentation click [here](docs.carsapi1.apiary.io). From there anyone can make a call to the mock server which is another nice feature in Apiary. 

## Overview of our API
We have three main API calls. One to the root url that will return a response in JSON with the URLs to the other two API calls. One is a Get call that will return a JSON object with a list of all the cars and the other one is also a Get call that will return a JSON object with a list of all the manufacturers. 
