# Testing
The key to ensuring a quality API and web app is frequent and rigorous testing. To this end we set up Travis CI, which runs the unit tests on every push, to ensure the proper functioning and cooperation of the MySQL server and the SQLAlchemy Application. 


##Unit Tests

Unfortunately this does not test the front end, or the validity of the data.


##Data Correctness
To ensure valid data we inspect the received query responses we get from the Edmund API and the URL's that we get for pictures before we add them into the models json representation, and if all the requisite fields are not present, we decided that the data was incomplete and we would omit that instance of the model from our database.
All we can automatically check for images is that we get back a image file when we make a request to the URL, so since some images are gotten through Bing search it is possible the images are non-topical or not great images, but they are images, and they have been tagged as what we search for by Bing, so that's the best we can do short of manually checking each image.

##Front End Correctness
For front end testing you can do even less automatically. Most of our testing of the front end consisted of local development and refining, and then checking that when the app was running on Carina everything was still displayed in the same way that was observed during local development. This is also fitting though, as a front end can usually not be said to be right or wrong, there is simply the standard of if it looks like what you want it to. Since it is near impossible to write out a specification for the look of a web app, we simply subjectively and iterativly improve the Front End, and ensure that it displays the required data.