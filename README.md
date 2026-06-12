# Student Task Manager

## Overview

Student Task Manager is a web-based application designed to help students organize, manage, and track their academic tasks efficiently. The system allows users to create tasks, update task details, monitor deadlines, and mark tasks as completed through an intuitive interface.

The project aims to improve productivity and time management by providing a centralized platform for managing assignments, projects, and daily academic activities.

## Features

* Create new tasks
* Edit task details
* Delete tasks
* Set task deadlines
* Mark tasks as completed
* View pending and completed tasks
* Search and filter tasks
* Responsive and user-friendly interface
* Secure data storage using MySQL

## Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* MySQL Database

## System Requirements

* Modern Web Browser (Chrome, Firefox, Edge, Safari)
* MySQL Server
* Local server environment (e.g., XAMPP, WAMP, Laragon) if applicable

## Installation

1. Download or clone the repository.
2. Import the provided SQL database file into MySQL.
3. Configure the database connection settings.
4. Start your local server.
5. Open the project in your browser.

## Project Structure

```text
StudentTaskManager/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── database/
│   └── student_task_manager.sql
└── README.md
```

## How It Works

1. Users create tasks by entering task details.
2. Tasks are stored in the MySQL database.
3. Users can view all tasks on the dashboard.
4. Tasks can be updated, completed, or deleted.
5. The system automatically retrieves and displays task information from the database.

## Database Design

The system uses a MySQL database to store task information, including:

* Task ID
* Task Title
* Description
* Due Date
* Status
* Date Created

## Future Enhancements

* User authentication and registration
* Task priority levels
* Email reminders and notifications
* Calendar integration
* Dark mode support
* Mobile-friendly enhancements

## Learning Objectives

This project demonstrates:

* Frontend web development using HTML, CSS, and JavaScript
* Database management with MySQL
* CRUD operations (Create, Read, Update, Delete)
* Data validation and form handling
* Client-server interaction
* Web application design principles

## Author

Developed as an academic project to demonstrate web development, database management, and task management system implementation.
