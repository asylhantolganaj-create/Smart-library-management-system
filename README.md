#  Library Management System

## Project Description

Library Management System is a desktop-based Python application developed using Tkinter and JSON file storage.

The project demonstrates Object-Oriented Programming (OOP), modular programming, decorators, generators, exception handling, file handling, and unit testing in a practical application.

The system allows users to:
- add books
- search books
- borrow books
- return books
- delete books
- save data permanently

The application is lightweight, simple to use, and does not require external libraries.



# Project Structure

```text
Library_Management_System/

├── tests/
│   └── test_library.py
│
├── book.py
├── library.py
├── file_manager.py
├── main.py
├── README.md
└── report.docx
```

---

# OOP Principles

## Encapsulation

The project uses `Book` and `Library` classes to encapsulate data and operations.

### Book class stores:
- title
- author
- year
- status

### Library class manages:
- adding books
- deleting books
- borrowing books
- returning books
- searching books

---

## Abstraction

The user interacts only with the graphical interface without accessing internal implementation details.

Main operations are abstracted through methods:
- `add_book()`
- `delete_book()`
- `borrow_book()`
- `return_book()`
- `search_book()`

---

## Modular Programming

The project is separated into multiple modules for better readability and maintainability.

| File              | Purpose                  |
|-------------------|--------------------------|
| `main.py`         | GUI and user interaction |
| `library.py`      | Main business logic      |
| `book.py`         | Book model               |
| `file_manager.py` | JSON file operations     |
| `test_library.py` | Unit testing             |

---

# Advanced Python Features

## Decorators

A custom decorator `log_action` is used to log library actions before and after execution.

Example:

```python
@log_action
def add_book(self, book):
    self.books.append(book)
```

---

## Generators

A generator is used to iterate through available books efficiently.

Example:

```python
def available_books_generator(self):
    for book in self.books:
        if book.status == "Available":
            yield book
```

---

## Exception Handling

Exception handling is used for safer file operations and user input validation.

Example:

```python
except FileNotFoundError:
    return []
```

The program handles:
- invalid input
- duplicate books
- missing files
- incorrect year format
- unavailable books

---

# GUI Design

The graphical user interface was created using Tkinter.

The interface includes:
- input fields
- buttons
- listbox
- scrollbar
- message boxes
- dynamic updates

Available operations:
- Add Book
- Search Book
- Delete Book
- Borrow Book
- Return Book

The interface is simple, user-friendly, and easy to navigate.


#  Functionalities

## Add Book

Adds a new book to the library.

---

## Search Book

Searches books by title using case-insensitive search.

---

## Delete Book

Deletes the selected book after confirmation.

---

## Borrow Book

Changes book status:

```text
Available → Borrowed
```

---

## Return Book

Changes status:

```text
Borrowed → Available
```

---

## Duplicate Protection

The system prevents duplicate books from being added.



# Architecture Overview

```text
GUI (Tkinter)
       ↓
Library Logic
       ↓
File Manager
```


Testing

Unit tests were created using the `unittest` module.

Tested functions:
- `add_book()`
- `delete_book()`
- `borrow_book()`
- `return_book()`

Run tests:

```bash
python -m unittest discover tests
```

Example output:

```text
test_add_book ... ok
test_delete_book ... ok
test_borrow_book ... ok
test_return_book ... ok
```



# Demonstration

## GUI Window

<img width="454" height="348" alt="image" src="https://github.com/user-attachments/assets/b5dc4edf-ec57-4417-afcd-4ee7c1a3aecf" />


## Adding Books

<img width="581" height="386" alt="image" src="https://github.com/user-attachments/assets/c554e9b5-b2e2-48ff-bb9c-9ee3c5e6413b" />


## Searching Books

<img width="451" height="342" alt="image" src="https://github.com/user-attachments/assets/74b2b06d-cb4b-4b81-8d40-7e0ffd7b6c1f" />



# Learning Outcomes

This project helped improve understanding of:
- Object-Oriented Programming
- modular architecture
- GUI development with Tkinter
- decorators
- generators
- exception handling
- unit testing
- file handling

---

# Challenges

Main challenges during development:
- synchronizing GUI updates
- organizing project modules
- configuring Tkinter widgets
- validating user input


#  Future Improvements

Possible future features:
- SQLite database
- dark mode
- ISBN support
- categories and genres
- export to Excel/PDF
- multi-user system
- due dates for borrowed books


# Project Value

This project demonstrates:
- GUI development
- Object-Oriented Programming
- modular design
- decorators
- generators
- file handling
- testing
- exception handling

The system is simple, maintainable, scalable, and easy to extend in future versions.



#  Conclusion

Library Management System is a practical desktop application for managing books in a digital library environment.

The project successfully combines GUI development, Object-Oriented Programming, modular programming, and file handling into one complete system.

The application is fully functional, easy to use, and demonstrates important Python development concepts in practice.
