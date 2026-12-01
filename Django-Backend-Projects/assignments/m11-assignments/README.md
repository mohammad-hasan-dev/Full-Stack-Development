# Student Management System

A simple Django project for managing student records with Create, Read, Update, and Delete (CRUD) operations.

## Requirements

- Python
- Django
- SQLite (included with Python)

## Run the project

1. Open a terminal in this project folder.
2. Create and activate a virtual environment (recommended).
3. Install Django:

   ```bash
   pip install -r requirements.txt
   ```

4. Apply the database migrations:

   ```bash
   python manage.py migrate
   ```

5. Start the development server:

   ```bash
   python manage.py runserver
   ```

6. Open `http://127.0.0.1:8000/` in your browser.

## Student fields

- Name
- Email
- Age
- Department

The home page displays all students. Use **Add Student** to create a record, **Edit** to update one, and **Delete** to remove one.
