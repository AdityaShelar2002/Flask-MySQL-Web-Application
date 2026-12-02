# 🚀 CloudLab - Flask with MySQL Web Application

A CloudLab project built with **Python, Flask,
MySQL/MariaDB, HTML, and CSS**. The application supports user
registration, user login, an administrator login page, and a user
dashboard. It stores account information in MySQL and uses password
hashing to avoid storing user passwords as plain text.

##  📖 Project Overview

The project demonstrates: - Building a web application with Python
Flask. - Creating a frontend with HTML and CSS. - Connecting Flask to a
MySQL/MariaDB database. - Registering users and authenticating login
details. - Hashing passwords before storing them in the database. -
Reading configuration from a `.env` file. - Running the application on
an AWS EC2 Linux instance.

## 🎯 Objectives

1.  Build a web application using Python and Flask.
2.  Connect the Flask application to a MySQL database.
3.  Implement user registration and login.
4.  Store user passwords as password hashes rather than plain text.
5.  Provide separate user and administrator access.
6.  Display account information from the database.
7.  Configure application settings through environment variables.
8.  Deploy and test the application on a cloud instance.

## 🛠️ Technologies Used

| Technology | Use |
|:---|:---|
| Python | Backend programming |
| Flask | Web application framework and routes |
| HTML | Page structure |
| CSS | Page design and styling |
| MySQL / MariaDB | Stores user account data |
| Werkzeug Security | Password hashing and hash verification |
| python-dotenv | Loads settings from the `.env` file |
| AWS EC2 | Cloud hosting environment |
##  📋 Main Features

1.  **Home page:** Displays the landing page and database
    connection status.
2.  **User registration:** Accepts user details and saves the account in
    MySQL.
3.  **User login:** Checks the submitted password against the stored
    password hash.
4.  **User dashboard:** Displays account information such as user ID,
    username, email, role, and registration date.
5.  **Admin login:** Provides a separate login page for administrator
    access.
6.  **Database integration:** Stores and retrieves account records from
    the `cloud_test_db` database.
7.  **Environment configuration:** Keeps database and Flask settings in
    a `.env` file.

## 🏗️ Simple Project Workflow

``` mermaid
flowchart TD
    A([Start]) --> B[Open CloudLab]
    B --> C[Flask + MySQL]
    C --> D[Home Page]
    D --> E{Select Action}
    E --> F[Register]
    E --> G[User Login]
    E --> H[Admin Login]
    F --> I[Save User Details]
    G --> J[Verify Credentials]
    H --> K[Verify Admin]
    I --> L[Dashboard]
    J --> L
    K --> L
    L --> M([Logout])
```

## 🔐 Password Hashing and Cryptographic Dependency

The application stores a **password hash** in the `password_hash` column
instead of storing the original user password.

The database screenshot shows a hash value with a `scrypt` prefix and
parameters. This is consistent with the scrypt password-hashing format
used by Werkzeug.

**Important:** Password hashing is one-way. The application does not
decrypt the stored hash. During login, it uses `check_password_hash()`
to verify the entered password against the saved hash.

If your application code uses a different hashing library or method,
update this section to match the actual implementation. The `scrypt`
prefix visible in the database screenshot is the reason this README
describes Werkzeug's scrypt format.

## 🗄️ Database Details

The screenshots show the database name as `cloud_test_db` and the table
name as `users`.

### Users table fields

  | Column         |   Purpose |
  |--| --|
  | `id` |             Unique user ID |
  | `username` |       User's name |
  | `email` |           User's email address |
  | `password_hash` |   Hashed password |
  | `role`   |         Account role, such as `user` or `admin` |
  | `created_at` |     Account registration date and time |

Example query to view user records:

``` sql
USE cloud_test_db;

SELECT id, username, email, password_hash, role, created_at
FROM users;
```

The screenshot confirms these column names. Use your existing table
schema rather than recreating the table if it is already present.

## ⚙️ Environment Configuration

The screenshot shows these configuration settings:

-   MySQL host: `localhost`
-   MySQL port: `3306`
-   Database: `cloud_test_db`
-   Flask environment: `development`
-   Application port: `5000`

Create a `.env` file in the project root. Use your own MySQL username
and password and a new, strong Flask secret key:

``` env
# MySQL Database Configuration
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=your_mysql_user
MYSQL_PASSWORD=your_mysql_password
MYSQL_DB=cloud_test_db

# Flask Configuration
SECRET_KEY=replace_with_a_long_random_secret
FLASK_ENV=development
PORT=5000
```

If the database is hosted on another server or Amazon RDS, set
`MYSQL_HOST` to its hostname or endpoint instead of `localhost`.

## ⚙️ Installation and Setup

### 1. Clone the repository

``` bash
git clone <your-github-repository-url>
cd <your-project-folder>
```

### 2. Create a virtual environment

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

If `requirements.txt` is available:

``` bash
pip install -r requirements.txt
```
Use the database connector that your Python code imports. Werkzeug is
installed as a Flask dependency; if you import it directly, you can also
list it explicitly in `requirements.txt`.

### 4. Configure `.env`

``` bash
nano .env
```

Add your database settings and Flask secret key. Do not upload this file
to GitHub.

### 5. Start the application

If your main Python file is named `app.py`:

``` bash
python app.py
```

Open the application in your browser:

``` text
http://<EC2-PUBLIC-IP>:5000
```

For local testing, use:

``` text
http://127.0.0.1:5000
```

## ☁️ AWS EC2 Deployment Flow

``` mermaid
flowchart TD
    A[Developer] --> B[Connect to EC2]
    B --> C[Upload Flask Project]
    C --> D[Install Dependencies]
    D --> E[Configure Environment & MySQL]
    E --> F[Run Flask Application]
    F --> G[Configure Security Group]
    G --> H[Access via Public IP]
    H --> I([Test Application])
```

For a real production deployment, use a production WSGI server such as
Gunicorn and a reverse proxy such as Nginx.

## 📸 Screenshots

<img width="1000" height="528" alt="Screenshot 2026-12-01 214717" src="https://github.com/user-attachments/assets/c9b4076e-ead2-43e3-81b1-2662a953fa7f" />

<img width="1100" height="509" alt="Screenshot 2026-12-01 214904" src="https://github.com/user-attachments/assets/8b9c2073-2b89-42c9-9d21-632cd082c02e" />

<img width="1128" height="500" alt="Screenshot 2026-12-01 215016" src="https://github.com/user-attachments/assets/7954f81d-0666-41a7-9654-1bb14a5eb3ed" />

<img width="1685" height="180" alt="Screenshot 2026-12-01 220022" src="https://github.com/user-attachments/assets/2ef82890-9fe4-4c88-a74d-fe4d2cb11e11" />

## Conclusion
CloudLab demonstrates a Flask web application connected to a MySQL
database, with user registration, login, password hashing, an account
dashboard, environment-based configuration, and deployment on AWS EC2.
It is a practical project for learning Python web development, database
connectivity, basic authentication security, and cloud deployment.
