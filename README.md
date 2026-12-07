# COM5013
# Library Management System

## Overview

This project was developed for the COM5013 Algorithms and Data Structures module. It is a Library Management System written in Python that allows users to manage a collection of books through a menu-driven interface.

The system allows users to search for books, borrow and return books, reserve unavailable books and manage waiting lists. It was designed to demonstrate the use of different data structures and algorithms within a real-world scenario.

## Features

- Display all books
- Search for books by ISBN
- Search for books by title
- Borrow books
- Return books
- Reserve unavailable books
- View waiting lists
- Sort books alphabetically by title
- Add new books to the library
- Load book data from a CSV file

## Data Structures Used

### Dictionary (Hash Table)

A Python Dictionary is used to store books using the ISBN as the key. This allows books to be located quickly and efficiently.

### Queue

A Queue implemented using Python's `deque` structure is used to manage reservations and waiting lists. This ensures users receive books in the order their reservations were made.

## Algorithms Used

### Linear Search

Used when searching for books by title. This allows users to search using keywords rather than needing the exact title.

### Merge Sort

Used to sort books alphabetically by title.

### Insertion Sort Principles

Used when adding new books to maintain the sorted collection without needing to sort the entire dataset again.

## File Structure

```text
book.py
library.py
sorting.py
test_data.py
main.py
Library_test_data.csv
```

## How to Run

1. Download or clone the repository.
2. Open the project folder in VS Code.
3. Run:

```bash
python main.py
```

5. Use the menu options to interact with the system.

## Testing

The system was tested using a CSV dataset containing over 11,000 books. Functional, boundary and error testing were carried out to ensure all features behaved as expected.

## Future Improvements

- Add persistent file saving
- Add user accounts and authentication
- Add overdue notifications
- Develop a user interface
