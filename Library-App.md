# Software Design Document (SDD)

## 1. Introduction
### 1.1 Purpose
This document outlines the design and specifications for a basic library application.

### 1.2 Scope
The application allows users to browse a catalogue of books, check out books, and initiate returns. Admin users can manage book inventory and validate returns, while publishers can add or remove books from the catalogue.

### 1.3 Definitions, Acronyms, and Abbreviations
- **SDD**: Software Design Document
- **OAuth**: Open Authorization

### 1.4 References
- IEEE 1016-2009 Standard for Software Design Descriptions

### 1.5 Overview
This document provides a detailed design, including system architecture, functional and non-functional requirements, and implementation plan.

## 2. System Overview
### 2.1 Description
The library application consists of three main user roles: Users, Admins, and Publishers, each with distinct functionalities and access levels.

### 2.2 Constraints
- The system is designed to handle a small server load.

### 2.3 Assumptions and Dependencies
- Users have access to the internet.
- The system relies on third-party OAuth for authentication.

## 3. Detailed Description
### 3.1 System Architecture
The system uses a client-server architecture with a frontend developed in HTML, CSS, and JavaScript, and a backend using Node.js, Express, and MongoDB.

### 3.2 System Functions
#### 3.2.1 User Functions
- View Catalogue
- Check Out Books
- Initiate Returns

#### 3.2.2 Admin Functions
- Manage Book Inventory
- Validate Returns

#### 3.2.3 Publisher Functions
- Manage Books
- View Catalogue

### 3.3 User Characteristics
- Users: General public who can browse and check out books
- Admins: Library staff who manage inventory and validate returns
- Publishers: Book publishers who can add or remove books from the catalogue

### 3.4 Assumptions and Dependencies
- Users must have a registered account to check out books
- Admin and Publisher functionalities require specific roles

### 3.5 Apportioning of Requirements
Requirements are divided among user roles to ensure clear access and functionality boundaries.

## 4. External Interface Requirements
### 4.1 User Interfaces
- Home Page (library/catalogue)
- Login Pages (library/user/login, library/admin/login, library/publisher/login)
- Admin Page (library/admin/catalogue)
- Publisher Page (library/publisher/catalogue)
- User Page (library/user/catalogue)
- Error Pages (404, 500)

### 4.2 Hardware Interfaces
No specific hardware interfaces required.

### 4.3 Software Interfaces
- OAuth for authentication
- MongoDB for database management

### 4.4 Communication Interfaces
HTTPS for secure communication between client and server.

## 5. System Features
### 5.1 Functional Requirements
#### 5.1.1 User Functionalities
- View Catalogue
- Check Out Books
- Initiate Returns

#### 5.1.2 Admin Functionalities
- Manage Book Inventory
- Validate Returns

#### 5.1.3 Publisher Functionalities
- Manage Books
- View Catalogue

### 5.2 Non-Functional Requirements
- Security: Encrypt all user data in transit and at rest, using industry-standard practices for password storage.
- Usability: Intuitive and easy to navigate for all user roles, with clear error messages and guidance.

## 6. Other Non-Functional Requirements
### 6.1 Security
- All user data must be encrypted in transit and at rest.
- Use industry-standard practices for password storage (e.g., hashing).

### 6.2 Usability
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
### Appendix A

#### Use Case

![Use Case Diagram](https://github.com/james-school-lunatuna31/CSE341-team/blob/main/Use%20case%20diagram%20-%20Use%20Case.svg)
##### Checkout Process

![Checkout Process Sequence](https://github.com/james-school-lunatuna31/CSE341-team/blob/main/Sequence%20diagram%20-%20Checkout.svg)

#### OAuth Process
![OAuth Sequence](https://github.com/james-school-lunatuna31/CSE341-team/blob/main/Use%20case%20diagram%20-%20OAuth%20Process.svg)

### Appendix B
API documentation for backend services.
