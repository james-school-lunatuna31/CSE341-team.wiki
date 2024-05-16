# Software Design Document (SDD) for Basic Library Application

## 1. Introduction
This document outlines the design and specifications for a basic library application. The application allows users to browse a catalogue of books, check out books, and initiate returns. Admin users have additional functionalities to manage book inventory and validate returns, while publishers can add or remove books from the catalogue.

## 2. System Overview
The library application consists of three main user roles: Users, Admins, and Publishers. Each role has distinct functionalities and access levels. The system uses OAuth for secure account management and includes various views to support the different user interactions.

## 3. Functional Requirements

### 3.1 User Functionalities
- **View Catalogue**: Any user can view the library catalogue without logging in.
- **Check Out Books**: Logged-in users can check out books, which will be shipped to their address.
- **Initiate Returns**: Users can start a return process for books they have checked out.

### 3.2 Admin Functionalities
- **Manage Book Inventory**: Admins can make book selections visible or private, and update the number of available books.
- **Validate Returns**: Admins can view books marked for return and validate the return, which updates the book's status in the system.

### 3.3 Publisher Functionalities
- **Manage Books**: Publishers can add or remove books from the catalogue. Removing a book will delete all copies of that book from the system.
- **View Catalogue**: Publishers can view the catalogue similar to admins but with restricted editing capabilities.

## 4. System Architecture

### 4.1 Database Schema
The database consists of five collections:
1. **Users**: Stores user information including username, password, email, address, and phone number.
2. **Admins**: Stores admin information including username, password, and employee ID.
3. **Publishers**: Stores publisher information including username, password, publisher ID, and company name.
4. **Catalogue**: Stores book information including title, ISBN, available count, date published, description, category, audience, and publisher.
5. **Transactions**: Stores transaction details including checkout date, return-by date, checked-out-by user, returned-by admin, and pending return status.

### 4.2 Security
- **OAuth**: Used to secure all user accounts ensuring authentication and authorization.

## 5. Detailed Design

### 5.1 Data Model

#### Book
- Title
- ISBN
- Available Count
- Date Published
- Description
- Category (fiction/non-fiction/movie/etc.)
- Audience (kid, student, adult, etc.)
- Publisher

#### User
- Username
- Password
- Email
- Address
- Phone

#### Admin
- Username
- Password
- Employee ID

#### Publisher
- Username
- Password
- Publisher ID
- Company Name

#### Transaction
- Checkout Date
- Return By Date
- Checked Out By User
- Returned By Admin (if returned, pending if in progress, and checkout out if the return has not started yet)

### 5.2 User Interface Design

#### 5.2.1 Home Page (library/catalogue)
- **Catalogue Display**: Lists books with details such as title, ISBN, and availability status.
- **Book Details**: Clicking on a book shows more information.
- **Login Button**: Prompts users to log in for checkout.

#### 5.2.2 Login Pages
- **User Login (library/user/login)**: Username and password fields with validation.
- **Admin Login (library/admin/login)**: Employee ID and password fields with validation.
- **Publisher Login (library/publisher/login)**: Publisher ID and password fields with validation.

#### 5.2.3 Admin Page (library/admin/catalogue)
- **Edit Inventory**: Allows admins to edit book fields and manage visibility.
- **Transactions Tab**: Shows completed and pending returns, with options to complete returns.

#### 5.2.4 Publisher Page (library/publisher/catalogue)
- **Edit Books**: Allows publishers to edit certain book fields and delete books.
- **Add New Book**: Allows publishers to add new books to the catalogue.

#### 5.2.5 User Page (library/user/catalogue)
- **Checkout Books**: Allows logged-in users to check out books.
- **Transactions Tab**: Shows user’s past and current transactions with return options.

#### 5.2.6 Error Pages
- **404 Page**: Displays when a page is not found.
- **500 Page**: Displays when a server error occurs.

## 6. Non-Functional Requirements

### 6.1 Performance
- The system should handle lots of users, but we only will add about 10.
- Response time for database is negligible given render deployment

### 6.2 Security
- All user data must be encrypted in transit and at rest.
- Use industry-standard practices for password storage (e.g., hashing).

### 6.3 Usability
- The application should be intuitive and easy to navigate for all user roles.
- Provide clear error messages and guidance for users.

## 7. Implementation Plan

### 7.1 Development Tools
- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js, Express
- **Database**: MongoDB
- **Authentication**: OAuth 2.0

### 7.2 Milestones
1. **Week 5**: Set up project structure and database schema.
2. **Week 6**: Implement user functionalities and basic UI.
3. **Week 7**: Implement admin and publisher functionalities, testing, debugging, and deployment.

## 8. Glossary
- **OAuth**: An open standard for access delegation commonly used as a way to grant websites or applications limited access to user information.
- **CRUD**: Create, Read, Update, Delete operations in a database.

## 9. Appendices
- **Appendix A**: Detailed use case diagrams and sequence diagrams.
- **Appendix B**: API documentation for backend services.
