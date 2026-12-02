# Cloud Student Deployment Test -- Flask & MySQL

A web-based student deployment project built with **Python (Flask),
MySQL, HTML, and CSS**. The application demonstrates how to configure a
Flask application, connect it to a MySQL database, manage user accounts,
and deploy the application on a cloud virtual machine such as AWS EC2.

## Table of Contents

-   [Project Overview](#project-overview)
-   [Objectives](#objectives)
-   [Technology Stack](#technology-stack)
-   [Main Features](#main-features)
-   [Application Workflow](#application-workflow)
-   [Database Design](#database-design)
-   [Project Configuration](#project-configuration)
-   [Installation and Setup](#installation-and-setup)
-   [Running the Application](#running-the-application)
-   [Cloud Deployment](#cloud-deployment)
-   [Screenshots](#screenshots)
-   [Security Notes](#security-notes)

## Project Overview

Cloud Student Deployment Test is a Flask-based web application connected
to a MySQL database. It provides a home page where users can register or
log in. After successful authentication, a user can view their account
information on a dashboard. An administrator has a separate login portal
intended for administrative access and user metrics.

The project also demonstrates environment-based configuration and
deployment on an EC2 Linux instance.

## Objectives

1.  Build a web application using Python and Flask.
2.  Connect the Flask application to a MySQL database.
3.  Implement user registration and login.
4.  Store user passwords as password hashes rather than plain text.
5.  Provide separate user and administrator access.
6.  Display account information from the database.
7.  Configure application settings through environment variables.
8.  Deploy and test the application on a cloud instance.

## Technology Stack

  Technology                         Purpose
  ---------------------------------- ---------------------------------
  Python                             Backend programming
  Flask                              Web application framework
  MySQL / MariaDB                    Relational database
  HTML                               Web page structure
  CSS                                User interface styling
  `.env`                             Environment-based configuration
  AWS EC2 (deployment environment)   Cloud virtual machine hosting

## Main Features

### 1. Home Page

-   Displays the CloudLab / Cloud Student Deployment Test landing page.
-   Shows the database connection status.
-   Provides navigation to registration, user login, and admin login.

### 2. User Registration

-   Allows a new user to create an account.
-   Stores user details in the MySQL `users` table.
-   Stores a password hash instead of the original password.

### 3. User Login

-   Authenticates registered users.
-   Provides access to the user dashboard after successful login.

### 4. User Dashboard

-   Displays the logged-in user's account information, such as user ID,
    username, email, account role, and registration date.
-   Shows a deployment diagnostic message indicating that the
    application can communicate with the database.

### 5. Admin Login

-   Provides a separate administrator login page.
-   The displayed interface indicates that administrator access is
    intended for viewing user metrics.

> Note: The screenshots show the admin login interface. They do not show
> the complete admin metrics page, so additional admin features should
> be documented only after they are implemented and tested.

## Application Workflow

The following diagram represents the application flow shown in the
project screenshots.

``` mermaid
flowchart TD
    A([User opens application]) --> B[Flask application loads]
    B --> C[Read environment configuration]
    C --> D[Connect to MySQL database]
    D --> E{Database connected?}
    E -- No --> F[Show connection error]
    E -- Yes --> G[Display home page]
    G --> H{Choose an option}
    H --> I[Register]
    H --> J[User Login]
    H --> K[Admin Login]

    I --> L[Enter registration details]
    L --> M[Validate details and hash password]
    M --> N[Insert user record into MySQL]
    N --> O[Registration result]

    J --> P[Enter user credentials]
    P --> Q[Verify credentials against stored password hash]
    Q --> R{Valid user?}
    R -- No --> S[Show login error]
    R -- Yes --> T[Create user session]
    T --> U[Display user dashboard]
    U --> V[Fetch and display account details]
    V --> W[Logout]

    K --> X[Enter admin credentials]
    X --> Y[Verify administrator credentials]
    Y --> Z{Valid admin?}
    Z -- No --> AA[Show admin login error]
    Z -- Yes --> AB[Open admin area]
    AB --> AC[Administrative view / user metrics]
    AC --> AD[Logout]
```

### Simplified Request and Data Flow

``` mermaid
flowchart LR
    A[Browser] -->|HTTP Request| B[Flask Backend]
    B -->|SQL Query| C[(MySQL Database)]
    C -->|Query Result| B
    B -->|HTML Response| A
```

## Database Design

The screenshots show a database named `cloud_test_db` and a table named
`users`.

### Users Table

  Column            Description
  ----------------- -----------------------------------------
  `id`              Unique user ID
  `username`        User's name
  `email`           User's email address
  `password_hash`   Hashed password
  `role`            Account role, such as `user` or `admin`
  `created_at`      Account creation date and time

Example SQL to create the database and table (adjust data types or
constraints if your existing schema differs):

``` sql
CREATE DATABASE cloud_test_db;

USE cloud_test_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

To view registered records:

``` sql
SELECT id, username, email, role, created_at
FROM users;
```

## Project Configuration

Create a `.env` file in the project root directory. Use your own
database details and a strong secret key.

``` env
# MySQL Database Configuration
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=your_mysql_user
MYSQL_PASSWORD=your_mysql_password
MYSQL_DB=cloud_test_db

# Flask Application Configuration
SECRET_KEY=replace_with_a_long_random_secret
FLASK_ENV=development
PORT=5000
```

If MySQL is hosted on a separate server or Amazon RDS, set `MYSQL_HOST`
to that database endpoint instead of `localhost`.

Make sure the Flask application loads these variables from `.env` (for
example, with `python-dotenv`) and uses the same variable names in its
configuration.

## Installation and Setup

### 1. Clone or copy the project

``` bash
git clone <your-repository-url>
cd <your-project-folder>
```

If you are not using Git, upload your project files to the server and
move into the project directory.

### 2. Create and activate a virtual environment

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

If your project has a `requirements.txt` file:

``` bash
pip install -r requirements.txt
```

Otherwise, install the packages required by your application. For
example:

``` bash
pip install Flask python-dotenv mysql-connector-python
```

Use the MySQL driver that your Flask code actually imports.

### 4. Configure environment variables

Create and edit the `.env` file:

``` bash
nano .env
```

Add the database and Flask configuration shown in the [Project
Configuration](#project-configuration) section. Save the file and
restrict access to it:

``` bash
chmod 600 .env
```

### 5. Create the database

Log in to MySQL or MariaDB and run the database/table SQL from the
[Database Design](#database-design) section if the schema has not
already been created.

``` bash
mysql -u your_mysql_user -p
```

### 6. Start the Flask application

Use the entry-point filename and startup command that match your
project. For example, if the main file is `app.py`:

``` bash
python app.py
```

## Running the Application

Open the application in a browser:

``` text
http://<EC2-PUBLIC-IP>:5000
```

For local testing:

``` text
http://127.0.0.1:5000
```

The EC2 security group must allow inbound traffic on the application
port for the intended testing source. Do not expose development services
publicly for production use.

## Cloud Deployment

The screenshots show the application being accessed through an EC2
public IP address on port `5000`, with a terminal session on a Linux EC2
instance.

A simplified deployment flow is:

``` mermaid
flowchart TD
    A[Developer] --> B[Upload project to EC2]
    B --> C[Install Python and dependencies]
    C --> D[Configure .env]
    D --> E[Prepare MySQL database]
    E --> F[Start Flask application]
    F --> G[Allow required traffic in EC2 Security Group]
    G --> H[Open EC2 public IP and port 5000]
    H --> I[Test registration, login and dashboard]
```

Deployment checklist:

-   [ ] Launch an EC2 instance with a suitable Linux operating system.
-   [ ] Connect to the instance using SSH.
-   [ ] Install Python, pip, and the required database driver.
-   [ ] Upload or clone the Flask project.
-   [ ] Configure the `.env` file.
-   [ ] Confirm that MySQL is running and reachable.
-   [ ] Create the required database and table.
-   [ ] Configure the EC2 security group for the required application
    traffic.
-   [ ] Start the Flask application and test it from a browser.

For a production deployment, run Flask behind a production WSGI server
such as Gunicorn and a reverse proxy such as Nginx. Configure HTTPS,
restrict database access, and avoid using Flask's development server as
the production server.

## Screenshots

Add your project screenshots to a folder named `screenshots/` in the
repository and use the following suggested filenames. Replace or remove
any image reference that does not match a file you add.

  -------------------------------------------------------------------------
  Screenshot                          Suggested file
  ----------------------------------- -------------------------------------
  Environment configuration           `screenshots/env-configuration.png`

  Admin login page                    `screenshots/admin-login.png`

  User dashboard                      `screenshots/user-dashboard.png`

  Dashboard welcome message           `screenshots/dashboard-welcome.png`

  Application home page and database  `screenshots/home-page.png`
  status                              

  MySQL users table                   `screenshots/mysql-users-table.png`
  -------------------------------------------------------------------------

Example Markdown to display them:

``` markdown
![Application Home Page](screenshots/home-page.png)
![User Dashboard](screenshots/user-dashboard.png)
![Admin Login](screenshots/admin-login.png)
![MySQL Users Table](screenshots/mysql-users-table.png)
```

## Security Notes

-   Do not commit `.env` files, database passwords, Flask secret keys,
    or real credentials to GitHub.
-   Add `.env` and virtual-environment folders to `.gitignore`.
-   Use a unique, strong Flask `SECRET_KEY`.
-   Never store plain-text passwords. Use a secure password-hashing
    method and verify hashes during login.
-   Use a separate, least-privilege MySQL account for the application
    instead of the MySQL root account.
-   Restrict MySQL network access to the application server.
-   Use HTTPS and a production WSGI server when deploying for real
    users.
-   The credentials visible in demonstration screenshots should be
    treated as test credentials only. Change any real credentials that
    may have been exposed.

## Conclusion

This project demonstrates the integration of a Python Flask backend with
a MySQL database and an HTML/CSS frontend. It covers user registration,
authentication, dashboard display, database operations, environment
configuration, and basic cloud deployment on AWS EC2. It provides a
practical foundation for learning web application deployment and
cloud-based database connectivity.
