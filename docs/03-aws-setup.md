# AWS Setup and Configuration

## 1. Amazon EC2 Setup

Amazon EC2 was used to host the Flask web application.

Steps performed:

1. Opened the AWS Management Console.
2. Navigated to the EC2 service.
3. Launched an Ubuntu EC2 instance.
4. Selected an instance type.
5. Created or selected an SSH key pair.
6. Configured the security group.
7. Launched the instance.

## 2. Connecting to EC2

Connected to the Ubuntu instance using SSH from the local system.

Command:

```bash
ssh -i "your-key.pem" ubuntu@your-ec2-public-ip
```

The private key is used to authenticate the SSH connection.

## 3. Amazon RDS Setup

Amazon RDS was used to create a managed MySQL database.

Steps performed:

1. Opened Amazon RDS in the AWS Console.
2. Created a MySQL database instance.
3. Configured the database username and password.
4. Selected the required network and security settings.
5. Retrieved the database endpoint after creation.

## 4. Security Group Configuration

Security groups control network access to AWS resources.

### EC2 Security Group

- SSH (Port 22): Used for remote administration.
- Application Port (5000): Used to access the Flask application during testing.

### RDS Security Group

- MySQL (Port 3306): Allows database connectivity from the EC2 instance.

For better security, database access should be restricted to the EC2 security group rather than allowing access from the entire internet.

## 5. MySQL Client Installation

Installed the MySQL client on the Ubuntu EC2 instance.

Command:

```bash
sudo apt update
sudo apt install mysql-client -y
```

## 6. Connecting to Amazon RDS

Used the MySQL client to connect to the RDS database.

Command:

```bash
mysql -h your-rds-endpoint -P 3306 -u your-db-username -p
```

The `-p` option prompts for the database password.

## 7. Database Creation

Created the application database:

```sql
CREATE DATABASE flask_auth;
```

Selected the database:

```sql
USE flask_auth;
```

## 8. Project Deployment Directory

Created the application directory on EC2:

```bash
mkdir -p /home/ubuntu/flask-registration-login
cd /home/ubuntu/flask-registration-login
```

This directory contains the Flask application files and related resources.

## 9. AWS Resources Used

- Amazon EC2 – Application hosting.
- Amazon RDS – Managed MySQL database.
- Security Groups – Network access control.
- SSH Key Pair – Secure EC2 access.

**Security Note:** Actual database passwords, private keys and secret keys must never be committed to GitHub.
