<div align="center">

# ✅ Flask To-Do List Application

### A simple and functional task management web application built with Python and Flask

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python\&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-black?logo=flask\&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Frontend-orange?logo=html5\&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-blue?logo=css3\&logoColor=white)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

</div>

---

## 📌 Project Overview

The **Flask To-Do List Application** is a task management web application developed using **Python, Flask, HTML, CSS, and Jinja2**.

The application allows users to create and manage daily tasks through a simple browser-based interface. Each task contains a title, description, completion status, and priority level.

Users can add new tasks, view all tasks, update existing tasks, delete unwanted tasks, and search for tasks using multiple criteria.

This project demonstrates the practical implementation of:

* Flask routing
* CRUD operations
* Python lists and dictionaries
* HTML forms
* Jinja2 templates
* Search and filtering logic
* Frontend and backend integration
* Dynamic URL handling

---

## ✨ Features

### ➕ Add Tasks

Users can create a new task by entering:

* Task title
* Task description
* Task status
* Priority level

### 📋 View Tasks

All available tasks are displayed in a structured table containing:

* Task ID
* Title
* Description
* Status
* Priority
* Edit and delete actions

### ✏️ Edit Tasks

Users can update the following details of an existing task:

* Title
* Description
* Status
* Priority

### 🗑️ Delete Tasks

Users can remove completed, outdated, or unwanted tasks from the task list.

### 🔍 Search Tasks

The application supports multiple search methods:

| Search Type         | Description                                          |
| ------------------- | ---------------------------------------------------- |
| **Title Search**    | Finds tasks containing the entered text in the title |
| **Status Search**   | Filters tasks by `Pending` or `Completed` status     |
| **Priority Search** | Filters tasks by `High`, `Medium`, or `Low` priority |
| **Keyword Search**  | Searches both the task title and description         |

### 🆔 Automatic Task ID Generation

Each newly created task receives a unique numeric ID automatically.

### 🎨 Simple and Clean Interface

The application uses custom CSS styling to provide:

* Structured task tables
* Styled forms
* Readable content
* Consistent buttons and action links
* A simple user-friendly layout

---

## 🛠️ Technology Stack

| Technology                     | Purpose                             |
| ------------------------------ | ----------------------------------- |
| **Python**                     | Application logic and data handling |
| **Flask**                      | Backend web framework               |
| **HTML5**                      | Webpage structure                   |
| **CSS3**                       | User interface styling              |
| **Jinja2**                     | Dynamic template rendering          |
| **Python List and Dictionary** | Temporary task storage              |

---

## 📂 Project Structure

```text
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
```

### File Description

| File                       | Description                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------- |
| `app.py`                   | Contains Flask routes, task data, CRUD logic, search functions, and application startup code |
| `templates/index.html`     | Displays the task list and search form                                                       |
| `templates/add_task.html`  | Contains the form used to create a new task                                                  |
| `templates/edit_task.html` | Contains the form used to update an existing task                                            |
| `static/style.css`         | Contains the CSS styling of the application                                                  |
| `.gitignore`               | Prevents unnecessary files and virtual environment folders from being uploaded               |
| `README.md`                | Contains detailed project documentation                                                      |

---

## ⚙️ Installation and Setup

Follow the steps below to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/debasmita-sen/todo_project.git
```

### 2. Open the Project Directory

```bash
cd todo_project
```

### 3. Create a Virtual Environment

#### Windows

```bash
python -m venv venv
```

#### macOS or Linux

```bash
python3 -m venv venv
```

### 4. Activate the Virtual Environment

#### Windows Command Prompt

```bash
venv\Scripts\activate
```

#### Windows PowerShell

```powershell
venv\Scripts\Activate.ps1
```

#### macOS or Linux

```bash
source venv/bin/activate
```

### 5. Install Flask

```bash
pip install flask
```

You can also create a `requirements.txt` file with the following content:

```text
Flask
```

Then install the dependencies using:

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open the Application

Open the following URL in your browser:

```text
http://127.0.0.1:5000/
```

---

## 🚀 How to Use the Application

### Add a New Task

1. Open the application home page.
2. Click **Add New Task**.
3. Enter the task title.
4. Enter the task description.
5. Select the task status.
6. Select the priority level.
7. Click **Add Task**.

### Edit an Existing Task

1. Locate the task in the task table.
2. Click the **Edit** option.
3. Modify the required task details.
4. Click **Update Task**.

### Delete a Task

1. Locate the task you want to remove.
2. Click the **Delete** option.
3. The task will be removed from the task list.

### Search for Tasks

1. Select a search type from the dropdown menu.
2. Enter the search value.
3. Click the **Search** button.
4. Matching tasks will appear in the table.

---

## 🔗 Application Routes

| Route               | Method        | Purpose                                              |
| ------------------- | ------------- | ---------------------------------------------------- |
| `/`                 | `GET`         | Displays all tasks                                   |
| `/add`              | `GET`, `POST` | Displays the add-task form and creates a new task    |
| `/edit/<task_id>`   | `GET`, `POST` | Displays the edit form and updates the selected task |
| `/delete/<task_id>` | `GET`         | Deletes the selected task                            |
| `/search`           | `GET`         | Searches and filters tasks                           |

---

## 🧠 Application Logic

The project stores each task as a Python dictionary inside a list.

### Example Task Structure

```python
{
    "id": 1,
    "title": "Learn Flask",
    "description": "Study Flask CRUD operations",
    "status": "Pending",
    "priority": "High"
}
```

### Main Utility Functions

| Function               | Purpose                               |
| ---------------------- | ------------------------------------- |
| `generate_id()`        | Generates the next unique task ID     |
| `find_task_by_id()`    | Finds a task using its ID             |
| `search_by_title()`    | Searches for tasks by title           |
| `search_by_status()`   | Filters tasks by task status          |
| `search_by_priority()` | Filters tasks by priority             |
| `keyword_search()`     | Searches task titles and descriptions |

---

## 🔄 CRUD Operations

CRUD stands for **Create, Read, Update, and Delete**.

| Operation  | Implementation                   |
| ---------- | -------------------------------- |
| **Create** | Adds a new task to the task list |
| **Read**   | Displays all available tasks     |
| **Update** | Modifies the selected task       |
| **Delete** | Removes the selected task        |

---

## 🔍 Search Functionality

The project includes multiple search functions to help users quickly find tasks.

### Search by Title

Searches for tasks whose title contains the entered text.

### Search by Status

Filters tasks based on whether they are:

* Pending
* Completed

### Search by Priority

Filters tasks based on:

* High
* Medium
* Low

### Keyword Search

Searches for a keyword in both:

* Task title
* Task description

---

## 💾 Data Storage

The current version of the application uses **in-memory storage** through a Python list.

This means:

* Tasks remain available while the Flask server is running.
* Newly added or updated tasks are lost when the server restarts.
* The predefined sample tasks are loaded again when the application starts.

For permanent storage, the project can later be connected to:

* SQLite
* MySQL
* PostgreSQL
* SQLAlchemy ORM
* MongoDB

---

## 📸 Screenshots

You can create a `screenshots` folder inside the project and add images of the application.

```text
todo_project/
└── screenshots/
    ├── home-page.png
    ├── add-task-page.png
    ├── edit-task-page.png
    └── search-results.png
```

Then include the screenshots in the README using:

```markdown
## Home Page

![Home Page](screenshots/home-page.png)

## Add Task Page

![Add Task Page](screenshots/add-task-page.png)

## Edit Task Page

![Edit Task Page](screenshots/edit-task-page.png)

## Search Results

![Search Results](screenshots/search-results.png)
```

---

## 🔮 Future Enhancements

The project can be improved by adding:

* SQLite or MySQL database integration
* User registration and login
* User-specific task lists
* Due dates and task reminders
* Task categories and labels
* Task sorting options
* Pagination
* Dashboard statistics
* Task completion progress
* Delete confirmation messages
* Flask flash messages
* Form validation
* Responsive mobile design
* REST API support
* Dark mode
* Deployment on Render, Railway, or PythonAnywhere

---

## 🎯 Learning Outcomes

This project helps in understanding:

* How a Flask application is structured
* How Flask routes process browser requests
* How GET and POST methods work
* How HTML forms communicate with Python
* How Jinja2 templates display dynamic data
* How CRUD operations are implemented
* How search and filtering functions work
* How static CSS files are connected to Flask
* How URL parameters identify specific tasks
* How Python dictionaries can store application data

---

## ⚠️ Important Notes

* The current application does not use a database.
* Task changes are not permanent after restarting the server.
* The Flask development server should not be used directly in production.
* The `debug=True` option is useful during development but should be disabled before deployment.
* Virtual environment folders should not be uploaded to GitHub.

---

## 📄 Recommended `.gitignore`

Add the following content to your `.gitignore` file:

```gitignore
venv/
Lib/
Scripts/
Include/
pyvenv.cfg
__pycache__/
*.pyc
.env
.idea/
.vscode/
```

This prevents unnecessary local and environment files from being uploaded to GitHub.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

### Contribution Steps

1. Fork the repository.
2. Create a new branch.

```bash
git checkout -b feature-name
```

3. Make the required changes.
4. Commit the changes.

```bash
git commit -m "Add new feature"
```

5. Push the branch.

```bash
git push origin feature-name
```

6. Open a pull request.

---

## 👩‍💻 Author

**Debasmita Sen**

GitHub: [debasmita-sen](https://github.com/debasmita-sen)

---

## ⭐ Support

If you found this project useful, consider giving the repository a **star**.

<div align="center">

### Built with ❤️ using Python and Flask

</div>

