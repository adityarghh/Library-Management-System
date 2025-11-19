# Library Management System

A Python-based library management application with MySQL database connectivity for managing books, borrowers, and transactions.

## Project Overview

The Library Management System is designed to automate and simplify library operations. It allows librarians to manage books, register borrowers, handle book borrowing and returning, calculate fines for overdue books, and generate reports.

## Problem Statement

Traditional library management involves manual record-keeping, which is time-consuming and error-prone. This system provides a digital solution to efficiently manage library resources, track borrowing activities, and automate fine calculations.

## Target Users

- Library administrators
- Library staff
- Library members (borrowers)

## Features

### 1. Book Management Module
- Add new books with details (title, author, ISBN, genre, quantity)
- Update book information
- Delete books from inventory
- Search books by title, author, or genre
- View book availability status

### 2. Borrower Management Module
- Register new borrowers
- Update borrower information
- Remove borrowers from system
- View borrower details and history

### 3. Transaction Management Module
- Issue books to borrowers
- Record due dates
- Process book returns
- Track borrowing history
- Identify overdue books

### 4. Fine Management
- Automatically calculate fines for overdue returns
- Update fine records
- Track fine payments

### 5. Search and Reporting
- Search books by multiple criteria
- Generate availability reports
- View borrower activity reports
- Fine collection summaries

## Technologies Used

- **Programming Language**: Python 3.x
- **Database**: MySQL
- **Database Connector**: mysql-connector-python
- **Interface**: Command-line Interface (CLI) / GUI (optional)

## Functional Requirements

1. System shall allow adding, updating, and deleting book records
2. System shall manage borrower registration and information
3. System shall track book borrowing and returning transactions
4. System shall calculate fines based on overdue days
5. System shall provide search functionality for books
6. System shall generate reports on library operations

## Non-Functional Requirements

1. **Performance**: System should respond to queries within 2 seconds
2. **Security**: User authentication to prevent unauthorized access
3. **Usability**: Simple and intuitive interface for easy navigation
4. **Reliability**: Data integrity maintained through database constraints
5. **Maintainability**: Modular code structure for easy updates
6. **Error Handling**: Proper validation and error messages for invalid inputs

## Prerequisites

- Python 3.7 or higher
- MySQL Server 5.7 or higher
- pip (Python package manager)

## Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/library-management-system.git
   cd library-management-system
   ```

2. **Install required packages**
   ```bash
   pip install mysql-connector-python
   ```

3. **Set up MySQL Database**
   
   Open MySQL and create database:
   ```sql
   CREATE DATABASE library_db;
   ```

4. **Configure database connection**
   
   Update `config.py` with your MySQL credentials:
   ```python
   DB_HOST = 'localhost'
   DB_USER = 'root'
   DB_PASSWORD = 'your_password'
   DB_NAME = 'library_db'
   ```

5. **Run database setup script**
   ```bash
   python setup_database.py
   ```

6. **Run the application**
   ```bash
   python main.py
   ```

## Project Structure

```
library-management-system/
│
├── main.py                    # Main application file
├── config.py                  # Database configuration
├── setup_database.py          # Database initialization
│
├── models/
│   ├── book.py               # Book operations
│   ├── borrower.py           # Borrower operations
│   ├── transaction.py        # Transaction operations
│   └── fine.py               # Fine calculations
│
├── database/
│   └── db_connection.py      # Database connection
│
├── utils/
│   └── validation.py         # Input validation
│
├── README.md                  # Project documentation
├── statement.md              # Problem statement
└── requirements.txt          # Python dependencies
```

## Database Schema

**Books Table**
- book_id (Primary Key)
- title
- author
- isbn
- genre
- total_quantity
- available_quantity

**Borrowers Table**
- borrower_id (Primary Key)
- name
- email
- phone
- membership_id

**Transactions Table**
- transaction_id (Primary Key)
- book_id (Foreign Key)
- borrower_id (Foreign Key)
- borrow_date
- due_date
- return_date
- status

**Fines Table**
- fine_id (Primary Key)
- transaction_id (Foreign Key)
- amount
- paid_status

## How to Use

1. **Start the application**: Run `python main.py`
2. **Main Menu Options**:
   - Add/Update/Delete Books
   - Register/Update Borrowers
   - Issue Books
   - Return Books
   - Search Books
   - View Reports
   - Exit

3. **Example Workflow**:
   - Add books to the library
   - Register borrowers
   - Issue a book to a borrower
   - Return the book (fine calculated if overdue)

## Testing

- Test all CRUD operations for books and borrowers
- Test book borrowing and returning functionality
- Test fine calculation for overdue books
- Test search functionality
- Verify database updates after each operation

## Screenshots

(Add screenshots of your application here showing main menu, book management, transaction screens, etc.)

## Challenges Faced

- Setting up MySQL connectivity with Python
- Implementing proper date handling for due dates
- Designing efficient database schema
- Handling edge cases in fine calculation

## Future Enhancements

- Add web-based interface
- Email notifications for due dates
- Barcode scanning for books
- Book reservation system
- Multi-user login system
- Advanced analytics dashboard

## Author

Your Name  
Roll Number  
VIT University

## References

- Python Documentation: https://docs.python.org/
- MySQL Documentation: https://dev.mysql.com/doc/
- mysql-connector-python: https://dev.mysql.com/doc/connector-python/

---

**Academic Project** - First Year B.Tech  
Course: [Your Course Name]  
Semester: [Semester]
