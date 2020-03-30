Home Page is the component where the user can access the search bar tag where he/she can search for the books. For authentication purpose, this page can also be accessed by logged in users. If any user wants to enter to the website using the URL, he can be sent back based authentication. Logged In users wants to log out their details after their work is done. So we have provided the logout option to the user. Inside the search bar, the user can look for specific books either using ISBN ids or using the title of the book or using authors. So we have made the task of the user easier by providing him with the drop-down to select the category he wishes to search for. This will result in a faster search query and better user experience. Once the user clicks the search button, based on the query, we will use cards component in the bootstrap to display the results. The searches for the books are made in our database of 5000 books stored in the books table

***
## **Implementation**
1. Before entering the home URL i.e("/welcome"), we need to authenticate the user. We can do that using by either sessions or login manager present in the flask_login module. I have implemented using login manager within flask_login module
2. After login with the right credentials, we can create a session variable using the user variables. Then we can access this session variables even if the user closes the website and opens it again. So now before entering the home URL, we can check there if the session variable is created or not. If it is not, we can redirect to login UI page.
3. The above process can be applied before calling the log out from the logout button. Because the user can't log out without signing in.  
4. We are creating a new search form tag which contains search bar, dropdown and search button
5. A search bar is an input tag which is of text type and allows the user to enter the text for his search
6. In the drop-down, we have categories such as ISBN, Title and Author
7. By default, the drop-down is selected to Title. So we will validate if the user entered the text or not. If he enters, we will send the same to "/search" route. In the search method, we will collect the details using request and using the query tag, we will look for the book details in the books table.
8. We will be implementing substring matching here because user may not be sure of exact details. So based on the given partial input, we will make a substring search with the category. 
9. Then the results are displayed individually using cards. Within the cards, we have details such as book title, author name and year. Each card is a hyperlink and can be redirected to an individual book page

***
## **Test-cases**
* Test-case - Author option is selected in the drop-down and user queries a valid author in the database.
  Expected Behaviour - Books pertaining to the queried author should be displayed

* Test-case - Title option is selected in the drop-down and user queries a valid title in the database.
  Expected Behaviour - Books pertaining to the queried title should be displayed

* Test-case - ISBN option is selected in the drop-down and user queries a valid ISBN in the database.
  Expected Behaviour - Books pertaining to the queried ISBN should be displayed

* Test-case - Author option is selected in the drop-down and user queries an invalid author in the database.
  Expected Behaviour - "No results match your query" should be displayed

* Test-case - Title option is selected in the drop-down and user queries an invalid title in the database.
  Expected Behaviour - "No results match your query" should be displayed

* Test-case - ISBN option is selected in the drop-down and user queries an invalid ISBN in the database.
  Expected Behaviour - "No results match your query" should be displayed 