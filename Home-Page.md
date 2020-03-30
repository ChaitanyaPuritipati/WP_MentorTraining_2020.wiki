Home Page, is the component which provides the user with search box along with a logout button. Here the user will able to search for the books by typing the title or author or ISBN id. On a successful search, the user will be able to see the all the books matching the query. On a unsuccessful search, we display that no results match your query. Along with the search box, the user will have a logout button to logout of the session at any point of time. The searches for the books are made in our database of 5000 books stored on our SQL Database.

***
## **Implementation**
The following are the visual elements and the background functionalities of the Home Page of the user.
1. A drop down is provided to the user, where they can select which category of search they'd prefer. Search based on author or title or ISBN id. 
2. The drop down is implemented with the help of form, select and option tags.
3. The user will have an input box where they can type their query.
4. A search button is provided to the user, on clicking it POST method to the "/search" URL is triggered.
5. A function search() is assigned to the URI "/search" with the help of python decorator.
6. In search function, the drop down selected and the data entered in the search box is fetched with the help of request.form.
7. Depending on the drop down selected, the query will be processed by filter_by() message in that particular column.
8. All the data fetched will be sent back to the home page where the book results will be displayed.
9. If no results are found, "no results match your query" will be displayed on the home page.
10. By default, the author option will be selected in the drop down.

***
## **Test-cases**
Test-case - Author option is selected in the drop down and user queries a valid author in the database.
Expected Behaviour - Books pertaining to the queried author should be displayed

Test-case - Title option is selected in the drop down and user queries a valid title in the database.
Expected Behaviour - Books pertaining to the queried title should be displayed

Test-case - ISBN option is selected in the drop down and user queries a valid ISBN in the database.
Expected Behaviour - Books pertaining to the queried ISBN should be displayed

Test-case - Author option is selected in the drop down and user queries a invalid author in the database.
Expected Behaviour - "No results match your query" should be displayed

Test-case - Title option is selected in the drop down and user queries a invalid title in the database.
Expected Behaviour - "No results match your query" should be displayed

Test-case - ISBN option is selected in the drop down and user queries a invalid ISBN in the database.
Expected Behaviour - "No results match your query" should be displayed