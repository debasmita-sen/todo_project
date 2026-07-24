<div align="center">

✅ Flask To-Do List Application

A simple and functional task management web application built with Python and Flask



</div>

📌 Project Overview

The Flask To-Do List Application is a beginner-friendly task management system developed using Python, Flask, HTML, CSS, and Jinja2.

The application allows users to create and manage daily tasks through a simple browser-based interface. Each task contains a title, description, completion status, and priority level. Users can add new tasks, view all available tasks, update existing tasks, delete completed or unwanted tasks, and search tasks using multiple criteria.

This project demonstrates the practical implementation of:

Flask routing

CRUD operations

Python lists and dictionaries

HTML forms

Jinja2 templates

Search and filtering logic

Frontend and backend integration

Dynamic URL handling

✨ Features

➕ Add Tasks

Create a new task by entering:

Task title

Task description

Task status

Priority level

📋 View Tasks

Display all tasks in a structured table containing:

Task ID

Title

Description

Status

Priority

Available actions

✏️ Edit Tasks

Update the title, description, status, or priority of an existing task.

🗑️ Delete Tasks

Remove unwanted tasks from the task list.

🔍 Search Tasks

The application supports four search methods:

Search Type

Description

Title Search

Finds tasks containing the entered text in their title

Status Search

Filters tasks by Pending or Completed status

Priority Search

Filters tasks by High, Medium, or Low priority

Keyword Search

Searches both the task title and description

🆔 Automatic Task ID Generation

Each newly added task receives a unique numeric ID.

🎨 Simple User Interface

A lightweight CSS design provides:

Clear task tables

Styled action links

Readable forms

Consistent page formatting

🛠️ Technology Stack

Technology

Purpose

Python

Application logic and data handling

Flask

Backend web framework

HTML5

Webpage structure

CSS3

User-interface styling

Jinja2

Dynamic HTML template rendering

Python List and Dictionary

Temporary in-memory task storage

📂 Project Structure

todo_project/
│
├── app.py
├── README.md
├── .gitignore
│
├── static/
│   └── style.css
│
└── templates/
    ├── index.html
    ├── add_task.html
    └── edit_task.html

File Description

File

Description

app.py

Contains Flask routes, task data, CRUD logic, search functions, and application startup code

templates/index.html

Displays the task table and search form

templates/add_task.html

Provides the form used to create a new task

templates/edit_task.html

Provides the form used to update an existing task

static/style.css

Contains the application's visual styling

.gitignore

Prevents virtual-environment and cache files from being uploaded to GitHub

README.md

Contains the project documentation

⚙️ Installation and Setup

1. Clone the Repository

git clone https://github.com/your-username/todo_project.git

2. Open the Project Folder

cd todo_project

3. Create a Virtual Environment

Windows

python -m venv venv

macOS or Linux

python3 -m venv venv

4. Activate the Virtual Environment

Windows Command Prompt

venv\Scripts\activate

Windows PowerShell

venv\Scripts\Activate.ps1

macOS or Linux

source venv/bin/activate

5. Install Flask

pip install flask

Alternatively, create a requirements.txt file containing:

Flask

Then install the dependency with:

pip install -r requirements.txt

6. Run the Application

python app.py

7. Open the Application

Open the following address in a browser:

http://127.0.0.1:5000/

🚀 How to Use

Add a Task

Open the home page.

Click Add New Task.

Enter the task title and description.

Select a status.

Select a priority.

Click Add Task.

Edit a Task

Find the required task in the task table.

Click Edit.

Modify the task information.

Click Update Task.

Delete a Task

Find the required task.

Click Delete.

The task will be removed from the list.

Search for Tasks

Select a search type from the dropdown menu.

Enter a search value.

Click Search.

Matching tasks will appear in the table.

🔗 Application Routes

Route

Methods

Purpose

/

GET

Displays all tasks

/add

GET, POST

Displays the add-task form and creates tasks

/edit/<task_id>

GET, POST

Displays the edit form and updates a selected task

/delete/<task_id>

GET

Deletes a selected task

/search

GET

Searches and filters tasks

🧠 Application Logic

The project stores tasks as dictionaries inside a Python list.

Example Task

{
    "id": 1,
    "title": "Learn Flask",
    "description": "Study Flask CRUD",
    "status": "Pending",
    "priority": "High"
}

Main Utility Functions

Function

Purpose

generate_id()

Generates the next unique task ID

find_task_by_id()

Locates a task using its ID

search_by_title()

Searches tasks by title

search_by_status()

Filters tasks by status

search_by_priority()

Filters tasks by priority

keyword_search()

Searches task titles and descriptions

🔄 CRUD Operations

Operation

Implementation

Create

Adds a new task to the Python list

Read

Displays all tasks on the home page

Update

Modifies the selected task dictionary

Delete

Removes the selected task from the list

💾 Data Storage

The current version uses in-memory storage through a Python list.

This means:

Tasks remain available while the Flask server is running.

Any newly added or modified data is lost when the application restarts.

The predefined sample tasks are loaded again whenever the program starts.

For permanent storage, the project can later be connected to:

SQLite

MySQL

PostgreSQL

SQLAlchemy ORM

📸 Screenshots

Create a screenshots folder in the repository and add images of the application.

todo_project/
└── screenshots/
    ├── home-page.png
    ├── add-task-page.png
    ├── edit-task-page.png
    └── search-results.png

Then display them in the README using:

![Home Page](screenshots/home-page.png)
![Add Task](screenshots/add-task-page.png)
![Edit Task](screenshots/edit-task-page.png)

🔮 Future Enhancements

The project can be improved by adding:

SQLite or MySQL database integration

User registration and login

User-specific task lists

Due dates and reminders

Task categories and labels

Task sorting

Pagination

Dashboard statistics

Completed-task progress tracking

Confirmation before deleting a task

Flash success and error messages

Form validation

Responsive mobile design

REST API support

Deployment on Render, Railway, or PythonAnywhere

🎯 Learning Outcomes

This project helps in understanding:

How a Flask application is structured

How Flask routes process browser requests

How GET and POST methods work

How HTML forms communicate with Python

How Jinja2 displays dynamic data

How CRUD operations are implemented

How search and filtering functions work

How static CSS files are connected to Flask templates

How URL parameters identify specific records

⚠️ Important Notes

Do not upload the complete virtual-environment folders such as Lib/ and Scripts/ to GitHub.

Keep virtual-environment files excluded through .gitignore.

debug=True is helpful during development but should be disabled before production deployment.

Since the current project does not use a database, task changes are not permanent.

A recommended .gitignore file is:

venv/
Lib/
Scripts/
Include/
pyvenv.cfg
__pycache__/
*.pyc
.env

🤝 Contributing

Contributions and suggestions are welcome.

Fork the repository.

Create a new branch.

git checkout -b feature-name

Make and commit your changes.

git commit -m "Add new feature"

Push the branch.

git push origin feature-name

Open a pull request.

👩‍💻 Author

Debasmita Sen

GitHub: debasmita-sen

⭐ Support

If you find this project useful, consider giving the repository a star.

<div align="center">

Built with ❤️ using Python and Flask

</div>
