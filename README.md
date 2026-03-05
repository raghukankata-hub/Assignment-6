# Lab 6 — Flask & Django Web Applications (Windows)

## Overview  
This lab demonstrates building two simple web apps using Flask and Django. 
---

## Flask Application (`flask_app`)

### Steps
1. Open **PowerShell** or **Command Prompt**  
2. Navigate to your Flask folder:
   ```bash
   cd flask_app
   ```
3. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
4. Install Flask:
   ```bash
   pip install flask
   ```
5. Run the Flask app:
   ```bash
   python app.py
   ```
6. Open your browser at:  
   - Home → [http://127.0.0.1:5000/](http://127.0.0.1:5000/)  
   - Dynamic greeting → [http://127.0.0.1:5000/hello/YourName](http://127.0.0.1:5000/hello/YourName)

---

## Django Application (`project_first` with app `mainapp`)

### Steps
1. Navigate to your Django project folder:
   ```bash
   cd project_first
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv_django
   venv_django\Scripts\activate
   ```
3. Install Django:
   ```bash
   pip install django
   ```
4. Run migrations:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
5. Create a superuser:
   ```bash
   python manage.py createsuperuser
   ```
6. Run the server:
   ```bash
   python manage.py runserver
   ```
7. Visit the following URLs:
   - Home: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
   - Greet: [http://127.0.0.1:8000/greet/YourName/](http://127.0.0.1:8000/greet/YourName/)
   - Messages: [http://127.0.0.1:8000/messages/](http://127.0.0.1:8000/messages/)
   - Admin: [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

---

## Notes
- Make sure `mainapp` is added to `INSTALLED_APPS` in `project_first/settings.py`
- Your `mainapp/models.py` should contain the `Message` model:
  ```python
  from django.db import models

  class Message(models.Model):
      text = models.CharField(max_length=255)

      def __str__(self):
          return self.text
  ```
- Register it in `mainapp/admin.py`:
  ```python
  from django.contrib import admin
  from .models import Message

  admin.site.register(Message)
  ```

---

## Expected Output

### Flask
- `/` → Displays “Welcome to Flask!”
- `/hello/<name>` → Displays “Hello, <name>!”

### Django (`project_first`)
- `/` → “Hello from Django!”  
- `/greet/<name>/` → Personalized greeting  
- `/messages/` → Lists all message objects  
- `/admin/` → Manage messages  

---

## Summary
This lab helps you practice basic web app creation using both Flask and Django on Windows.
