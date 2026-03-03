# TaskTracker

A Django-based task management application for organizing, tracking, and managing your tasks efficiently.

## 🎯 Features

- **User Authentication**: Secure user registration and login system
- **Task Management**: Create, read, update, and delete tasks
- **Task Categorization**: Organize tasks by categories (Assignment, Exam, Project, Personal)
- **Priority Levels**: Set task priority (Low, Medium, High)
- **Task Status Tracking**: Track task status (Pending, Completed)
- **Due Dates**: Set and manage task due dates
- **Dashboard**: View task statistics and overview
- **Responsive Design**: User-friendly interface

## 🛠 Tech Stack

- **Backend**: Python, Django
- **Database**: SQLite
- **Frontend**: HTML, CSS
- **Authentication**: Django built-in authentication system

## 📋 Project Structure

```
tasktracker/
├── tasks/                      # Main app
│   ├── migrations/            # Database migrations
│   ├── templates/
│   │   └── tasks/            # HTML templates
│   ├── models.py             # Database models
│   ├── views.py              # View logic
│   ├── forms.py              # Django forms
│   ├── urls.py               # App URL routing
│   └── admin.py              # Admin configuration
├── tasktrack/                # Project settings
│   ├── settings.py           # Django settings
│   ├── urls.py               # Project URL routing
│   ├── wsgi.py               # WSGI configuration
├── manage.py                 # Django management script
├── db.sqlite3               # SQLite database
└── README.md                # This file
```

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vaibhavp809/tasktracker.git
   cd tasktracker
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install django
   ```

4. **Apply migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser (admin)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Open your browser and go to `http://127.0.0.1:8000/`
   - Admin panel: `http://127.0.0.1:8000/admin/`

## 🚀 Usage

### User Registration
1. Click on "Register" to create a new account
2. Enter username, email, and password
3. Submit to create your account

### Login
1. Use registered credentials to log in
2. Access your personal dashboard

### Dashboard
- View total, completed, and pending tasks
- Quick overview of your task statistics

### Task Management
1. **Create Task**: Click "Add Task" to create a new task
2. **View Tasks**: See all your tasks in the task list
3. **Update Task**: Edit task details
4. **Delete Task**: Remove tasks no longer needed
5. **Mark as Complete**: Update task status to completed

### Task Properties
- **Title**: Task name
- **Description**: Detailed task information
- **Category**: Choose from Assignment, Exam, Project, or Personal
- **Due Date**: Set when the task should be completed
- **Priority**: Select Low, Medium, or High
- **Status**: Track as Pending or Completed

## 📊 Models

### Task Model
```python
- user: Foreign Key to User
- title: CharField (max 200 characters)
- description: TextField (optional)
- category: Choices (Assignment, Exam, Project, Personal)
- due_date: DateField
- priority: Choices (Low, Medium, High)
- status: Choices (Pending, Completed)
- created_at: DateTimeField (auto-generated)
```

## 🔐 Security Notes

- This is a development version. For production:
  - Change `SECRET_KEY` in settings.py
  - Set `DEBUG = False`
  - Configure `ALLOWED_HOSTS` properly
  - Use environment variables for sensitive data
  - Set up proper database (PostgreSQL recommended)

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements.

## 📝 License

This project is open source and available for personal and educational use.

## 👤 Author

Vaibhav P

## 📞 Support

For issues or questions, please open an issue on GitHub.

---

Happy task tracking! 🎉
