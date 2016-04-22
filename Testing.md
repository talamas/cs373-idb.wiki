# Testing
The key to ensuring a quality API and web app is frequent and rigorous testing. To this end we set up Travis CI, which runs the unit tests on every push, to ensure the proper functioning and cooperation of the MySQL server and the SQLAlchemy Application. 


##Unit Tests
Our Unit tests are designed to ensure our database is functioning properly, and that Flask is able to use SQLAlchemy to properly add, commit, and retrieve instances of all of our models, including filtering the requests.
At the start of every test a new session with the test database is created, and the test database calls create_all(), which drops all previous rows from every table and drops every table, then creates a new table for each model class in Models.py. This ensures that the tests are independent of each other, and failures can be properly isolated to the tests that cause them.
Each test starts with a setup that adds in some values we grabbed from our run data. We then test that adding, filtering, and removing models work, and that the queries created return the correct row or rows.
While the unit tests are quite thorough, they cannot test the front end, or the validity of the data.


##Data Correctness
To ensure valid data we inspect the received query responses we get from the Edmund API and the URL's that we get for pictures before we add them into the models json representation, and if all the requisite fields are not present, we decided that the data was incomplete and we would omit that instance of the model from our database.
All we can automatically check for images is that we get back a image file when we make a request to the URL, so since some images are gotten through Bing search it is possible the images are non-topical or not great images, but they are images, and they have been tagged as what we search for by Bing, so that's the best we can do short of manually checking each image. In addition to these checks we check every cars engine_id and make to be sure that they exist in the reference when we create the jsons. 

##Front End Correctness
For front end testing you can do even less automatically. Most of our testing of the front end consisted of local development and refining, and then checking that when the app was running on Carina everything was still displayed in the same way that was observed during local development. This is also fitting though, as a front end can usually not be said to be right or wrong, there is simply the standard of if it looks like what you want it to. Since it is near impossible to write out a specification for the look of a web app, we simply subjectively and iterativly improve the Front End, and ensure that it displays the required data.