# Front End
## Angular
Angular is a framework that helps you create dynamic web pages, i.e. Single Page Applications. It extends the HTML syntax in such a way that you can write down the HTML in a clear and concise way. 
For the first phase of our project we only used Angular to easily create the sorting behavior for our tables. This was easily done using the ngRepeat directive. We also used it to bind data from our Model to our View and vice versa. For the second phase of the project, AngularJs was really elemental. Its main purpose was to create dynamic pages. So we had a template which included the navigational bar and then just loaded partial view to it. The partial views included the cars table, manufacturers table, about page, and the splash page. This was done using the ngRoute directive. Using this directive when you go a specific URL, the ngRoute will render the partial view and also run the controller specified for that URL. 

##Design Goals & Inspiration
Whether you are a person that is obsessed with cars or you just use them to get from point A to point B, you can't deny that there are some beautiful pieces of machinery that make us turn our necks every time they drive past us. Our goal was to learn more about the most majestic automobiles on the market and to teach other about them. Our current page focuses only on three manufacturers, Ferrari, Lamborghini and McLaren, which make really fantastic cars and we have added a few to show it.The challenge for us will be to decide which cars are better than others since in most cases it narrows down to personal preference.

##Our Design
We used a template called Agency by Blackrock Design which we found in the website called StartBootstrap (http://startbootstrap.com/template-categories/all/). We chose this template because we felt that it fits in with our topic, a black, white and yellow color represents gracefulness, perfection and respect which we must all have when driving a car that can go more than 300 miles/hour.
We also chose this template for the clearness of the pictures and easiness to see more details about the projects and pictures of the website.

##Bootstrap and CSS
Bootstrap is a sleek, intuitive, and powerful mobile first front-end framework for faster and easier web development. With Bootstrap, you can build for a single platform and it'll magically adapt to any other, whether it's a tablet, a mobile device, or a web application.

We used several Bootstrap frameworks in our Navigation Bar. We made several changes in our css files such as making the border transparent, using several colors and several fonts. Some of the fonts like Roboto Slab and Monserrat were obtained from Google Api https://fonts.googleapis.com/css?family=Roboto+Slab:400,100,300,700, https://fonts.googleapis.com/css?family=Kaushan+Script, https://fonts.googleapis.com/css?family=Droid+Serif:400,700,400italic,700italic

![Figure 1. Navigation Bar](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/wiki/Screen%20Shot%202016-03-24%20at%204.49.39%20PM.png)

We also made the words "Manufacturers", "Cars" and "About" clickable so that the page takes you to the part of the website related with that keyword. 

![Figure 2. Cars](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/wiki/Screen%20Shot%202016-03-24%20at%204.49.09%20PM.png)
![Figure 3. Manufacturers](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/wiki/Screen%20Shot%202016-03-24%20at%204.49.01%20PM.png)
For our tables we used user defined fonts, and we limited the size of the picture in the table. For the pictures we used responsive layouts. The Tables are centered and we set a max height for each row which shrank the pictures. 

![Figure 4. Modal page](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/wiki/Screen%20Shot%202016-03-24%20at%205.12.00%20PM.png)
Each Car and Manufacturer has a Modal Page like the one in Figure 4 that shows the main image of the car or the manufacturer, a description about the car or manufacturer, clickable images of related manufacturers (if the image is a car) or related cars (if the image was a manufacturer), and a button to close the modal page.

#Backend
##Flask
Our Carina instance runs a Flask python application, which routes URL requests to the specified resource, and directs them to the index page if they specify an invalid address. When we have created our database Flask will use SQLAlchemy to retrieve the page specific content for each car and manufacturer page on demand, and render the webpage based on the resource template. 

##SQLAlchemy
SQLAlchemy will be used to manage the database on top of a mySQL server. Currently SQLAlchemy is only used to lay out the resource models in models.py, and their creation from data. In the future it will query the database and build the models (cars and manufacturers) when required by the flask application.

##Models
Every database must start with a well thought out representation of the data you are storing. We decided based on the information available from the [Edmunds API](http://developer.edmunds.com/) what information we wanted to provide, and we associate the data with either cars or car manufacturers.
*  indicates the Primary Key
** indicates a Foreign Key

###Cars
| Attribute name | Type       |
| ------------- |-------------| 
| id* | Integer |
| make_id** | Integer   | 
| model | String |
|year| Integer |
|price| Integer|
|safety_rating| Integer |

###Manufacturers
| Attribute name | Type       |
| ------------- |-------------| 
| id* | Integer |
| name | String   | 
| country | String |
|avg_saftey_rating| Integer |
|avg_price| Integer|
|num_models| Integer |


#Embedding Media Services 

##Manufacturer Logos 
The manufacturer logos are from [carlogos.org](http://www.carlogos.org/) and are at well formatted addresses. We can pull the image from the website for any manufactured by simply requesting it from /Car-Logos/\<Manufacturer\>-logo-1.jpg

##Cars
The car images are from the [Edmunds API](http://developer.edmunds.com/) Media endpoint.