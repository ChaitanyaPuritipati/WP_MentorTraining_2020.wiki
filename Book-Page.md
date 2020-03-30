Book Page, is the component to display the book details clearly. Here the user will able to see the title of the book, year of publishing, author of the book. Along with them, the user will also be able to view the ratings and reviews given by the user for the particular book. User should also see the average rating given by the customers globally to the particular book. Here we have utilised the services of the good reads API to search for the book and find the average rating of the book. 

***
## **Implementation**
1. First when we click on the card hyperlink, we will send the specific book data to book page URL. 
2. In the book method, we will display the data within a container.
3. Using the jinja2 tag syntax, we will be passing the book data to the book.html. In the container above, we will display the title on the top. Below that, we will display the author to one corner of the title and year to the other corner. Below that, we will display the average rating given to the book. Next to that, we will display any reviews or comments given by the user
4. Format to the review is to display a box containing name, then rating and review below. Also, we will display the time stamp given by the user 
5. Next to that is another dropdown or star format for the user to rate again and also text box which is of form tag which is redirected to "/comment" route and there we will submit it to the database.

***
## **Testing**
* If the Users are trying to access directly the book page with inappropriate book details, so we need to handle unauthorized access
* If the website is displaying the content within the window or UI is appropriate