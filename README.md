# oddball-code-challenge-repo-1754948828826

# Coding Challenge

## Problem Description
You are tasked with creating a simple library management system. The system should allow users to manage books, authors, and loans. The functionality includes adding new books, registering authors, loaning books to users, and returning them.

## Requirements
1. **Book Management**
   - Add new books to the library.
   - Retrieve a list of all books.
   - Search for books by title or author.

2. **Author Management**
   - Add new authors.
   - Retrieve a list of all authors.

3. **Loan Management**
   - Loan a book to a user.
   - Return a loaned book.
   - Retrieve a list of currently loaned books.

## Technical Specifications
- Use Python for the implementation.
- The code should be structured using Object-Oriented Programming principles.
- It should handle exceptions and have basic input validation.
- Implement unit tests for all major functionalities.
- Use a simple in-memory data structure (like lists or dictionaries) to store data.

### Starter Code
Below are several starter code files to help you get started. These files contain intentional bugs that you will need to identify and fix.

### `library.py`
```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author
        self.is_loaned = False

class Author:
    def __init__(self, name):
        self.name = name

class Library:
    def __init__(self):
        self.books = []
        self.authors = []
        self.loaned_books = []

    def add_book(self, title, author_name):
        author = Author(author_name)
        book = Book(title, author)
        self.books.append(book)

    def find_book(self, title):
        for book in self.books:
            if book.title == title:
                return book
        return None

    def loan_book(self, title):
        book = self.find_book(title)
        if book and not book.is_loaned:
            book.is_loaned = True
            self.loaned_books.append(book)
        else:
            print("Book not found or already loaned.")

    def return_book(self, title):
        book = self.find_book(title)
        if book and book.is_loaned:
            book.is_loaned = False
            self.loaned_books.remove(book)
        else:
            print("Book not found or not loaned.")
```

### `test_library.py`
```python
import unittest
from library import Library

class TestLibrary(unittest.TestCase):
    def setUp(self):
        self.library = Library()
        self.library.add_book("The Great Gatsby", "F. Scott Fitzgerald")

    def test_loan_book(self):
        self.library.loan_book("The Great Gatsby")
        self.assertTrue(self.library.books[0].is_loaned)

    def test_return_book(self):
        self.library.loan_book("The Great Gatsby")
        self.library.return_book("The Great Gatsby")
        self.assertFalse(self.library.books[0].is_loaned)

    def test_find_book(self):
        book = self.library.find_book("The Great Gatsby")
        self.assertIsNotNone(book)
        self.assertEqual(book.title, "The Great Gatsby")

if __name__ == '__main__':
    unittest.main()
```

### `main.py`
```python
from library import Library

def main():
    library = Library()
    library.add_book("To Kill a Mockingbird", "Harper Lee")
    
    while True:
        action = input("Would you like to (1) loan a book, (2) return a book, or (3) exit? ")
        if action == '1':
            title = input("Enter the book title to loan: ")
            library.loan_book(title)
        elif action == '2':
            title = input("Enter the book title to return: ")
            library.return_book(title)
        elif action == '3':
            break
        else:
            print("Invalid action.")

if __name__ == "__main__":
    main()
```

## Evaluation Criteria
- Code Quality: Clean, readable, and well-structured code.
- Functionality: All required functionalities must work as intended without errors.
- Testing: Adequate coverage of unit tests with meaningful assertions.
- Bug Fixes: Identifying and fixing bugs in the starter files.

## Submission Instructions
1. Fork this repository.
2. Implement the challenge in your own repository.
3. Ensure all tests pass.
4. Submit a pull request with your solution.

Good luck, and happy coding!