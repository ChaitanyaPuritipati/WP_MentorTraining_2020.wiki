Register component is vital for any website since it gathers the information of the user that is required for the website. Before designing the component, it is essential to do research and understand which fields are essential for our website. Details we are collecting from the user are 

*        User Name
*        Email address
*        Password
*        Confirm Password (for authentication)

Once the user hits submit or register button, We are sending the request to the route("/register") in the flask server. In the server, we are first checking if the user has already registered or not. If user is already registered, we are redirecting the user to the index page and prompting a message that the user is already registered. Else, we are adding the user to the database and displaying a success message.

Login Component helps in authenticating the user traffic that is flowing into the website. We don't allow any unauthenticated user to come into our website and spoil the fun of the website, break the trust or norms between the user and us. So we have a highly encrypted authentication system. User will be able to login using the registered email and password they have given during the time of registration. In the backend, we will check if the credentials are valid or not by sending the details to "/auth" route. If valid, we will verify with encrypted password and authenticate the user. If not valid, we are displaying the appropriate message back to the user by redirecting him to the index page
 
***
**Implementation for register and login**

1. Upon User clicking the server index URL i.e "127.0.0.1:5000", we will redirect it to the route ("/"). It then redirects to the index method using python decorators. Here we are accessing the index.html page present in the templates directory. We send the rendered file using render_template method in the flask module.
2. Here the user has the option to either register or login.
3. Both the registration and login components are forms. Register component is a post method form which is connected to the "/register" route using the action attribute
4. Whereas login form is a post method form which is connected to the "/auth" route using the action attribute   
5. If the user fills the details within the register column, and submits by clicking the register button. We are redirecting it to "/register" which is internally connected to the register method using python decorators. Inside the register method, we are accessing the form details using the requests module in the flask.
6. We are checking if the user is already present or not using the query filter in the sqlalchemy which I will mention in the server-side description in detail. If not present, we will create User object with the variables asked in the form. Then we will add the object to the database using the add method and then commit the changes. Note, Here we are adding encrypted password instead of normal password for security purposes. We have brypt module present in the passlib. If present, we are sending a flash message to the user saying user is already present 
7. For the login, we are collecting email and password using the form and redirecting them "/auth" route which is in turn connected to the auth method using python decorators. 
8. Inside the auth method, we access the variables using request.form and then checking for if the user is present in the database or not. If not, we send a flash message asking the user to register first to login. If the user is present, then we check against the encrypted password using bcrypt.verify() method. If the credentials do not match, we send the user a flash message that credentials did not match. Else we redirect him to the home page.    
 