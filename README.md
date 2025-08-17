# Django Notes App with Email Authentication

A Django-based web application for managing personal notes with tagging, user accounts, and email-based password reset functionality.  
This project demonstrates user authentication, email workflows, and CRUD operations in Django.

## Features

- User authentication (signup, login, logout).  
- Password reset via email (Django’s built-in email system).  
- Manage notes with tags (create, read, update, delete).  
- Profile image support (media uploads).  
- Custom template tags for extracting tags from notes.  
- Responsive templates with basic styling.  
- Admin panel for managing users, notes, and tags.  

## Project Structure
```
Django-project-email-main/
│── .gitignore
│── pyproject.toml           # Poetry configuration
│── poetry.lock              # Dependency lock file
│
├── notes/                   # Main Django project
│   ├── manage.py
│   ├── notes/               # Project settings
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── asgi.py
│   │   └── wsgi.py
│   │
│   ├── noteapp/             # Notes application
│   │   ├── models.py        # Note & Tag models
│   │   ├── views.py         # Notes business logic
│   │   ├── forms.py         # Forms for notes
│   │   ├── urls.py          # App routes
│   │   ├── admin.py         # Admin config
│   │   ├── templates/       # HTML templates for notes
│   │   └── templatetags/    # Custom template tags
│   │
│   ├── users/               # User management
│   │   ├── models.py        # Custom user extensions
│   │   ├── forms.py         # User forms
│   │   ├── signals.py       # User signals
│   │   ├── urls.py
│   │   ├── views.py
│   │   └── templates/users/ # Authentication & email templates
│   │
│   └── media/               # User-uploaded media (avatars, images)
```

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/django-notes-app.git
cd django-notes-app/Django-project-email-main/notes
```

### 2. Create & activate virtual environment
```bash
python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate    # On Windows
```

### 3. Install dependencies (Poetry or pip)
Using **Poetry**:
```bash
poetry install
```

Or using **pip**:
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables
Set up email backend in `settings.py` (for password reset emails). Example for Gmail:
```python
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST = "smtp.gmail.com"
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = "your_email@gmail.com"
EMAIL_HOST_PASSWORD = "your_password"
```

### 5. Apply migrations
```bash
python manage.py migrate
```

### 6. Create superuser (for Django admin)
```bash
python manage.py createsuperuser
```

### 7. Run development server
```bash
python manage.py runserver
```

App will be available at: [http://127.0.0.1:8000](http://127.0.0.1:8000)

## Usage

- **User Management**
  - Register, login, logout.  
  - Reset password via email.  

- **Notes Management**
  - Create, edit, and delete notes.  
  - Organize notes with tags.  
  - Attach profile images.  

- **Admin Panel**
  - Manage users, notes, and tags at [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/).

## Tech Stack

- **Backend:** Django 4.x  
- **Database:** SQLite (default), can be switched to PostgreSQL/MySQL  
- **Frontend:** Django Templates (HTML, CSS)  
- **Authentication:** Django Auth with Email  
- **Dependency Management:** Poetry  

