# Django Templates

## 1. What a template is

A template is an HTML file with extra Django syntax that fills in data and runs simple logic. The view sends data (the **context**), and the template shows it.

```python
# view
return render(request, "polls/index.html", {"name": "Pawan"})
```

```django-html
<!-- template -->
<h1>Hello, {{ name }}</h1>
```

Output: `<h1>Hello, Pawan</h1>`

## 2. Where templates live

Each app keeps its templates in a folder named `templates`, with a second folder of the app's name inside it.

```
polls/
└── templates/
    └── polls/
        ├── index.html
        └── detail.html
```

The view uses the path after `templates/`:

```python
render(request, "polls/index.html", context)
```

The second `polls` folder prevents clashes. If two apps both have `index.html` without it, Django may pick the wrong one.

### Project-level templates folder

For shared templates (like a base layout), create a `templates` folder next to `manage.py` and tell Django about it in `settings.py`:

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
| `DIRS` | Extra folders to search for templates |
| `APP_DIRS` | `True` means also search each app's `templates` folder |

## 3. The three kinds of syntax

| Syntax | Name | Purpose |
|---|---|---|
| `{{ ... }}` | Variable | **Prints** a value |
| `{% ... %}` | Tag | Runs **logic** (if, for, include, url) |
| `{# ... #}` | Comment | A note that is removed before the page is sent |

Short rule: `{{ }}` prints, `{% %}` does something.

## 4. Variables

```django-html
{{ name }}
{{ question.question_text }}
{{ skills.0 }}
{{ person.address.city }}
```

The dot does several lookups. For `question.question_text`, Django tries in this order:

1. Dictionary lookup: `question["question_text"]`
2. Attribute lookup: `question.question_text`
3. List index: `question[0]` (for `skills.0`)

Rules:

- A missing variable shows **nothing** and gives no error. A typo in a variable name silently shows a blank.
- To call a method, write it **without parentheses**: `{{ student.get_grade }}`, not `{{ student.get_grade() }}`.
- Methods that need arguments cannot be called from a template. Calculate the value in the view instead.
- Variables are **HTML-escaped** automatically. `<script>` becomes harmless text, which protects against XSS attacks.

## 5. Filters

A filter changes a value. Syntax: `{{ value|filter }}` or `{{ value|filter:argument }}`.

| Filter | Example | Result |
|---|---|---|
| `upper` | `{{ "hello"\|upper }}` | `HELLO` |
| `lower` | `{{ "HELLO"\|lower }}` | `hello` |
| `title` | `{{ "hello world"\|title }}` | `Hello World` |
| `capfirst` | `{{ "hello"\|capfirst }}` | `Hello` |
| `length` | `{{ skills\|length }}` | `3` |
| `default` | `{{ nickname\|default:"No nickname" }}` | Shows the text if the value is empty or missing |
| `truncatechars` | `{{ text\|truncatechars:20 }}` | Cuts to 20 characters, adds `…` |
| `truncatewords` | `{{ text\|truncatewords:5 }}` | Cuts to 5 words |
| `date` | `{{ question.pub_date\|date:"d M Y" }}` | `24 Dec 2026` |
| `time` | `{{ now\|time:"H:i" }}` | `14:30` |
| `join` | `{{ skills\|join:", " }}` | `Java, Python, Django` |
| `first` / `last` | `{{ skills\|first }}` | First or last item |
| `floatformat` | `{{ 3.14159\|floatformat:2 }}` | `3.14` |
| `add` | `{{ marks\|add:5 }}` | Adds 5 |
| `pluralize` | `{{ count }} vote{{ count\|pluralize }}` | `1 vote`, `2 votes` |
| `linebreaks` | `{{ text\|linebreaks }}` | Turns new lines into `<p>` and `<br>` |
| `safe` | `{{ html_text\|safe }}` | Turns off escaping. Use only for content you trust. |

Filters can be chained:

```django-html
{{ name|lower|capfirst }}
{{ text|truncatewords:10|upper }}
```

## 6. if / elif / else

```django-html
{% if marks >= 90 %}
    <p>Grade A</p>
{% elif marks >= 75 %}
    <p>Grade B</p>
{% else %}
    <p>Grade C or below</p>
{% endif %}
```

Operators that work: `==`, `!=`, `<`, `>`, `<=`, `>=`, `and`, `or`, `not`, `in`, `not in`.

```django-html
{% if user.is_authenticated and user.is_staff %} ... {% endif %}
{% if "Python" in skills %} ... {% endif %}
{% if not students %} No students {% endif %}
```

Checking if a list or queryset has items:

```django-html
{% if latest_question_list %}
    ...
{% else %}
    <p>No polls are available.</p>
{% endif %}
```

An empty list counts as false.

Every `{% if %}` needs a matching `{% endif %}`.

## 7. for loops

```django-html
<ul>
    {% for skill in skills %}
        <li>{{ skill }}</li>
    {% endfor %}
</ul>
```

### The empty clause

`{% empty %}` runs when the list has no items. It replaces a separate `if` check.

```django-html
<ul>
    {% for student in students %}
        <li>{{ student.full_name }}</li>
    {% empty %}
        <li>No students yet.</li>
    {% endfor %}
</ul>
```

### The forloop variable

Inside a loop, Django gives you a `forloop` object.

| Variable | Meaning |
|---|---|
| `forloop.counter` | Current position, starting at 1 |
| `forloop.counter0` | Current position, starting at 0 |
| `forloop.revcounter` | Position counted from the end |
| `forloop.first` | `True` on the first item |
| `forloop.last` | `True` on the last item |
| `forloop.parentloop` | The outer loop (in nested loops) |

Examples:

```django-html
{% for choice in question.choice_set.all %}
    <input type="radio" name="choice" id="choice{{ forloop.counter }}" value="{{ choice.id }}">
    <label for="choice{{ forloop.counter }}">{{ choice.choice_text }}</label>
{% endfor %}
```

```django-html
{% for skill in skills %}
    {{ skill }}{% if not forloop.last %}, {% endif %}
{% endfor %}
```

The second example prints `Java, Python, Django` with no comma after the last item.

### Looping over a dictionary

```django-html
{% for key, value in data.items %}
    <p>{{ key }}: {{ value }}</p>
{% endfor %}
```

### Related objects

For a `ForeignKey`, use the reverse name `modelname_set`:

```django-html
{% for choice in question.choice_set.all %}
    {{ choice.choice_text }} - {{ choice.votes }}
{% endfor %}
```

Note: `.all` has no parentheses in a template.

## 8. Linking with {% url %}

```django-html
<a href="{% url 'polls:detail' question.id %}">{{ question.question_text }}</a>
<form action="{% url 'polls:vote' question.id %}" method="post">
```

- The first part is the route name. It selects the URL pattern.
- The next values fill the placeholders of the pattern.
- Use named arguments when there is more than one placeholder:

```django-html
{% url 'polls:choice_detail' question_id=question.id choice_id=choice.id %}
```

- A query string is added by hand: `{% url 'polls:index' %}?page=2`.

## 9. Forms: csrf_token

Every form that uses `method="post"` must contain `{% csrf_token %}`.

```django-html
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

It inserts a hidden security token. Without it, Django rejects the form with a **403 Forbidden** error. It is not needed for `method="get"`.

## 10. Template inheritance

Inheritance lets you write the layout (header, footer, CSS links) **once** and reuse it on every page.

### Step 1: the base template

```django-html
{# templates/base.html #}
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}My Site{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    <header>
        <a href="{% url 'polls:index' %}">Home</a>
    </header>

    <main>
        {% block content %}
        {% endblock %}
    </main>

    <footer>
        <p>My footer</p>
    </footer>
</body>
</html>
```

A `{% block name %}` is a hole that child pages can fill.

### Step 2: a child template

```django-html
{# polls/templates/polls/index.html #}
{% extends "base.html" %}

{% block title %}Polls{% endblock %}

{% block content %}
    <h1>Latest polls</h1>
    {% for question in latest_question_list %}
        <p>{{ question.question_text }}</p>
    {% endfor %}
{% endblock %}
```

Rules:

- `{% extends %}` must be the **first tag** in the file.
- Only content inside `{% block %}` tags shows up in a child page. Anything outside blocks is ignored.
- Block names must match between the parent and the child.
- Give `{% endblock %}` the name for clarity in big files: `{% endblock content %}`.
- `{% block.super %}` inside a child block keeps the parent's content and adds to it:

```django-html
{% block title %}{{ block.super }} - Polls{% endblock %}
```

- The base template must be found by Django. Put it in a project-level `templates` folder and add that folder to `DIRS` (see section 2).

## 11. include

`{% include %}` inserts another template file. Use it for small reusable pieces.

```django-html
{% include "partials/navbar.html" %}
{% include "partials/student_card.html" with student=student show_email=True %}
```

| | `extends` | `include` |
|---|---|---|
| Purpose | A page built on a layout | A small piece placed inside a page |
| How many per file | One | As many as you need |
| Data | Receives the full context | Receives the context, and extra values via `with` |

## 12. Static files in templates

```django-html
{% load static %}
<link rel="stylesheet" href="{% static 'css/style.css' %}">
<script src="{% static 'js/app.js' %}"></script>
<img src="{% static 'images/logo.png' %}" alt="Logo">
```

- `{% load static %}` must appear **in every template that uses `{% static %}`**, near the top.
- In a child template that uses `extends`, `{% load %}` comes right after `{% extends %}`, and it is needed again in the child if the child uses `{% static %}`.

## 13. Other useful tags

| Tag | Use |
|---|---|
| `{% comment %} ... {% endcomment %}` | Multi-line comment |
| `{# one line #}` | Single-line comment |
| `{% with total=students.count %} ... {% endwith %}` | Store a value in a short name inside the block |
| `{% now "Y" %}` | Prints the current date or time, here the year |
| `{% load static %}` | Loads the tag library for `{% static %}` |
| `{% spaceless %}` | Removes whitespace between HTML tags |
| `{% autoescape off %}` | Turns off HTML escaping for a block (use carefully) |
| `{% cycle 'odd' 'even' %}` | Alternates values in a loop (useful for striped rows) |

```django-html
{% with total=question.choice_set.count %}
    <p>{{ total }} choices</p>
{% endwith %}
```

```django-html
{% for student in students %}
    <tr class="{% cycle 'odd' 'even' %}">...</tr>
{% endfor %}
```

## 14. Context from the view

```python
def about(request):
    context = {
        "name": "Pawan",
        "skills": ["Java", "Python", "Django"],
        "is_learning": True,
    }
    return render(request, "about.html", context)
```

The dictionary keys become the variable names in the template. A wrong key gives a blank, not an error.

## 15. Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Template in the wrong folder | `TemplateDoesNotExist` | Use `app/templates/app/file.html` |
| App not in `INSTALLED_APPS` | `TemplateDoesNotExist` | Add the app |
| `APP_DIRS` is `False` | App templates are not found | Set it to `True` |
| Base template not found | `TemplateDoesNotExist: base.html` | Put it in a project `templates` folder and add it to `DIRS` |
| Called a method with parentheses (`get_grade()`) | `TemplateSyntaxError` | Write `get_grade` |
| Typo in a variable name | Blank output, no error | Check the name against the context key |
| Forgot `{% endif %}`, `{% endfor %}` or `{% endblock %}` | `TemplateSyntaxError` | Close every tag |
| Forgot `{% load static %}` | `Invalid block tag: 'static'` | Add it near the top |
| `{% extends %}` not on the first line | `TemplateSyntaxError` | Make it the first tag |
| Content outside blocks in a child template | It does not appear | Move it inside a block |
| Forgot `{% csrf_token %}` in a POST form | 403 error | Add it inside the form |
| Used `\|safe` on user input | Security risk (XSS) | Never mark user input as safe |
| Used `<!-- -->` for a private note | It shows in "View source" | Use `{# #}` |

## 16. Quick summary

- A template is HTML plus Django syntax. The view sends data as a dictionary (the context).
- `{{ }}` prints a value, `{% %}` runs logic, `{# #}` is a comment.
- Dots reach inside objects. Methods are called without parentheses.
- Filters change values: `{{ value|filter:arg }}`.
- `if`/`elif`/`else`, `for`/`empty` and `forloop` handle logic and loops. Close every tag.
- `{% url 'app:name' arg %}` builds links. `{% csrf_token %}` goes in every POST form.
- `{% extends %}` and `{% block %}` give a shared layout. `{% include %}` reuses small pieces.
- `{% load static %}` and `{% static 'path' %}` add CSS, JS and images.
- Output is escaped automatically, which protects against XSS.
