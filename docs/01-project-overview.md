# Flask User Authentication System

## 1. Project Overview

The Flask User Authentication System is a Python-based web application that allows users to create an account, log in securely, and access a protected dashboard.

The application uses Flask for backend development and MySQL for storing user account information. It is hosted on an AWS EC2 instance, while Amazon RDS provides the managed MySQL database.

## 2. Project Objectives

- Build a user registration and login system.
- Store user information in a MySQL database.
- Secure passwords using password hashing.
- Implement session-based authentication.
- Restrict dashboard access to authenticated users.
- Deploy the application using AWS services.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| MySQL | Relational database |
| AWS EC2 | Application hosting |
| Amazon RDS | Managed database service |
| HTML | Web page structure |
| CSS | Styling |
| Bootstrap | Responsive user interface |
| Git and GitHub | Version control and project hosting |

## 4. Main Features

1. User Registration
2. User Login and Logout
3. Password Hashing using Werkzeug
4. Duplicate Email Protection
5. Session-based Authentication
6. Protected Dashboard
7. CSRF Protection
8. MySQL Database Integration

## 5. Project Workflow

1. A new user opens the registration page.
2. The user enters their name, email, and password.
3. Flask validates the submitted information.
4. The password is hashed before being stored in MySQL.
5. The user can log in using their registered credentials.
6. Flask verifies the password hash.
7. After successful authentication, a session is created.
8. The authenticated user can access the dashboard.
9. The user can log out to end the session.

## 6. AWS Services

- **Amazon EC2:** Runs and hosts the Flask application.
- **Amazon RDS:** Hosts the MySQL database.
- **MySQL:** Stores user account records.

## 7. Project Outcome

Successfully developed and deployed a Flask-based authentication application using AWS EC2 and Amazon RDS. Tested user registration, login, dashboard access, and database record storage.
