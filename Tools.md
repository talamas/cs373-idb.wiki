# Front End
## Angular
Angular is a framework that helps you create dynamic web pages, i.e. Single Page Applications. It extends the HTML syntax in such a way that you can write down the HTML in a clear and concise way. 
For the first phase of our project we only used Angular to easily create the sorting behavior for our tables. This was easily done using the ngRepeat directive. We also used it to bind data from our Model to our View and vice versa. 
For the second phase of the project, AngularJs was really elemental. Its main purpose was to create dynamic pages. So we had a template which included the navigational bar and then just loaded partial view to it. The **partial views** included the cars table, manufacturers table, about page, and the splash page. This was done using the **ngRoute directive**. Using this directive when you go a specific URL, the ngRoute will render the partial view and also run the controller specified for that URL. Furthermore, we used Angular to create the controllers for each of the page views that could be reached through our webpage. These controllers essentially formatted the data we retrieved from the database, so that they can be presented in the partial templates for our page views. 
The Controllers also allowed us to use Services which helped us pass data from one partial template to another. We used a factory to make getters and setters for information in our scope. One controller sets the data that will be displayed and another controller gets the data and displays it its partial template. In addition to the controllers we used the LocationProvider to change paths when clicking on a row element of our table. AngularJs made it really simple to specify which address was our destination.
##Design Goals & Inspiration
Whether you are a person that is obsessed with cars or you just use them to get from point A to point B, you can't deny that there are some beautiful pieces of machinery that make us turn our necks every time they drive past us. Our goal was to learn more about the most majestic automobiles on the market and to teach other about them. Our current page focuses only on a few manufacturers, Ferrari, Lamborghini and McLaren,etc which make really fantastic cars. The amount of cars we can show is limited by the API that hosts the car's information, so we cannot show every single car in production, however we are sure that there is enough of a selection to allow someone to choose their next personal vehicle. 

##Our Design
We used a template called Agency by Blackrock Design which we found in the website called StartBootstrap (http://startbootstrap.com/template-categories/all/). We chose this template because we felt that it fits in with our topic, a black, white and yellow color represents gracefulness, perfection and respect which we must all have when driving a car that can go more than 300 miles/hour.
We also chose this template for the clearness of the pictures and easiness to see more details about the projects and pictures of the website.

##Bootstrap and CSS
Bootstrap is a sleek, intuitive, and powerful mobile first front-end framework for faster and easier web development. With Bootstrap, you can build for a single platform and it'll magically adapt to any other, whether it's a tablet, a mobile device, or a web application.

We used several Bootstrap frameworks in our Navigation Bar. We made several changes in our css files such as making the border transparent, using several colors and several fonts. Some of the fonts like Roboto Slab and Monserrat were obtained from Google Api https://fonts.googleapis.com/css?family=Roboto+Slab:400,100,300,700, https://fonts.googleapis.com/css?family=Kaushan+Script, https://fonts.googleapis.com/css?family=Droid+Serif:400,700,400italic,700italic

![Figure 1. Navigation Bar] (https://github.com/talamas/cs373-idb/blob/dev/app/static/img/wiki/Screen%20Shot%202016-03-24%20at%204.49.39%20PM.png)

We also made the words "Manufacturers", "Cars" and "About" clickable so that the page takes you to the part of the website related with that keyword. 

![Figure 2. Cars] (https://github.com/talamas/cs373-idb/blob/dev/app/static/img/wiki/Screen%20Shot%202016-03-24%20at%204.49.09%20PM.png)
![Figure 3. Manufacturers](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/wiki/Screen%20Shot%202016-03-24%20at%204.49.01%20PM.png)
For our tables we used user defined fonts, and we limited the size of the picture in the table. For the pictures we used responsive layouts. The Tables are centered and we set a max height for each row which shrank the pictures. 

![Figure 4. Modal page] (https://github.com/talamas/cs373-idb/blob/dev/app/static/img/wiki/Screen%20Shot%202016-03-24%20at%205.12.00%20PM.png)
Each Car and Manufacturer has a Modal Page like the one in Figure 4 that shows the main image of the car or the manufacturer, a description about the car or manufacturer, clickable images of related manufacturers (if the image is a car) or related cars (if the image was a manufacturer), and a button to close the modal page.

#Backend
The database at the backend of our Flask web application is a MySQL server that is managed by SQLAlchemy, which takes care of data entry and retrieval. The MySQL server is hosted on a separate docker container on Rackspace, and is persistent across sessions of the app.

##Flask
Our Carina instance runs a Flask python application, which routes URL requests to the specified resource, and directs them to the index page if they specify an invalid address. Now that we have created our database Flask uses SQLAlchemy to retrieve the page specific content for each car and manufacturer page, which is requested by the Angular controllers to render the page. Flask also services the API calls to our Cars API by querying the MySQL database through SQLAlchemy and forwarding the created json object back to the caller.

While it is possible to have Flask also render the templates and send out the html pages, this places a larger strain on the server, and causes more traffic. Instead we allow the Angular controllers to directly use the Cars API to obtain the data needed for each page. 

##SQLAlchemy
SQLAlchemy is used to manage the database on top of a MySQL server. SQLAlchemy is what lays out the resource models in models.py, and is responsible for their creation and addition into the MySQL server. SQLAlchemy also services the Cars API by handling queries and returning the resulting json objects to Flask. We decided to use SQLAlchemy's built in create_all() function for populating the MySQL server with the proper tables and relationships when we are creating the database, and then we read in data directly from the stored json files (cars_list.json and makes_list.json) and use SQLAlechemy's create to add them to the current session, and commit the changes once we have inserted all of the manufacturers and models.

##MySQL
The database that we build on top of is an instance of a MySQL server hosted on our Carina server. We setup the database by adding all of the models from cars_list.json and makes_list.json. These files are created/updated by running scrape.py, which uses the [Edmunds API] (http://developer.edmunds.com/) vehicles endpoint and the [Bing API] (https://datamarket.azure.com/dataset/bing/search) Images endpoint. We set up the MySQL server using the default parameters and InnoDB as the storage engine. The MySQL database is persistent between sessions of the app, and in only changed when we run db create from Carina, which proceeds to drop all of the tables and procedures, and recreate them from the stored json files. This means that while the database will be clean, it might not have fresh data if the json files (cars_list.json and makes_list.json) are not up to date. 

#Data Collection

##Edmunds API
The [Edmunds API](http://developer.edmunds.com/) vehicles endpoint is the main source of the information stored in our database. We get the list of all manufacturers and their respective models. For each model we select the newest year and basic style, as the Edmunds API subdivides models based on these attributes. In the future we might get all of the years and/or styles from the database.
The free Edmunds API key allows for 2 queries per second, so scraping the database for all of the required information for all cars takes a while. We cached the responses while developing, and only directly call the API when updating the scraped information.

##Bing API
The [Bing API] (https://datamarket.azure.com/dataset/bing/search) has many endpoints for all of the types of search queries. We only use the Images endpoint currently, though we are looking into adding videos for cars as well. We also use a modified version of the wrapper [Py-Bing-Search](https://github.com/tristantao/py-bing-search) to make querying and error handling easier.

##Embedding Media Services 

###Manufacturer Logos 
The manufacturer logos are from [carlogos.org] (http://www.carlogos.org/) and are at well formatted addresses. We can pull the image from the website for any manufactured by simply requesting it from /Car-Logos/\<Manufacturer\>-logo-1.jpg . We found that some of the manufacturers logos were not present, so if they are not found then we fall back on using the [Bing API] (https://datamarket.azure.com/dataset/bing/search).

###Cars
The car images are from the [Bing API] (https://datamarket.azure.com/dataset/bing/search) Images endpoint. They are the top rated image for the bing search composed of the manufacturer name and the model name.

#Others

##GitHub
We used GitHub to host our code. When working in pairs it is really easy to do pair programming and that way you never ran into problems when merging the code or even collaborating. But when you are working in teams of 4 or more, like in this project, this is no longer an option. Can you imagine doing pair programming between five persons? Me neither! When working on teams it is always challenging to come up with a way to merge all of the code. Here is where GitHub comes to play. By allowing branching it makes it easy to merge the code that each one wrote. Collaboration has never been this easy! Specially because when someone pushes some code, another person can see the changes that person did line by line. 