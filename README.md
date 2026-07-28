# Django Polls Application - Learning Reference

A comprehensive Django application following the official Django tutorial. This project demonstrates fundamental Django concepts including models, views, templates, URL routing, and the admin interface.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [Running the Application](#running-the-application)
- [Key Concepts](#key-concepts)
- [Models](#models)
- [Views](#views)
- [URL Routing](#url-routing)
- [Templates](#templates)
- [Django Admin](#django-admin)
- [Common Commands](#common-commands)
- [Database Operations](#database-operations)
- [Troubleshooting](#troubleshooting)

---

## Project Overview

This is a **Polls Application** where users can:
- View a list of available poll questions
- Click on a question to see details and available choices
- Vote on a question
- View voting results for each question

**Tech Stack:**
- Django 6.0.7
- SQLite3 (default database)
- Python 3.14+

---

## Project Structure

```
pollsproject/
├── manage.py                 # Django command-line utility
├── db.sqlite3               # SQLite database file
│
├── mysite/                  # Main project configuration
│   ├── __init__.py
│   ├── settings.py          # Project settings (database, apps, middleware, etc.)
│   ├── urls.py              # Main URL configuration (routes to apps)
│   ├── asgi.py              # ASGI config (for async/deployment)
│   └── wsgi.py              # WSGI config (for deployment)
│
└── polls/                   # The polls application
    ├── migrations/          # Database migration files
    │   └── 0001_initial.py
    │
    ├── templates/polls/     # HTML templates
    │   ├── base.html        # Base template with block structure
    │   ├── index.html       # List of questions
    │   ├── detail.html      # Question detail with voting form
    │   └── results.html     # Voting results
    │
    ├── __init__.py
    ├── admin.py             # Register models with Django admin
    ├── apps.py              # App configuration
    ├── models.py            # Database models (Question, Choice)
    ├── tests.py             # Unit tests
    ├── urls.py              # App-specific URL routing
    └── views.py             # Views (both class-based and function-based)
```

---

## Setup & Installation

### 1. **Activate Virtual Environment**

```powershell
# On Windows PowerShell
.\venv\Scripts\Activate.ps1

# On Windows Command Prompt
venv\Scripts\activate.bat

# On macOS/Linux
source venv/bin/activate
```

After activation, you should see `(venv)` prefix in your terminal.

### 2. **Install Dependencies** (if not already done)

```bash
pip install django==6.0.7
```

### 3. **Verify Installation**

```bash
django-admin --version
```

---

## Running the Application

### Start the Development Server

```bash
# Navigate to the project directory
cd pollsproject

# Run the development server
python manage.py runserver
```

The server will start at `http://127.0.0.1:8000/`

**Server output example:**
```
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

### Access the Application

| URL | Purpose |
|-----|---------|
| `http://127.0.0.1:8000/polls/` | View all poll questions |
| `http://127.0.0.1:8000/polls/1/` | View details for question #1 |
| `http://127.0.0.1:8000/polls/1/results/` | View results for question #1 |
| `http://127.0.0.1:8000/admin/` | Django admin panel |

---

## Key Concepts

### 1. **Models** (Database Schema)

Models define the structure of your database. They are Python classes that map to database tables.

- Each model = one database table
- Each model field = one database column
- Model methods = business logic

### 2. **Views** (Business Logic)

Views process requests and return responses. There are two types:

**Function-Based Views (FBV):**
```python
def my_view(request):
    return HttpResponse("Hello, World!")
```

**Class-Based Views (CBV):**
```python
class MyListView(generic.ListView):
    model = MyModel
    template_name = 'my_template.html'
```

Class-based views are more powerful and reusable. This project uses CBV for listing and detail views.

### 3. **Templates** (HTML/Rendering)**

Templates are HTML files that Django renders with context data. They use Django Template Language (DTL).

Common template tags:
```django
{% for item in items %}           {# Loop #}
    {{ item.name }}               {# Display variable #}
{% endfor %}

{% if condition %}                {# Conditional #}
    ...
{% endif %}

{% url 'view_name' arg %}         {# Generate URL #}
{% csrf_token %}                  {# CSRF protection #}
{% extends "base.html" %}         {# Template inheritance #}
{% block content %}...{% endblock %}  {# Content block #}
```

### 4. **URL Routing**

Maps URLs to views. Requests go through:
1. Main project URLs (`mysite/urls.py`)
2. App-specific URLs (`polls/urls.py`)
3. View function/class

---

## Models

### Question Model

Represents a poll question.

```python
class Question(models.Model):
    question_text = models.CharField(max_length=200)  # The question text
    pub_date = models.DateTimeField("date published")  # When published
```

**Methods:**
- `__str__()` - Display as string (used in admin)
- `was_published_recently()` - Check if published within last 24 hours

**Database table:** `polls_question`

### Choice Model

Represents an answer option for a question.

```python
class Choice(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)  # Link to question
    choice_text = models.CharField(max_length=200)  # The choice text
    votes = models.IntegerField(default=0)  # Number of votes
```

**Relationship:**
- One Question has many Choices
- If a Question is deleted, all its Choices are deleted (CASCADE)
- Access choices via: `question.choice_set.all()`

**Database table:** `polls_choice`

---

## Views

This project uses **Class-Based Views** (CBV), which are more powerful than function-based views.

### IndexView (List View)

```python
class IndexView(generic.ListView):
    template_name = "polls/index.html"
    context_object_name = "latest_question_list"
    
    def get_queryset(self):
        # Returns last 5 questions published in the past or present
        return Question.objects.filter(pub_date__lte=timezone.now()).order_by("-pub_date")[:5]
```

**What it does:**
- Fetches Questions from database
- Filters to only published questions (not future dates)
- Orders by publication date (newest first)
- Limits to 5 questions
- Renders with template

**Context:** `latest_question_list = [...]`

### DetailView

```python
class DetailView(generic.DetailView):
    model = Question
    template_name = "polls/detail.html"
    
    def get_queryset(self):
        # Excludes unpublished questions
        return Question.objects.filter(pub_date__lte=timezone.now())
```

**What it does:**
- Fetches a single Question by primary key (`pk` from URL)
- Filters to only published questions
- Renders detail template with the question

**Context:** `question = <Question object>`

**URL:** `/polls/<int:pk>/`

### ResultsView

```python
class ResultsView(generic.DetailView):
    model = Question
    template_name = "polls/results.html"
```

**What it does:**
- Similar to DetailView but uses a different template
- Shows voting results for a question

**URL:** `/polls/<int:pk>/results/`

### vote() Function-Based View

```python
def vote(request, question_id):
    question = get_object_or_404(Question, pk=question_id)
    try:
        selected_choice = question.choice_set.get(pk=request.POST["choice"])
    except (KeyError, Choice.DoesNotExist):
        # Show error if no choice selected
        return render(request, "polls/detail.html", {
            "question": question,
            "error_message": "You didn't select a choice.",
        })
    else:
        # Increment votes and save
        selected_choice.votes = F("votes") + 1
        selected_choice.save()
        # Redirect to results page
        return HttpResponseRedirect(reverse("polls:results", args=(question.id,)))
```

**What it does:**
1. Gets the question from database (404 if not found)
2. Tries to get the selected choice from POST data
3. If missing/invalid: re-render detail page with error
4. If valid: increment votes using `F()` expression (atomic)
5. Redirect to results page (prevents double-voting on back button)

**Why use `F()` expressions?**
- `F("votes") + 1` is atomic (safe under concurrent requests)
- Avoids race conditions where two users vote simultaneously

---

## URL Routing

### Project URLs (`mysite/urls.py`)

```python
urlpatterns = [
    path("polls/", include("polls.urls")),  # Include polls app URLs
    path("admin/", admin.site.urls),        # Admin interface
]
```

All poll URLs will be prefixed with `/polls/`.

### App URLs (`polls/urls.py`)

```python
app_name = "polls"  # Namespace for URL names

urlpatterns = [
    path("", views.IndexView.as_view(), name="index"),              # /polls/
    path("<int:pk>/", views.DetailView.as_view(), name="detail"),   # /polls/5/
    path("<int:pk>/results/", views.ResultsView.as_view(), name="results"),  # /polls/5/results/
    path("<int:question_id>/vote/", views.vote, name="vote"),       # /polls/5/vote/
]
```

**How URL routing works:**

1. Browser requests `/polls/5/`
2. Django matches against patterns
3. Pattern `<int:pk>/` matches → extracts `pk=5`
4. Calls `DetailView.as_view()` with `pk=5`
5. View fetches Question with `id=5`
6. Renders template with question context

**URL Names & Reverse:**

Instead of hardcoding URLs in templates, use URL names:

```django
{# In template #}
<a href="{% url 'polls:detail' question.id %}">{{ question.question_text }}</a>

{# In Python #}
from django.urls import reverse
url = reverse('polls:detail', args=[question.id])  # '/polls/5/'
```

**Namespace prefix:**
- `polls:index` = go to `polls` app, `index` view
- If you had another app with an `index` view, no conflict

---

## Templates

### Template Hierarchy

```
base.html (structure)
    ↓
index.html (extends base)
detail.html (extends base)
results.html (extends base)
```

### base.html

Main layout template that others extend.

```html
{% load static %}
<!doctype html>
<html lang="en-US">
  <head>
    <meta charset="utf-8" />
    <title>
     {% block title %}Polls{% endblock %}
    </title>
  </head>
  <body>
    {% block content %}{% endblock %}
  </body>
</html>
```

**Template blocks:**
- `{% block title %}` - For page titles
- `{% block content %}` - For page content

### index.html

Lists all questions.

```django
{% extends "polls/base.html" %}

{% block title %}List of Polls{% endblock %}

{% block content %}
    {% if latest_question_list %}
        <ul>
        {% for question in latest_question_list %}
            <li>
              <a href="{% url 'polls:detail' question.id %}">
                {{ question.question_text }}
              </a>
            </li>
        {% endfor %}
        </ul>
    {% else %}
        <p>No polls are available.</p>
    {% endif %}
{% endblock %}
```

**What it does:**
- Extends base template
- Loops through questions
- Creates link to detail page using URL name
- Shows fallback message if no questions

### detail.html

Shows question with voting form.

```django
{% extends "polls/base.html" %}

{% block title %}Question Details{% endblock %}

{% block content %}
    <form action="{% url 'polls:vote' question.id %}" method="post">
    {% csrf_token %}
    <fieldset>
        <legend><h1>{{ question.question_text }}</h1></legend>
        {% if error_message %}
          <p><strong>{{ error_message }}</strong></p>
        {% endif %}
        {% for choice in question.choice_set.all %}
            <input type="radio" name="choice" 
                   id="choice{{ forloop.counter }}" 
                   value="{{ choice.id }}">
            <label for="choice{{ forloop.counter }}">
              {{ choice.choice_text }}
            </label><br>
        {% endfor %}
    </fieldset>
    <input type="submit" value="Vote">
    </form>
{% endblock %}
```

**Key elements:**
- `<form action="{% url 'polls:vote' question.id %}" method="post">` - POST to vote view
- `{% csrf_token %}` - Security token (required for POST)
- `<input name="choice">` - Selected choice is submitted as POST data
- `question.choice_set.all` - Access related choices

**CSRF (Cross-Site Request Forgery) Token:**
- Always include `{% csrf_token %}` in forms with POST/PUT/DELETE
- Django checks this token before processing form
- Security feature to prevent unauthorized requests

---

## Django Admin

Django provides a built-in admin interface to manage database records.

### Register Models

In `polls/admin.py`:

```python
from django.contrib import admin
from .models import Question

admin.site.register(Question)
```

Now `Question` records can be managed in admin.

### Access Admin

1. Create a superuser (admin account):
   ```bash
   python manage.py createsuperuser
   ```
   Follow prompts for username, email, password.

2. Start server:
   ```bash
   python manage.py runserver
   ```

3. Visit: `http://127.0.0.1:8000/admin/`

4. Login with superuser credentials

### What You Can Do

- Create, read, update, delete (CRUD) Questions
- View all Questions in a list
- Search and filter Questions
- Customize admin display (list_display, search_fields, etc.)

### Admin Customization Example

```python
@admin.register(Question)
class QuestionAdmin(admin.ModelAdmin):
    list_display = ('question_text', 'pub_date', 'was_published_recently')
    search_fields = ['question_text']
    list_filter = ['pub_date']
```

---

## Common Commands

### Django Management Commands

```bash
# Run development server
python manage.py runserver

# Run on specific port
python manage.py runserver 8080

# Create migrations (after model changes)
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser (admin account)
python manage.py createsuperuser

# Open interactive Python shell with Django loaded
python manage.py shell

# Run tests
python manage.py test

# Collect static files (for production)
python manage.py collectstatic

# Check for errors/issues
python manage.py check

# Show SQL for migrations
python manage.py sqlmigrate polls 0001
```

### Shell Interactions

```bash
python manage.py shell
```

```python
# Import models
from polls.models import Question, Choice
from django.utils import timezone

# Create a question
q = Question.objects.create(
    question_text="What is your favorite color?",
    pub_date=timezone.now()
)

# Create choices
Choice.objects.create(question=q, choice_text="Red")
Choice.objects.create(question=q, choice_text="Blue")

# Query questions
questions = Question.objects.all()
for q in questions:
    print(q.question_text)

# Filter questions
recent = Question.objects.filter(
    pub_date__gte=timezone.now() - timedelta(days=7)
)

# Access related objects
q = Question.objects.first()
choices = q.choice_set.all()  # All choices for this question

# Update
q.votes = 10
q.save()

# Delete
q.delete()

# Exit shell
exit()
```

---

## Database Operations

### Making Model Changes

When you modify a model (add/remove/change fields):

1. **Create migration:**
   ```bash
   python manage.py makemigrations
   ```
   Creates migration files in `polls/migrations/`

2. **Review migration (optional):**
   ```bash
   python manage.py sqlmigrate polls 0002
   ```
   Shows the SQL that will be executed

3. **Apply migration:**
   ```bash
   python manage.py migrate
   ```
   Updates the database schema

### Reset Database

⚠️ **WARNING: This deletes all data!**

```bash
# Delete db.sqlite3
# Or use:
python manage.py flush  # Clears all data but keeps schema

# Then re-apply migrations
python manage.py migrate
```

### Database Queries in Code

```python
# Import models
from polls.models import Question, Choice

# CREATE
question = Question.objects.create(
    question_text="Question text?",
    pub_date=timezone.now()
)

# READ
all_questions = Question.objects.all()
first_question = Question.objects.first()
question = Question.objects.get(pk=1)  # Raises DoesNotExist if not found

# UPDATE
question.question_text = "Updated text"
question.save()

# DELETE
question.delete()

# FILTER
recent = Question.objects.filter(
    pub_date__lte=timezone.now()
).order_by('-pub_date')[:5]

# ANNOTATE (aggregate data)
from django.db.models import Count
questions_with_counts = Question.objects.annotate(
    total_votes=Count('choice__votes')
)
```

### Query Field Lookups

```python
# Common lookups
Question.objects.filter(pub_date__lte=timezone.now())      # Less than or equal
Question.objects.filter(question_text__icontains="color")  # Case-insensitive contains
Question.objects.filter(pub_date__year=2024)               # Year of date
Question.objects.filter(id__in=[1, 2, 3])                  # In list
```

---

## Troubleshooting

### **Port Already in Use**

```bash
# Find process using port 8000
netstat -ano | findstr :8000

# Kill process (Windows)
taskkill /PID <PID> /F

# Use different port
python manage.py runserver 8080
```

### **Module Not Found**

```bash
# Ensure venv is activated
# On Windows:
.\venv\Scripts\Activate.ps1

# Reinstall dependencies
pip install django
```

### **Migration Errors**

```bash
# Check status
python manage.py showmigrations

# If migrations are stuck:
python manage.py migrate polls zero  # Rollback all
python manage.py migrate              # Re-apply all
```

### **Superuser Forgot Password**

```bash
# Create another superuser
python manage.py createsuperuser

# Or clear auth from shell
python manage.py shell
>>> from django.contrib.auth.models import User
>>> User.objects.filter(username='admin').delete()
```

### **Template Not Found**

Django looks for templates in: `app/templates/app/template_name.html`

Ensure:
1. Template files are in correct folder: `polls/templates/polls/`
2. App is registered in `INSTALLED_APPS` (settings.py)
3. `APP_DIRS = True` in template settings

### **Migrations Not Detected**

```bash
# Ensure migrations folder has __init__.py
ls polls/migrations/

# If __init__.py is missing:
touch polls/migrations/__init__.py

# Create new migration
python manage.py makemigrations
```

---

## Learning Resources

### Official Documentation
- [Django Documentation](https://docs.djangoproject.com/)
- [Django Tutorial](https://docs.djangoproject.com/en/6.0/intro/tutorial01/)
- [Model Reference](https://docs.djangoproject.com/en/6.0/topics/db/models/)
- [QuerySet API](https://docs.djangoproject.com/en/6.0/ref/models/querysets/)
- [Class-Based Views](https://docs.djangoproject.com/en/6.0/topics/class-based-views/)

### Key Files to Review

When learning, focus on these files in order:

1. **models.py** - Start here to understand data structure
2. **admin.py** - See how models are registered
3. **urls.py** - Understand URL routing
4. **views.py** - Learn request/response handling
5. **templates/** - See how data is displayed

---

## Next Steps to Extend This Project

Ideas to practice Django concepts:

1. **Add Choice admin** - Register Choice model in admin with inline editing
2. **Add custom admin actions** - Bulk publish unpublished questions
3. **Add voting history** - Track who voted and when
4. **Add permissions** - Only certain users can create questions
5. **Add API** - Use Django REST framework to build an API
6. **Add tests** - Write unit tests for models and views
7. **Add search** - Filter questions by text search
8. **Add comments** - Let users comment on questions
9. **Add authentication** - User login/logout
10. **Style with CSS** - Add Bootstrap or Tailwind CSS

---

## Quick Reference Cheat Sheet

```python
# Models
class MyModel(models.Model):
    field = models.CharField(max_length=100)
    related = models.ForeignKey(OtherModel, on_delete=models.CASCADE)

# Views
class MyListView(generic.ListView):
    model = MyModel
    template_name = 'my_list.html'
    context_object_name = 'items'

# URLs
path('<int:pk>/', views.MyDetailView.as_view(), name='detail')

# Templates
{{ variable }}
{% for item in items %}...{% endfor %}
{% if condition %}...{% endif %}
{% url 'app:view_name' arg %}
{% csrf_token %}

# Queries
MyModel.objects.all()
MyModel.objects.filter(field='value')
MyModel.objects.get(pk=1)
MyModel.objects.create(field='value')
MyModel.objects.first()
MyModel.objects.count()
```

---

**Created:** 2026-07-28  
**Django Version:** 6.0.7  
**Python Version:** 3.14+

This README is your reference guide. Bookmark this file and refer back to it whenever you need to remember how something works in Django!
