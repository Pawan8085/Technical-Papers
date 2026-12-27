# Django Views

## 1. What a view is

A view is a Python function (or class) that **receives a request and returns a response**. It is the place where the logic of a page lives.

```python
from django.http import HttpResponse

def index(request):
    return HttpResponse("Hello, world.")
```

Rules:

- The first parameter is always `request`.
- A view **must return** a response object. If it returns nothing, Django raises an error.
- Views live in `views.py` of the app.

## 2. The request object

`request` holds everything about the incoming request.

| Attribute | Meaning | Example |
|---|---|---|
| `request.method` | The HTTP method as text | `'GET'`, `'POST'` |
| `request.GET` | Query string values (dictionary-like) | `/search/?q=django` gives `request.GET['q']` |
| `request.POST` | Submitted form values (dictionary-like) | `request.POST['choice']` |
| `request.FILES` | Uploaded files | `request.FILES['photo']` |
| `request.user` | The logged-in user (or an anonymous user) | `request.user.username` |
| `request.path` | The URL path | `'/polls/5/'` |
| `request.COOKIES` | Cookies sent by the browser | `request.COOKIES.get('theme')` |
| `request.session` | Session data (dictionary-like) | `request.session['cart']` |
| `request.body` | Raw request body as bytes (useful for JSON) | `json.loads(request.body)` |

### Reading GET and POST safely

```python
request.GET['q']            # KeyError if 'q' is missing
request.GET.get('q')        # None if missing
request.GET.get('q', '')    # '' if missing (a default value)
```

Use `.get()` for optional values. Use `[...]` only when the key must exist.

```python
def search(request):
    term = request.GET.get('q', '')
    page = request.GET.get('page', 1)
    return HttpResponse(f"Searching for {term}, page {page}")
```

URL: `/search/?q=django&page=2`.

### Checking the method

```python
def my_view(request):
    if request.method == 'POST':
        ...     # handle the submitted data
    else:
        ...     # GET: show the page or an empty form
```

## 3. Responses

### HttpResponse

Returns plain text or raw HTML.

```python
from django.http import HttpResponse

def about(request):
    return HttpResponse("I am the About page.")
```

Optional arguments:

```python
HttpResponse("Not allowed", status=403)
HttpResponse("data", content_type="text/plain")
```

### render

Loads a template, fills it with data, and returns the response. This is the most used shortcut.

```python
from django.shortcuts import render

def index(request):
    context = {"name": "Pawan", "skills": ["Python", "Django"]}
    return render(request, "polls/index.html", context)
```

| Argument | Meaning |
|---|---|
| `request` | The request object |
| `"polls/index.html"` | Template path, relative to the `templates` folder |
| `context` | A dictionary. The keys become variable names in the template. |

The dictionary is called the **context**. A key such as `"name"` is used as `{{ name }}` in the template.

### JsonResponse

Returns JSON. Use it for APIs.

```python
from django.http import JsonResponse

def students_api(request):
    data = {"name": "Asha", "marks": 88}
    return JsonResponse(data)
```

To return a list, add `safe=False`:

```python
def numbers(request):
    return JsonResponse([1, 2, 3], safe=False)
```

A dictionary works without `safe=False`. A list does not.

A model's queryset is not JSON-ready. Convert it first:

```python
def students_api(request):
    students = list(Student.objects.values("id", "first_name", "marks"))
    return JsonResponse(students, safe=False)
```

### redirect

Sends the browser to another URL.

```python
from django.shortcuts import redirect

def old_page(request):
    return redirect("polls:index")                         # by route name
    return redirect("polls:detail", question_id=5)         # route name with arguments
    return redirect("/polls/")                             # by path
    return redirect("https://example.com")                 # external URL
```

The older, longer way gives the same result:

```python
from django.http import HttpResponseRedirect
from django.urls import reverse

return HttpResponseRedirect(reverse("polls:results", args=(question.id,)))
```

## 4. Getting objects or showing 404

### get_object_or_404

```python
from django.shortcuts import get_object_or_404, render

def detail(request, question_id):
    question = get_object_or_404(Question, pk=question_id)
    return render(request, "polls/detail.html", {"question": question})
```

- If the row exists, you get the object.
- If it does not, Django shows a 404 page.

The long way:

```python
from django.http import Http404

def detail(request, question_id):
    try:
        question = Question.objects.get(pk=question_id)
    except Question.DoesNotExist:
        raise Http404("Question does not exist")
    return render(request, "polls/detail.html", {"question": question})
```

`get_object_or_404` replaces this whole `try/except`.

### get_list_or_404

```python
from django.shortcuts import get_list_or_404

students = get_list_or_404(Student, marks__gte=50)
```

It returns a list, or a 404 if the list is empty. Use it only when an empty result should count as "not found."

## 5. Handling GET and POST in one view

A common pattern is one view for a page with a form. `GET` shows the form and `POST` processes it.

```python
def add(request):
    if request.method == "POST":
        form = StudentForm(request.POST)
        if form.is_valid():
            student = form.save()
            return redirect("students:detail", student_id=student.id)
    else:
        form = StudentForm()
    return render(request, "students/add.html", {"form": form})
```

| Case | What happens |
|---|---|
| `GET` | An empty form is shown. |
| `POST`, valid | The data is saved and the browser is redirected. |
| `POST`, invalid | The page is shown again with the user's input and error messages. |

### Post/Redirect/Get

After a successful `POST`, **always redirect** instead of rendering a page. If you render directly, refreshing the browser submits the form again (for example, a vote counted twice). After a redirect, the last request is a harmless `GET`.

### Limiting allowed methods

```python
from django.views.decorators.http import require_POST, require_http_methods

@require_POST
def delete_student(request, student_id):
    ...

@require_http_methods(["GET", "POST"])
def add(request):
    ...
```

A disallowed method gets a 405 response.

## 6. The vote view (full example)

```python
from django.db.models import F
from django.http import HttpResponseRedirect
from django.shortcuts import get_object_or_404, render
from django.urls import reverse

from .models import Choice, Question


def vote(request, question_id):
    question = get_object_or_404(Question, pk=question_id)
    try:
        selected_choice = question.choice_set.get(pk=request.POST["choice"])
    except (KeyError, Choice.DoesNotExist):
        # Show the form again with an error
        return render(
            request,
            "polls/detail.html",
            {"question": question, "error_message": "You didn't select a choice."},
        )
    else:
        selected_choice.votes = F("votes") + 1
        selected_choice.save()
        return HttpResponseRedirect(reverse("polls:results", args=(question.id,)))
```

Notes:

- `request.POST["choice"]` raises `KeyError` if no radio button was selected.
- `choice_set` is the reverse side of the foreign key: all choices of this question.
- `try/except/else`: the `else` block runs only if no exception happened.
- `F("votes") + 1` lets the database do the addition (`votes = votes + 1`), so two users voting at once do not lose a vote.

## 7. Views with extra data from the URL

The values captured in the URL arrive as parameters. The names must match.

```python
# urls.py
path("<int:year>/<int:month>/", views.archive, name="archive")
```

```python
# views.py
def archive(request, year, month):
    return HttpResponse(f"Archive for {month}/{year}")
```

## 8. Class-based views

A class-based view (CBV) is a class that already contains common behavior. You only fill in the details.

| | Function view | Class-based view |
|---|---|---|
| Code you write | Everything | Only the parts that differ |
| Best for | Custom logic (like `vote`) | Common patterns: list, detail, create, update, delete |
| Connect to a URL | `views.index` | `views.IndexView.as_view()` |

### ListView

Shows a list of objects.

```python
from django.views import generic

class IndexView(generic.ListView):
    template_name = "polls/index.html"
    context_object_name = "latest_question_list"

    def get_queryset(self):
        return Question.objects.order_by("-pub_date")[:5]
```

| Option | Meaning |
|---|---|
| `model` | Which table to read. Use it when you want all rows. |
| `template_name` | Template file to render |
| `context_object_name` | Variable name in the template. The default is `<modelname>_list`, for example `question_list`. |
| `get_queryset()` | Decides which rows to show (filtering, ordering, slicing) |

### DetailView

Shows one object.

```python
class DetailView(generic.DetailView):
    model = Question
    template_name = "polls/detail.html"
```

What happens behind the scenes:

1. It reads `pk` from the URL.
2. It runs `Question.objects.get(pk=pk)`.
3. It shows a 404 if the row does not exist.
4. It puts the object in the template as `question` (the lowercase model name) and also as `object`.

### URL requirements for generic views

```python
app_name = "polls"

urlpatterns = [
    path("", views.IndexView.as_view(), name="index"),
    path("<int:pk>/", views.DetailView.as_view(), name="detail"),
    path("<int:pk>/results/", views.ResultsView.as_view(), name="results"),
    path("<int:question_id>/vote/", views.vote, name="vote"),
]
```

- Use `.as_view()`.
- The placeholder must be named `pk`.
- `vote` stays a function view, so it keeps `question_id`.

### Other generic views

| View | Job |
|---|---|
| `ListView` | List of objects |
| `DetailView` | One object |
| `CreateView` | Form to create an object |
| `UpdateView` | Form to edit an object |
| `DeleteView` | Confirmation page and delete |
| `TemplateView` | Shows a static template |
| `RedirectView` | Redirects to a URL |

Small examples:

```python
from django.urls import reverse_lazy
from django.views import generic

class StudentCreateView(generic.CreateView):
    model = Student
    fields = ["first_name", "last_name", "email", "marks"]
    template_name = "students/add.html"
    success_url = reverse_lazy("students:index")


class AboutView(generic.TemplateView):
    template_name = "about.html"
```

`reverse_lazy` is used in class attributes because the URLs are not loaded yet when the class is defined.

### Behind the scenes of a class-based view

`.as_view()` turns the class into a function. On each request Django creates an object of the class and calls a method named after the HTTP method (`get()` for GET, `post()` for POST). `DetailView.get()` roughly does:

```python
def get(self, request, *args, **kwargs):
    self.object = self.get_object()
    context = self.get_context_data(object=self.object)
    return self.render_to_response(context)
```

You can read the real code in `site-packages/django/views/generic/` inside your virtual environment.

## 9. Passing the context

The context is a dictionary of data sent to the template.

```python
def about(request):
    context = {
        "name": "Pawan",
        "skills": ["Java", "Python"],
        "is_learning": True,
    }
    return render(request, "about.html", context)
```

```django-html
<h1>{{ name }}</h1>
{% for skill in skills %}<li>{{ skill }}</li>{% endfor %}
```

Rules:

- The dictionary **keys** are the template variable names.
- A wrong key name gives no error. The template shows an empty value.
- To add more data to a class-based view, override `get_context_data`:

```python
class IndexView(generic.ListView):
    ...
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["total"] = Question.objects.count()
        return context
```

## 10. Function view vs class-based view

| Situation | Use |
|---|---|
| Normal list, detail, create, update, delete pages | Class-based view |
| Custom logic such as voting or special form handling | Function view |
| You are still learning the flow | Start with function views, move to class-based later |

Both are correct. Neither is "better" in every case.

## 11. Common mistakes

| Mistake | Error or result | Fix |
|---|---|---|
| View returns nothing | `ValueError: The view ... didn't return an HttpResponse object` | Add `return` |
| Forgot `request` as the first parameter | `TypeError: ... takes 0 positional arguments but 1 was given` | Add `request` |
| Wrong template path | `TemplateDoesNotExist` | Use `app/templates/app/file.html` and `render(request, "app/file.html")` |
| Context key does not match the template variable | The page shows a blank value, no error | Use the exact same name |
| Used `request.POST["x"]` for an optional field | `MultiValueDictKeyError` | Use `request.POST.get("x")` |
| Rendered a page after a successful POST | Refresh submits the form twice | Use `redirect()` |
| Returned a queryset in `JsonResponse` | `TypeError: Object of type QuerySet is not JSON serializable` | Use `list(queryset.values(...))` with `safe=False` |
| Forgot `.as_view()` | Error about the missing `request` argument | `views.IndexView.as_view()` |
| Generic view placeholder not named `pk` | `AttributeError: ... must be called with either an object pk or a slug` | Use `<int:pk>` |
| `{% csrf_token %}` missing in a POST form | 403 Forbidden | Add it inside the form |

## 12. Quick summary

- A view takes `request` and returns a response.
- `render` shows a template, `redirect` moves the browser, `JsonResponse` returns JSON, `get_object_or_404` fetches or gives a 404.
- Use `request.GET` and `request.POST` with `.get()` for optional values.
- After a successful `POST`, always redirect.
- Class-based views (`ListView`, `DetailView`, `CreateView` and others) handle common pages with less code. Use `.as_view()` in `urls.py`, and name the placeholder `pk`.
- The context dictionary carries data from the view to the template.
