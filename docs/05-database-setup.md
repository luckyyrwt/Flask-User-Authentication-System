# MySQL Database Setup

## 1. Database Overview

Amazon RDS MySQL was used as the database service for the Flask User Authentication System.

The database stores registered user information, including names, email addresses and hashed passwords.

## 2. Create Database

Connected to the RDS MySQL instance using the MySQL client.

Created the application database:

```sql
CREATE DATABASE flask_auth;
```

Selected the database:

```sql
USE flask_auth;
```

## 3. Create Users Table

Created a table named `users` to store registered user information.

The SQL commands are maintained in the project's `schema.sql` file.

```sql
USE flask_auth;

CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Table Columns

| Column | Description |
|---|---|
| id | Unique ID for each user |
| name | User's name |
| email | User's email address; must be unique |
| password_hash | Stores the hashed password |
| created_at | Records account creation time |

## 4. Execute schema.sql

Used the MySQL `SOURCE` command to execute the SQL file.

```sql
SOURCE /home/ubuntu/flask-registration-login/schema.sql;
```

This creates the users table if it does not already exist.

## 5. Verify Table Structure

Used the following command to check the table structure:

```sql
DESCRIBE users;
```

This displays the table columns, data types and constraints.

## 6. Verify Registered Users

After registering through the Flask application, verified that user records were stored in RDS.

```sql
SELECT id, name, email, created_at FROM users;
```

This query displays account details without exposing password hashes.

## 7. Flask and MySQL Connectivity

The Flask application connects to the RDS database using the `mysql-connector-python` package.

Database credentials are loaded from environment variables using `python-dotenv`.

The application performs database operations such as:

- Checking whether an email already exists.
- Inserting new user records.
- Retrieving user information during login.
- Verifying stored password hashes.

## 8. Password Security

Passwords are not stored as plain text.

The application uses Werkzeug password hashing functions:

- `generate_password_hash()` – Creates a password hash during registration.
- `check_password_hash()` – Verifies the entered password during login.

## 9. Database Outcome

Successfully connected the Flask application to Amazon RDS MySQL.

Verified that user registration data was stored in the `users` table and could be retrieved through SQL queries.
