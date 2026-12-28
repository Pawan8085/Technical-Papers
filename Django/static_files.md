# Django Static Files

## 1. What static files are

Static files are files that do not change per request: **CSS, JavaScript, images and fonts**. Django does not treat them like templates. It serves them from a separate system called `staticfiles`.

| Type | Examples | Handled by |
|---|---|---|
| Static files | `style.css`, `app.js`, `logo.png` | `django.contrib.staticfiles` |
| Templates | `index.html` | Django template engine |
| Media files | Photos uploaded by users | `MEDIA_URL` and `MEDIA_ROOT` (not covered here) |

Static files are files **you** write and ship with the project. Media files are files **users** upload.

## 2. Requirements

For static files to work in development you need:

1. `'django.contrib.staticfiles'` in `INSTALLED_APPS` (it is there by default).
2. `STATIC_URL` set in `settings.py`.
3. The files stored in the correct folders (section 3 or 4).
4. `{% load static %}` and `{% static %}` in the template.
5. `DEBUG = True`, which makes `runserver` serve static files automatically.

## 3. Option A: static folder inside an app

```
polls/
├── static/
│   └── polls/
│       ├── css/
│       │   └── style.css
│       └── images/
│           └── background.png
└── templates/
    └── polls/
        └── index.html
```

Why the second `polls` folder? It is the same reason as in templates. If two apps both have `css/style.css`, Django finds only one of them. The app-name folder gives every file a unique path.

Usage in the template:

```django-html
{% load static %}
<link rel="stylesheet" href="{% static 'polls/css/style.css' %}">
```

Django finds `static` folders inside every app listed in `INSTALLED_APPS` automatically. No extra setting is needed.

## 4. Option B: static folder at project level

Use this for files shared by the whole site (a global stylesheet, a logo).

```
project/
├── manage.py
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   └── images/
│       └── logo.png
├── mysite/
└── polls/
```

This folder is **not** found automatically. Add it in `settings.py`:

```python
STATIC_URL = '/static/'

STATICFILES_DIRS = [
    BASE_DIR / 'static',
]
```

Older style, same result:

```python
import os

STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static'),
]
```

Usage in the template:

```django-html
{% load static %}
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

Here the path starts at `css/`, because `static/` itself is the root.

## 5. The settings

| Setting | Meaning | Example |
|---|---|---|
| `STATIC_URL` | The URL prefix that static files are served under | `'/static/'` |
| `STATICFILES_DIRS` | Extra folders to search for static files (project level) | `[BASE_DIR / 'static']` |
| `STATIC_ROOT` | The single folder where `collectstatic` gathers all files (production only) | `BASE_DIR / 'staticfiles'` |

- `STATIC_URL = 'static/'` and `STATIC_URL = '/static/'` both work in newer Django. The leading slash is the safer style for older versions.
- Use the exact name **`STATICFILES_DIRS`**. A wrong name such as `STATIC_DIRS` is silently ignored, and your files are never found.
- `STATICFILES_DIRS` and `STATIC_ROOT` must **not** point to the same folder.

## 6. Using static files in templates

### Always load the tag library

```django-html
{% load static %}
```

- It must be in **every template** that uses `{% static %}`.
- Put it near the top. In a child template, it goes right after `{% extends %}`.
- Without it you get: `Invalid block tag on line N: 'static'`.

### CSS

```django-html
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

### JavaScript

```django-html
<script src="{% static 'js/app.js' %}"></script>
```

Put scripts at the end of `<body>` so the page loads first.

### Images

```django-html
<img src="{% static 'images/logo.png' %}" alt="Logo">
```

### Background image in HTML

```django-html
<div style="background-image: url('{% static 'images/hero.jpg' %}');">
```

### Full example

```django-html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Home</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    <img src="{% static 'images/logo.png' %}" alt="Logo">
    <h1>Home</h1>
    <script src="{% static 'js/app.js' %}"></script>
</body>
</html>
```

## 7. What {% static %} does

`{% static 'css/style.css' %}` combines `STATIC_URL` with the path you give:

```
STATIC_URL        =  /static/
{% static 'css/style.css' %}  →  /static/css/style.css
```

The browser requests `/static/css/style.css`. In development, `runserver` finds the file in your static folders and sends it.

Why not write `href="/static/css/style.css"` by hand? If you change `STATIC_URL` later (or move static files to a CDN), every hand-written path breaks. The `{% static %}` tag updates all of them at once.

## 8. Using static files in CSS files

CSS files are not templates, so `{% static %}` does not work inside them. Use **relative paths** from the CSS file:

```
static/
├── css/
│   └── style.css
└── images/
    └── bg.png
```

```css
/* static/css/style.css */
body {
    background-image: url('../images/bg.png');
}
```

`../images/bg.png` means: go up out of `css/`, then into `images/`.

## 9. Debugging static files

### Check if Django can find a file

```bash
python manage.py findstatic css/style.css
```

- Found: prints the file's full path.
- Not found: prints `No matching file found`.

### Check in the browser

1. Open the page and press `F12`.
2. Go to the **Network** tab and refresh.
3. Look for your file:

| Status | Meaning |
|---|---|
| `200` | File found and loaded. Look for a problem inside the file itself. |
| `404` | Django cannot find the file. Recheck folder, path and settings. |

You can also open the file URL directly, for example `http://127.0.0.1:8000/static/css/style.css`. If you see the CSS text, serving works.

### Hard refresh

The browser may cache the old CSS. Use `Ctrl + Shift + R` (or `Cmd + Shift + R` on Mac).

### Restart the server

If you just created the `static` folder, stop the server (`Ctrl + C`) and run `python manage.py runserver` again.

## 10. Production: collectstatic

When `DEBUG = False`, Django stops serving static files. A real web server (Nginx, Apache) or a service like WhiteNoise must serve them. Before that, you gather all static files into one folder.

```python
# settings.py
STATIC_ROOT = BASE_DIR / 'staticfiles'
```

```bash
python manage.py collectstatic
```

What it does:

1. Searches every app's `static` folder and every folder in `STATICFILES_DIRS`.
2. Copies all files into `STATIC_ROOT`.
3. Includes the admin panel's own CSS and JS, so the admin looks right in production.

Rules:

- Run it every time static files change before deployment.
- `STATIC_ROOT` is output only. Never edit files in it. Edit the originals in your app or project `static` folders.
- Do not commit `STATIC_ROOT` to Git. Add `staticfiles/` to `.gitignore`.

### WhiteNoise (simple production serving)

WhiteNoise lets Django serve its own static files in production without Nginx. Install it:

```bash
pip install whitenoise
```

Add it to `MIDDLEWARE`, right after `SecurityMiddleware`:

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',
    ...
]
```

Then run `collectstatic` before starting the app.

## 11. Static vs media files

| | Static | Media |
|---|---|---|
| Who adds them | The developer | Users (uploads) |
| Examples | `style.css`, `logo.png` | Profile photos, uploaded documents |
| URL setting | `STATIC_URL` | `MEDIA_URL` |
| Folder setting | `STATICFILES_DIRS`, `STATIC_ROOT` | `MEDIA_ROOT` |
| Template tag | `{% static %}` | `{{ model.file.url }}` |

## 12. Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| `STATIC_DIRS` instead of `STATICFILES_DIRS` | Files never found, no error | Use the exact name `STATICFILES_DIRS` |
| Project-level `static` folder not added to `STATICFILES_DIRS` | 404 for the file | Add `BASE_DIR / 'static'` |
| Folder named `statics`, `Static` or `static_files` | 404 | Name it exactly `static` (lowercase) |
| Forgot `{% load static %}` | `Invalid block tag: 'static'` | Add it at the top of the template |
| Wrong path in `{% static %}` | 404 | Check the path from the root of the static folder |
| Wrote `/static/css/style.css` by hand | Works now, breaks if `STATIC_URL` changes | Use `{% static %}` |
| Missing quotes in the tag (`{% static css/style.css %}`) | `TemplateSyntaxError` | Quote the path: `{% static 'css/style.css' %}` |
| Used `{% static %}` inside a `.css` file | The text appears literally, nothing works | Use relative paths such as `../images/bg.png` |
| Changed CSS but the page looks the same | Browser cache | Hard refresh with `Ctrl + Shift + R` |
| New `static` folder created while the server runs | Not picked up | Restart the server |
| Site loses all styling when `DEBUG = False` | Django no longer serves static files | Run `collectstatic` and serve with WhiteNoise or Nginx |
| `STATICFILES_DIRS` and `STATIC_ROOT` pointing to the same folder | `ImproperlyConfigured` error | Use two different folders |
| Admin panel has no styling in production | `collectstatic` was not run | Run it and serve `STATIC_ROOT` |

## 13. Quick summary

- Static files are CSS, JS, images and fonts. They are served by `django.contrib.staticfiles`.
- App-level: `app/static/app/...` is found automatically. Project-level: `static/` next to `manage.py` needs `STATICFILES_DIRS`.
- `STATIC_URL` is the URL prefix. `STATICFILES_DIRS` lists extra folders. `STATIC_ROOT` is the production collection folder.
- In templates: `{% load static %}` first, then `{% static 'path' %}`.
- In CSS files, use relative paths, not template tags.
- Debug with `findstatic`, the Network tab, and a hard refresh.
- For production, run `collectstatic` and serve the files with WhiteNoise or a web server.
