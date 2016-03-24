# Front End
## Angular
Angular is a framework that helps you create dynamic web pages, i.e. Single Page Applications. It extends the HTML syntax in such a way that you can write down the HTML in a clear and concise way. 
For the first phase of our project we only used Angular to easily create the sorting behavior for our tables, binding data from our Model to our View and vice versa. 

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
Ferrari
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/manufacturers/ferrari.jpg)
https://www.carbuyertom.com/blog/wp-content/uploads/2015/05/ferrari-logo.jpg

Lamborghini
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/manufacturers/lamborghini.png)
https://upload.wikimedia.org/wikipedia/en/thumb/d/df/Lamborghini_Logo.svg/896px-Lamborghini_Logo.svg.png

McLaren
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/manufacturers/mclaren.jpg)
http://vignette3.wikia.nocookie.net/theformula1/images/1/10/Mclaren_logo_2.jpg/revision/latest?cb=20140613152349

##Cars
Aventador
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/aventador.jpg)
http://www.motortrend.com/uploads/sites/5/2012/01/Lamborghini-Aventador-front-view.jpg
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/aventador_preview.jpg)
http://www.carbodydesign.com/media/2011/03/Lamborghini-Aventador-LP-700-4-side-view.jpg

Huracan
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/huracan.jpg)
http://iluxcars.com/wp-content/uploads/2015/12/9.jpg
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/huracan_preview.jpg)
http://www.botbnews.com/wp-content/uploads/2013/12/Lambo-Huracan-9.jpg

Centenario
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/centenario.jpg)
http://cdn.lamborghini.com/content/models/Centenario_LP_770-4/Lamborghini-Centenario-geneva-motorshow-2016-Slide-1.jpg
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/centenario_preview.jpg)
http://pictures.topspeed.com/IMG/crop/201603/2016-lamborghini-centenar-3_600x0w.jpg

Berlinetta
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/berlinetta.jpg)
http://st.automobilemag.com/uploads/sites/11/2012/03/2013-Ferrari-F12-Berlinetta-side-view.jpg
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/berlinetta_preview.jpg)
http://auto.ferrari.com/en_EN/wp-content/uploads/sites/5/2013/07/Ferrari-F12berlinetta.jpg

McLaren p1
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/mclarenp1.jpg)
http://test-drivez.com/data_images/gallery/mclaren-p1/mclaren-p1-06.jpg
![](https://github.com/talamas/cs373-idb/blob/dev/app/static/img/cars/mclarenp1_preview.jpg)
http://www.egmcartech.com/wp-content/uploads/2012/09/mclarenp1new-10.jpg