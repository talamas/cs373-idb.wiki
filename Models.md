## Conceptual Model
Every database must start with a well thought out representation of the data you are storing. We decided based on the information available from the [Edmunds API](http://developer.edmunds.com/) what information we wanted to provide, and we associate the data with either cars or car manufacturers.

### Car

Represents an automobile model. 

Atributes:
* id: a unique identifier for a particular car
* make: manufacturer who produces and sells this particular model
* model: a brand of vehicle produced and sold by a manufacturer
* price: the amount of money you need to pay to buy this car
* horsepower: unit to measure the power of the engine (1 hp = 745.7 watts)
* img_url: Url of the top bing image search of the car

### Manufactuer

Represents an automobile manufacturer

Atributes:
* id: a unique identifier for a particular manufacturer
* num_models: number of models this manufacturer produces
* name: name of the manufacturer
* avg_horsepower: average horsepower of all the manufacturer's models
* avg_price: average price of all the manufacturer's models
* img_url: Url of the manufacturer logo

## Relation between models

There exists a one to many relationship between a manufacturer and a model, meaning that a model has only one manufacturer but a manufacturer can have one or more models. This relationship is modeled with the next figure:

![](https://github.com/talamas/cs373-idb/blob/database/UML.png)

## Physical Model

This details the specific data types and properties of the models.

  \*  indicates the Models Primary Key

 ** indicates a Foreign Key

###Cars
| Attribute name | Type       |
| ------------- |-------------| 
| id* | Integer |
| make_id** | Integer   | 
| model | Unique String(80) |
|year| Integer |
|price| Integer|
|horsepower| Integer |

###Manufacturers
| Attribute name | Type       |
| ------------- |-------------| 
| id* | Integer |
| name | Unique String (80) | 
|avg_horsepower| Double |
|avg_price| Double|
|num_models| Integer |


