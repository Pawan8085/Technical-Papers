# Django URLs and Routing

## 1. What a URL does

`urls.py` decides **which view runs for which address**. When a request comes in, Django checks the URL patterns from top to bottom and runs the view of the **first match**.

```
Request: /polls/5/
   ↓
urls.py  →  finds the matching pattern  →  runs the view
```

The list must be named `urlpatterns`. Django reads that exact name.

## 2. path()

```python
from django.urls import path
from . import views

urlpatterns = [
    path('about/', views.about, name='about'),
]
```

`path()` takes these arguments:

| Argument | Meaning | Example |
|---|---|---|
| route | The URL pattern | `'about/'` |
| view | The function (or class view) that runs | `views.about` |
| name | A label for the route (optional but recommended) | `name='about'` |

Rules for the route:

- Do **not** start it with `/`. Write `'about/'`, not `'/about/'`.
- Normally end it with `/`. Django redirects `/about` to `/about/` automatically (`APPEND_SLASH` is on by default).
- An empty route `''` means the root of the current level.

## 3. Project URLs and app URLs

Large sites split routes across files. The project `urls.py` hands off to each app's `urls.py` using `include()`.

```python
# mysite/urls.py  (project level)
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('admin/', admin.site.urls),
    path('polls/', include('polls.urls')),
]
```

```python
# polls/urls.py  (app level, create this file yourself)
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
    path('<int:question_id>/', views.detail, name='detail'),
]
```

How Django joins the two levels:

| Request | Project level matches | Remaining part sent to the app | App route that matches |
|---|---|---|---|
| `/polls/` | `polls/` | `''` | `''` (index) |
| `/polls/5/` | `polls/` | `5/` | `<int:question_id>/` (detail) |

The app's `urls.py` never repeats the `polls/` prefix. The prefix lives in one place, in the project file.

**Rules for `include()`:**

- Use it for every app's URLs.
- The only exception is `admin.site.urls`.
- The `path()` that holds `include()` should not end with a regex-style `$`. It only matches the beginning.

## 4. Path converters

Parts written inside `< >` capture a value from the URL and pass it to the view.

```python
path('<int:question_id>/', views.detail)
```

Syntax: `<converter:name>`

| Converter | Matches | Example URL | Value passed |
|---|---|---|---|
| `str` | Any text without `/` (default if no converter is written) | `/blog/hello/` | `'hello'` |
| `int` | Zero or a positive whole number | `/polls/5/` | `5` (an int) |
| `slug` | Letters, numbers, hyphens, underscores | `/post/my-first-post/` | `'my-first-post'` |
| `uuid` | A UUID | `/item/075194d3-6885-417e-a8a8-6c931e272f00/` | a `UUID` object |
| `path` | Any text **including** `/` | `/files/docs/a/b.txt` | `'docs/a/b.txt'` |

Important points:

- `int` does not match negative numbers or decimals. `/polls/-1/` and `/polls/abc/` give a 404.
- The **name** after the colon must match the view's parameter name.

```python
def detail(request, question_id):     # same name as <int:question_id>
    ...
```

- Django passes the captured values as keyword arguments, so the parameter **order** in the view does not matter. The **names** must match.
- `request` is always the first parameter.

### Multiple values

```python
path('<int:year>/<int:month>/', views.archive, name='archive')
```

```python
def archive(request, year, month):
    return HttpResponse(f"Archive for {month}/{year}")
```

`/2026/12/` gives `year=2026` and `month=12`.

## 5. Generic views and the pk name

Ready-made class views like `DetailView` read the id from a value named **`pk`**.

```python
path('<int:pk>/', views.DetailView.as_view(), name='detail')
```

| View type | Connect it like | Placeholder name |
|---|---|---|
| Function view | `views.detail` | Any name you like (`question_id`) |
| Class-based view | `views.DetailView.as_view()` | `pk` (or set `pk_url_kwarg`) |

Class-based views need `.as_view()`. It turns the class into a function that Django can call.

## 6. Naming routes

```python
path('<int:question_id>/results/', views.results, name='results')
```

`name='results'` is a **label** for the route. It is not the URL and not the function name. Use the label to build URLs, so paths are not hard-coded.

Benefits:

- If you change a path, you edit one line in `urls.py`. Every link updates by itself.
- Django builds the URL correctly, including slashes.

## 7. Namespaces with app_name

Two apps might both have a route named `detail`. Django cannot tell them apart. A **namespace** fixes this. Add `app_name` at the top of the app's `urls.py`:

```python
# polls/urls.py
from django.urls import path
from . import views

app_name = 'polls'

urlpatterns = [
    path('', views.index, name='index'),
    path('<int:question_id>/', views.detail, name='detail'),
]
```

Now every route is written as `namespace:name`:

| Without namespace | With namespace |
|---|---|
| `'detail'` | `'polls:detail'` |
| `'index'` | `'polls:index'` |

Common confusion: the namespace (`polls:`) and the URL prefix (`/polls/`) are two separate things. The namespace is the label group. The prefix comes from `path('polls/', include(...))`. They only happen to share a word.

**Rule:** once you add `app_name`, every `{% url %}` tag and `reverse()` call for that app must use the `polls:` prefix, or you get `NoReverseMatch`.

## 8. Building URLs in templates: {% url %}

```django-html
<a href="{% url 'polls:detail' question.id %}">Open</a>
```

How Django builds the URL:

1. It searches for the route named `polls:detail`.
2. It takes the pattern `<int:question_id>/`.
3. It adds the prefix from `include`: `polls/`.
4. It fills the placeholder with the value you passed.
5. Result: `/polls/5/`.

| Part | Job |
|---|---|
| `'polls:detail'` | **Selects** which route pattern to use |
| `question.id` | **Fills** the placeholder `<int:question_id>` |

The same id with a different label gives a different URL:

```django-html
{% url 'polls:detail'  5 %}   →  /polls/5/
{% url 'polls:results' 5 %}   →  /polls/5/results/
{% url 'polls:vote'    5 %}   →  /polls/5/vote/
```

### Several values

Pass one argument for every placeholder. Positional arguments fill the blanks **left to right**.

```python
path('<int:question_id>/choice/<int:choice_id>/', views.choice_detail, name='choice_detail')
```

```django-html
{% url 'polls:choice_detail' question.id choice.id %}
```

Named arguments are safer because order does not matter:

```django-html
{% url 'polls:choice_detail' choice_id=choice.id question_id=question.id %}
```

Do not mix positional and named arguments in one tag.

### Query strings

Optional values such as page numbers or search terms go in a query string. The `{% url %}` tag does not handle them, so add them by hand:

```django-html
<a href="{% url 'polls:index' %}?page=2">Next</a>
```

The view reads it with `request.GET.get('page')`.

| Need | Use |
|---|---|
| Required value that identifies something (an id) | Placeholder in the path |
| Optional value (page, filter, search) | Query string |

## 9. Building URLs in Python: reverse() and redirect()

```python
from django.urls import reverse

url = reverse('polls:results', args=(5,))
# '/polls/5/results/'

url = reverse('polls:results', kwargs={'question_id': 5})
# '/polls/5/results/'
```

`reverse()` is the Python version of `{% url %}`. A one-item tuple needs a trailing comma: `(5,)`.

A very common use is redirecting after a form is submitted:

```python
from django.http import HttpResponseRedirect
from django.urls import reverse

return HttpResponseRedirect(reverse('polls:results', args=(question.id,)))
```

The `redirect()` shortcut does both steps in one call:

```python
from django.shortcuts import redirect

return redirect('polls:results', question_id=question.id)
```

## 10. Route order matters

Django uses the **first** pattern that matches. A broad pattern placed early can hide a specific one.

```python
urlpatterns = [
    path('<str:name>/', views.profile),      # matches almost anything
    path('about/', views.about),             # never reached
]
```

`/about/` matches `<str:name>/` first, so `views.about` never runs. Put specific routes first:

```python
urlpatterns = [
    path('about/', views.about),
    path('<str:name>/', views.profile),
]
```

## 11. Complete example

```python
# mysite/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('polls/', include('polls.urls')),
    path('admin/', admin.site.urls),
]
```

```python
# polls/urls.py
from django.urls import path
from . import views

app_name = 'polls'

urlpatterns = [
    # /polls/
    path('', views.IndexView.as_view(), name='index'),

    # /polls/5/
    path('<int:pk>/', views.DetailView.as_view(), name='detail'),

    # /polls/5/results/
    path('<int:pk>/results/', views.ResultsView.as_view(), name='results'),

    # /polls/5/vote/
    path('<int:question_id>/vote/', views.vote, name='vote'),
]
```

```django-html
<a href="{% url 'polls:detail' question.id %}">Details</a>
<a href="{% url 'polls:results' question.id %}">Results</a>
<form action="{% url 'polls:vote' question.id %}" method="post">
```

## 12. Common mistakes

| Mistake | Error or result | Fix |
|---|---|---|
| Route starts with `/` (`'/about/'`) | Never matches | Write `'about/'` |
| `include()` forgotten | 404 or `ModuleNotFoundError` | Add `path('polls/', include('polls.urls'))` |
| Placeholder name differs from view parameter | `TypeError: ... unexpected keyword argument` | Make the names match exactly |
| Used `question_id` with a generic view | `AttributeError ... must be called with either an object pk or a slug` | Rename the placeholder to `pk` |
| Forgot `.as_view()` on a class view | Error about missing `request` argument | Write `views.DetailView.as_view()` |
| Added `app_name` but templates use `'detail'` | `NoReverseMatch` | Use `'polls:detail'` |
| Fewer arguments than placeholders in `{% url %}` | `NoReverseMatch` | Pass one value per placeholder |
| Mixed up the order of positional arguments | Wrong page, no error | Use named arguments |
| Broad pattern placed before a specific one | Specific route never runs | Put specific routes first |
| Missing trailing comma in `args=(5)` | Error, because `(5)` is just a number | Write `args=(5,)` |

## 13. Quick summary

- `urlpatterns` is the route table. Django uses the first match.
- `path(route, view, name=...)` creates a route. Do not start the route with `/`.
- `include()` hands a prefix off to an app's own `urls.py`. The app file never repeats the prefix.
- `<int:question_id>` captures a value. The name must match the view's parameter. Class-based generic views need `pk`.
- `name` is a label. The label picks the pattern, and the arguments fill the placeholders.
- `app_name` creates a namespace (`polls:detail`). Once you add it, use it everywhere.
- `{% url %}` builds URLs in templates. `reverse()` and `redirect()` build them in Python.
- Use named arguments when a URL has more than one placeholder.
