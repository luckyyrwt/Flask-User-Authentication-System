# AWS Architecture

## 1. Architecture Overview

This project follows a simple three-layer application architecture:

1. Presentation Layer – HTML, CSS and Bootstrap.
2. Application Layer – Python Flask running on Amazon EC2.
3. Database Layer – MySQL hosted on Amazon RDS.

## 2. Architecture Components

### Amazon EC2
- Hosts the Flask web application.
- Runs the Python application.
- Handles user registration, login and logout requests.
- Connects to Amazon RDS.

### Amazon RDS
- Provides a managed MySQL database.
- Stores user account information.
- Stores hashed passwords instead of plain-text passwords.

### Security Groups
- Control inbound and outbound network traffic.
- Allow application access through the configured application port.
- Allow MySQL connectivity on port 3306 from the EC2 instance.

## 3. Application Request Flow

1. User accesses the Flask application through a web browser.
2. The request reaches the EC2 instance.
3. Flask processes the request.
4. Flask connects to the RDS MySQL database when database operations are required.
5. MySQL returns the requested data.
6. Flask sends the response back to the user's browser.

## 4. Database Connectivity

The Flask application connects to Amazon RDS using:

- Database endpoint
- Database port
- Database username
- Database password
- Database name

These credentials are configured through environment variables in the `.env` file.

The `.env` file is excluded from Git using `.gitignore` to prevent accidental exposure of sensitive credentials.

## 5. Network Configuration

| Component | Port | Purpose |
|---|---:|---|
| Flask application | 5000 | Application access during testing |
| MySQL / RDS | 3306 | Database connectivity |
| SSH | 22 | Remote EC2 administration |

**Note:** Port 5000 was used for application testing. A production deployment should use a production WSGI server such as Gunicorn, typically behind Nginx and HTTPS.
