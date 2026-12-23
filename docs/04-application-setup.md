# Flask Application Setup

## 1. Navigate to Project Directory

Moved to the project directory on the EC2 instance.

```bash
cd /home/ubuntu/flask-registration-login
```

## 2. Install Python and Virtual Environment Support

Updated Ubuntu package information and installed Python virtual environment support.

```bash
sudo apt update
sudo apt install python3-pip python3.14-venv -y
```

## 3. Create a Virtual Environment

Created a Python virtual environment to isolate project dependencies.

```bash
python3 -m venv venv
```

Activated the virtual environment:

```bash
source venv/bin/activate
```

After activation, the terminal displays `(venv)`.

## 4. Install Project Dependencies

Upgraded pip:

```bash
pip install --upgrade pip
```

Installed the required Python packages:

```bash
pip install -r requirements.txt
```

### requirements.txt

The project uses the following dependencies:

- Flask – Web application framework.
- mysql-connector-python – Connects Python to MySQL.
- python-dotenv – Loads environment variables from `.env`.
- Flask-WTF – Provides CSRF protection.

## 5. Configure Environment Variables

Created a `.env` file to store database credentials and application configuration.

Example `.env.example`:

```text
DB_HOST=your-rds-endpoint
DB_PORT=3306
DB_USER=your-db-username
DB_PASSWORD=your-db-password
DB_NAME=flask_auth
SECRET_KEY=your-secret-key
FLASK_DEBUG=0
```

The actual `.env` file contains the real configuration values and is excluded from GitHub using `.gitignore`.

## 6. Application Configuration

The Flask application uses environment variables to:

- Connect to the Amazon RDS MySQL database.
- Set the Flask secret key.
- Configure debug mode.
- Manage application sessions.

## 7. Run the Flask Application

Started the Flask application using:

```bash
python app.py
```

The application was configured to listen on `0.0.0.0` on port `5000` for browser access during testing.

## 8. Application Testing

Opened the EC2 public IP address with port 5000 in a web browser.

Example:

```text
http://your-ec2-public-ip:5000
```

Tested the registration and login functionality through the browser.

**Note:** Flask's built-in development server is suitable for testing, not production deployment. A production setup should use Gunicorn or another production WSGI server.
