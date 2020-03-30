The server is a very key component in running websites. A server should be capable of handling huge amounts of traffic, should be capable of redirecting to correct URLs, send the appropriate information, maintain the privacy of the user personal information, rendering the specific HTML pages to the browser etc.. Server plays a key role in handling whatever request the user makes. It should also be in a position to authenticate the user, create sessions and also connect to the database to store the information. Here we used FLASK framework within the python package. Other alternatives could be to use node which is written in javascript. 

***
## **Implementation**
1. Here we have implemented the server using flask module in the python. Then we have set the FLASK_APP to application.py file. Then we have set the FLASK_DEBUG mode on to dynamically update the website on modifying the server files 
2. Then we have set the DATABASE_URL to PostgreSQL URL provided by Heroku add ons. We have preferred the services of Heroku to explore the cloud and its potential.
3. Within the application.py, we have SQLALCHEMY module to connect to the database. We have used orm structure to create schemas and add the objects to the database
4. we have used login sessions to authenticate the users. Also, we have implemented a login manager module in the flask_login module. It provided the services of storing current_user, logout_user, login_required etc..
5. We have used redirect module in flask to redirect to different pages based on the authentication
6. We have imported bcrypt module to do encryption for the password as we believe user security is more important
7. We have stored the book details by running separate python script which connects to the database and add the books to books table