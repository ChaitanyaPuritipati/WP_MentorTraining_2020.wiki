A database is a place where we store information for future use and also accessing them faster than storing them in standard files. We have two types of databases such as using standard relational tables and the other is without the use of tables or using JSON format. Here for our website, we utilized the services of Heroku Postgres to store user objects and book details.

***
## **Schema for User Object**
* Email which is of String type and also this is the primary key. This field should not be empty when the user is filling
* UserName which is of String type. This field should not be empty when the user is filling
* password which is of String type. This field should not be empty when the user is filling. This is encrypted string
* timestamp which is of Date type. This lets you know user registered time 

***
## **Schema for Books object**
* isbn which is of string type and also this is the primary key
* title which is of string type
* author which is of string type
* year which is of integer type