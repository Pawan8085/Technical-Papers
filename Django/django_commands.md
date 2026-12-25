# Django Commands Cheat Sheet

## 1. Environment Setup

| Command | What it does |
|---|---|
| `python3 -m venv venv` | Creates a virtual environment named `venv` |
| `source venv/bin/activate` | Activates the venv (Linux/Mac) |
| `deactivate` | Leaves the venv |
| `conda create -n django2 -c conda-forge --override-channels python=3.7 -y` | Creates a conda environment with Python 3.7 |
| `conda activate django2` | Activates the conda environment |
| `conda deactivate` | Leaves the conda environment |
| `pip install Django==2.0.7` | Installs a specific Django version |
| `pip freeze > requirements.txt` | Saves all installed packages to a file |
| `pip install -r requirements.txt` | Installs everything listed in that file |
| `python -m django --version` | Shows the installed Django version |

## 2. Project and App Creation

| Command | What it does |
|---|---|
| `django-admin startproject mysite .` | Creates a new project in the current folder |
| `python manage.py startapp posts` | Creates a new app named `posts` |

After `startapp`, add the app name to `INSTALLED_APPS` in `settings.py`:

```python
INSTALLED_APPS = [
    ...
    'posts',
]
```

## 3. Running the Server

| Command | What it does |
|---|---|
| `python manage.py runserver` | Starts the server on `127.0.0.1:8000` |
| `python manage.py runserver 8080` | Starts the server on a custom port |
| `python manage.py runserver 0.0.0.0:8000` | Makes the server reachable from other devices on the network |
| `Ctrl + C` | Stops the server |

The server auto-reloads when you save a Python file.

## 4. Database and Migrations

| Command | What it does |
|---|---|
| `python manage.py makemigrations` | Creates migration files from changes in your models |
| `python manage.py makemigrations posts` | Same, but only for the `posts` app |
| `python manage.py migrate` | Applies migrations to the database (creates or alters tables) |
| `python manage.py showmigrations` | Lists all migrations and shows which are applied |
| `python manage.py sqlmigrate posts 0001` | Shows the SQL that a migration will run |
| `python manage.py migrate posts 0001` | Moves the app to a specific migration (forward or back) |
| `python manage.py dbshell` | Opens the database command-line shell |
| `python manage.py inspectdb` | Generates models from an existing database |

Usual order after changing `models.py`:

```bash
python manage.py makemigrations
python manage.py migrate
```

## 5. Admin Panel

| Command | What it does |
|---|---|
| `python manage.py createsuperuser` | Creates an admin login (username, email, password) |
| `python manage.py changepassword username` | Changes a user's password |

Admin URL: `http://127.0.0.1:8000/admin/`

Required line in the project `urls.py`:

```python
path('admin/', admin.site.urls),
```

Register a model in the app's `admin.py` to show it in the admin:

```python
from django.contrib import admin
from .models import Post

admin.site.register(Post)
```

## 6. Shell (Testing Code Interactively)

| Command | What it does |
|---|---|
| `python manage.py shell` | Opens a Python shell with Django loaded |

```python
>>> from posts.models import Post
>>> Post.objects.all()
```

## 7. Static Files

| Command | What it does |
|---|---|
| `python manage.py collectstatic` | Gathers all static files into one folder (for production) |
| `python manage.py findstatic css/style.css` | Shows where Django finds a static file (useful for debugging CSS) |

Settings needed for a project-level `static` folder:

```python
STATIC_URL = '/static/'

STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static'),
]
```

## 8. Checks and Testing

| Command | What it does |
|---|---|
| `python manage.py check` | Checks the project for configuration errors |
| `python manage.py test` | Runs all tests |
| `python manage.py test posts` | Runs the tests of one app only |

## 9. Help and Other Tools

| Command | What it does |
|---|---|
| `python manage.py help` | Lists all available commands |
| `python manage.py help migrate` | Shows help for one command |
| `python manage.py diffsettings` | Shows settings that differ from Django's defaults |
| `python manage.py flush` | **Deletes all data** in the database, so be careful |

## Daily Workflow

Start working:

```bash
conda activate django2          # or: source venv/bin/activate
cd ~/django_tutorial
python manage.py runserver
```

After changing a model:

```bash
python manage.py makemigrations
python manage.py migrate
```
