1. Introduction
This document outlines the design and specifications for a basic library application. The application allows users to browse a catalogue of books, check out books, and initiate returns. Admin users have additional functionalities to manage book inventory and validate returns, while publishers can add or remove books from the catalogue.

2. System Overview
The library application consists of three main user roles: Users, Admins, and Publishers. Each role has distinct functionalities and access levels. The system uses OAuth for secure account management and includes various views to support the different user interactions.

3. Functional Requirements
3.1 User Functionalities
View Catalogue: Any user can view the library catalogue without logging in.
Check Out Books: Logged-in users can check out books, which will be shipped to their address.
Initiate Returns: Users can start a return process for books they have checked out.
3.2 Admin Functionalities
Manage Book Inventory: Admins can make book selections visible or private, and update the number of available books.
Validate Returns: Admins can view books marked for return and validate the return, which updates the book's status in the system.
3.3 Publisher Functionalities
Manage Books: Publishers can add or remove books from the catalogue. Removing a book will delete all copies of that book from the system.
View Catalogue: Publishers can view the catalogue similar to admins but with restricted editing capabilities.