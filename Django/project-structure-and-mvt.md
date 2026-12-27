# Django Project Structure and MVT

## 1. Project vs App

| Term | Meaning | Example |
|---|---|---|
| **Project** | The whole website. It holds the settings and the main URL list. | `mysite`, `studentmanager` |
| **App** | One feature of the website. It has its own models, views and templates. | `polls`, `students`, `accounts` |

- One project can have many apps.
- An app can be reused in other projects.
- Creating an app does nothing until you add it to `INSTALLED_APPS`.

```bash
django-admin startproject mysite .      # create the project
python manage.py startapp polls         # create an app
```

The `.` at the end of `startproject` creates the project in the current folder. Without it, you get an extra nested folder.

## 2. Files created by startproject

```
project/
├── manage.py
└── mysite/
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    ├── asgi.py
    └── wsgi.py
```

| File | Job |
|---|---|
| `manage.py` | Command tool. Used for `runserver`, `migrate`, `startapp` and more. |
| `mysite/__init__.py` | Empty file. It tells Python this folder is a package. |
| `settings.py` | All configuration of the project. |
| `urls.py` | The main URL list. Every request starts here. |
| `wsgi.py` | Connects Django to a normal web server (used in deployment). |
| `asgi.py` | Same idea for async servers. Newer Django versions create it. |

You will mostly edit `settings.py` and `urls.py`. You rarely touch the other files.

## 3. Files created by startapp

```
polls/
├── __init__.py
├── admin.py
├── apps.py
├── migrations/
│   └── __init__.py
├── models.py
├── tests.py
└── views.py
```

| File | Job |
|---|---|
| `models.py` | Database tables written as Python classes. |
| `views.py` | The functions or classes that handle requests. |
| `admin.py` | Registers models in the admin panel. |
| `apps.py` | App configuration (the app's name). |
| `tests.py` | Automated tests. |
| `migrations/` | Files that record changes to the database tables. Django generates them. |

Files you create yourself:

| File or folder | Job |
|---|---|
| `urls.py` | The app's own URL list. Django does **not** create this one. |
| `templates/polls/` | HTML files of the app. |
| `static/polls/` | CSS, JS and images of the app. |
| `forms.py` | Forms of the app. |

The extra `polls` folder inside `templates` keeps template names from clashing with other apps.

```
polls/
└── templates/
    └── polls/
        └── index.html
```

## 4. MVT: Model, View, Template

Django follows the MVT pattern.

| Part | What it does | Where it lives |
|---|---|---|
| **Model** | Talks to the database | `models.py` |
| **View** | Receives the request, does the work, returns a response | `views.py` |
| **Template** | The HTML page that is shown | `templates/` folder |

There is one more piece: **URLs**. `urls.py` decides which view runs for which address.

**Important:** Django's *View* is the part that holds the logic (the controller in MVC). Django's *Template* is the HTML (the view in MVC). The names are shifted, so do not mix them up.

## 5. Request flow

What happens when someone opens `/polls/5/`:

```
Browser
  ↓
mysite/urls.py          finds path('polls/', include('polls.urls'))
  ↓
polls/urls.py           finds path('<int:pk>/', views.detail)
  ↓
polls/views.py          detail() runs, asks the model for data
  ↓
polls/models.py         gets the row from the database
  ↓
templates/polls/detail.html   the data is placed in the HTML
  ↓
Browser                 receives the final page
```

Short version: **URL → View → Model → Template → Response**.

A simple example with all parts:

```python
# mysite/urls.py
from django.urls import include, path

urlpatterns = [
    path('polls/', include('polls.urls')),
]
```

```python
# polls/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('<int:question_id>/', views.detail, name='detail'),
]
```

```python
# polls/views.py
from django.shortcuts import get_object_or_404, render
from .models import Question

def detail(request, question_id):
    question = get_object_or_404(Question, pk=question_id)
    return render(request, 'polls/detail.html', {'question': question})
```

```django-html
<!-- polls/templates/polls/detail.html -->
<h1>{{ question.question_text }}</h1>
```

## 6. Registering an app

Django only knows about apps listed in `INSTALLED_APPS`. Models, templates and the admin of an unlisted app are ignored.

```python
INSTALLED_APPS = [
    'polls.apps.PollsConfig',       # our app
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

Writing just `'polls'` also works. `'polls.apps.PollsConfig'` is the style used in the official docs.

## 7. Important settings in settings.py

### BASE_DIR

```python
BASE_DIR = Path(__file__).resolve().parent.parent
```

The path of the project root folder (where `manage.py` is). Other paths are built from it.

### SECRET_KEY

```python
SECRET_KEY = 'django-insecure-...'
```

Used for security features such as sessions and CSRF tokens. Never share it or push it to a public repository.

### DEBUG

```python
DEBUG = True
```

- `True`: detailed error pages. Use it only while developing.
- `False`: plain error pages. Required in production.

### ALLOWED_HOSTS

```python
ALLOWED_HOSTS = []
```

The domain names the site may serve. An empty list is fine while `DEBUG = True`. In production, list your domain:

```python
ALLOWED_HOSTS = ['example.com', 'www.example.com']
```

### INSTALLED_APPS

The list of active apps (see section 6).

### MIDDLEWARE

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    ...
]
```

Small pieces of code that run on every request and response (sessions, security, CSRF, login). The order matters.

### ROOT_URLCONF

```python
ROOT_URLCONF = 'mysite.urls'
```

Tells Django which file is the main URL list.

### TEMPLATES

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
        'APP_DIRS': True,
        ...
    },
]
```

| Option | Meaning |
|---|---|
| `DIRS` | Extra folders to look for templates (for example a project-level `templates` folder). |
| `APP_DIRS` | `True` means also look inside every app's `templates` folder. |

### DATABASES

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
```

SQLite is a single file and needs no setup. To use another database, change `ENGINE` and add connection details:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'mydb',
        'USER': 'myuser',
        'PASSWORD': 'mypassword',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### Static files

```python
STATIC_URL = '/static/'

STATICFILES_DIRS = [
    BASE_DIR / 'static',
]
```

| Setting | Meaning |
|---|---|
| `STATIC_URL` | The URL prefix used for static files. |
| `STATICFILES_DIRS` | Extra folders with static files (for a project-level `static` folder). |

The name is `STATICFILES_DIRS`. A wrong name such as `STATIC_DIRS` is silently ignored.

### Language and time

```python
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_TZ = True
```

For India, you can set `TIME_ZONE = 'Asia/Kolkata'`.

### DEFAULT_AUTO_FIELD

```python
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
```

The type of the automatic `id` column. Newer Django versions add this line.

## 8. Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| App not in `INSTALLED_APPS` | Models, templates and admin of the app are ignored | Add the app to the list |
| No `urls.py` in the app, or no `include()` | 404, or an error on startup | Create `polls/urls.py` and use `include()` |
| Templates not in `templates/<appname>/` | `TemplateDoesNotExist` | Use the double folder structure |
| Wrong setting name (`STATIC_DIRS`) | Setting is silently ignored | Use the exact name `STATICFILES_DIRS` |
| `DEBUG = True` in production | Shows private details in error pages | Set `DEBUG = False` |
| Running `manage.py` from the wrong folder | `can't open file 'manage.py'` | `cd` to the folder that contains `manage.py` |

## 9. Quick summary

- Project = whole site. App = one feature.
- `startproject` creates settings and the main URLs. `startapp` creates models, views and admin.
- MVT: Model (database), View (logic), Template (HTML).
- Flow: URL → View → Model → Template → Response.
- Every new app must be added to `INSTALLED_APPS`.
- `settings.py` controls apps, middleware, templates, database, static files, and language and time.
