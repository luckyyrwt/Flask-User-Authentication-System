# Flask User Authentication System

A Python Flask web application that allows users to register, log in, and access a protected dashboard.

## Technologies Used

- Python
- Flask
- MySQL
- AWS EC2
- Amazon RDS
- HTML, CSS, Bootstrap
- Git and GitHub

## Features

- User registration and login
- Password hashing using Werkzeug
- Duplicate email protection
- Session-based authentication
- Protected dashboard
- CSRF protection
- MySQL database integration

## AWS Architecture

- Amazon EC2: Hosts the Flask application.
- Amazon RDS: Stores user account information.
- MySQL: Database used by the application.

## Project Structure

```text
flask-registration-login/
├── app.py
├── requirements.txt
├── schema.sql
├── .env.example
├── .gitignore
├── static/
│   └── style.css
└── templates/
    ├── base.html
    ├── login.html
    ├── register.html
    ├── dashboard.html
    └── 404.html
```

## Application Screenshots

### Login Page
![Login Page](screenshots/Login%20page.png)

### Registration Page
![Registration Page](screenshots/Create%20account.png)

### Successful Registration & Dashboard
![Dashboard](screenshots/Successful%20registrationdashboard.png)

### MySQL Database Verification
![Database](screenshots/MySQL%20stored%20account.png)
