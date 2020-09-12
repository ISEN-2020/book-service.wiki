Welcome to the book-service wiki!


# Functions :

**connect()**
This function allows you to connect to the database. You have to update the following information in the connectionstring: username, password, servername, ip, port, nameofDatabase. 

**addBooks()**
This function allows you to add a book to the database: library.
The function takes in parameters : the id, the title of the book, the author, the type, the date of publication, its availability and the quantity.

**getBooks()**
This function returns the list of books saved in the database: library. The function does not take any parameter as input.

**updateBook()**
Cette fonction permet de mettre a jour les informations au sujet d'un livre.

**deleteBook()**
This function allows you to delete a book from the database: library.
The function takes in parameters : the title of the book and its author.

# API :
The api is created thanks to Express. It allows another team to interact with our functions through http commands.
