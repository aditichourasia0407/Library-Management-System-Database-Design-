# Library-Management-System-Database-Design-
🔹 Overview

This project is a Library Management System (LMS) designed to efficiently manage books, members, transactions, and staff in a library. The primary focus of this project is on the database design, which ensures structured data storage, optimized queries, and smooth management of everyday library operations.

🔹 Objectives

To create a normalized relational database schema for a library system.

To support essential operations like adding books, issuing/returning books, managing users, and handling late fees.

To ensure data integrity and reduce redundancy by using proper database design principles.

🔹 Key Entities & Relationships

The system is designed around the following core entities:

Books – Stores details of all books (title, author, ISBN, category, etc.).

Members – Stores details of registered library members.

Staff – Manages operations like book issue/return and member management.

Transactions – Records book issue, return, and fine details.

Categories/Genres – Organizes books into different sections.

The relationships are established using Primary Keys (PK) and Foreign Keys (FK) to maintain referential integrity.

🔹 Database Schema (ER Diagram Highlights)

One-to-Many: One member can borrow many books.

Many-to-Many: Books and authors (a book can have multiple authors, and an author can write multiple books).

One-to-Many: One staff member can handle multiple transactions.

🔹 Features Supported

📖 Book Management – Add, update, delete, and search books.

👤 Member Management – Register, update, and track library members.

🔄 Book Issue & Return – Track due dates and maintain transaction history.

💰 Fine Calculation – Automatically manage late return penalties.

📊 Reports & Queries – Generate insights like most borrowed books, active members, and pending fines.
