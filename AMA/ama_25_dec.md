
# Django and Web Development Questions

## 1. List a few field lookups in Django ORM

Field lookups are used in Django ORM to filter database records based on specific conditions. They are commonly used with `filter()`, `exclude()`, and `get()`.

Some commonly used field lookups are:

- `exact`: Matches an exact value.
- `iexact`: Matches an exact value without considering case.
- `contains`: Checks whether a field contains a given value.
- `icontains`: Checks whether a field contains a value without considering case.
- `startswith`: Checks whether a field starts with a given value.
- `endswith`: Checks whether a field ends with a given value.
- `gt`: Greater than.
- `gte`: Greater than or equal to.
- `lt`: Less than.
- `lte`: Less than or equal to.
- `in`: Checks whether a value is in a given list.
- `isnull`: Checks whether a field is NULL.

**Example:**

```python
# Get users whose age is greater than 18
User.objects.filter(age__gt=18)

# Get users whose name contains "john", ignoring case
User.objects.filter(name__icontains="john")

# Get users whose age is 18, 20, or 25
User.objects.filter(age__in=[18, 20, 25])
```

The double underscore (`__`) separates the field name from the lookup.

## 2. What is the use of `tests.py` in Django?

`tests.py` is commonly used to write automated tests for a Django application.

Tests help verify that different parts of an application work as expected and help catch bugs when code changes.

For example, we can test:

- Models and their methods.
- Views and URL responses.
- Forms and validation.
- API endpoints.
- Authentication and permissions.

**Example:**

```python
from django.test import TestCase
from django.urls import reverse

class HomePageTest(TestCase):

    def test_home_page_status_code(self):
        response = self.client.get(reverse("home"))

        self.assertEqual(response.status_code, 200)
```

Run tests using:

```bash
python manage.py test
```

Django discovers tests in test files and runs them. Tests can also be organized into a `tests/` package instead of keeping everything in one `tests.py` file.

## 3. What is the use of `gh`?

`gh` is the official GitHub CLI (Command Line Interface). It allows developers to interact with GitHub directly from the terminal without needing to perform every action through the browser.

Common uses include:

- Creating and cloning GitHub repositories.
- Creating and managing pull requests.
- Viewing and managing issues.
- Reviewing pull requests.
- Managing GitHub Actions workflows.
- Checking repository information.

**Examples:**

```bash
# Check GitHub CLI version
gh --version

# Log in to GitHub
gh auth login

# Clone a repository
gh repo clone owner/repository

# Create a pull request
gh pr create

# List issues
gh issue list
```

Note: `git` and `gh` are different tools. Git manages version control locally and with Git remotes, while `gh` provides commands for interacting with GitHub features.

## 4. What is a web application?

A web application is software that users access through a web browser over a network.

Examples include online shopping websites, email services, banking applications, and project-management tools.

A typical web application has:

- **Frontend:** The user interface that runs in the browser.
- **Backend:** The server-side logic that processes requests.
- **Database:** Stores application data when required.

Users interact with the frontend, which communicates with the backend through HTTP requests or APIs.

## 5. What is a REST API?

REST stands for Representational State Transfer. It is an architectural style used to design APIs that allow clients and servers to communicate, commonly over HTTP.

A REST API organizes data as resources and uses HTTP methods to perform operations on those resources.

**Example:**

```text
GET    /users       - Retrieve all users
GET    /users/10    - Retrieve a particular user
POST   /users       - Create a user
PUT    /users/10    - Replace a user
PATCH  /users/10    - Partially update a user
DELETE /users/10    - Delete a user
```

REST APIs commonly use JSON to exchange data. A RESTful API is generally stateless, meaning each request contains the information needed by the server to process it.

## 6. What is event capturing in JavaScript?

Event capturing is a phase of DOM event propagation in which an event travels from the outermost ancestor (usually `document`) down towards the target element.

JavaScript event propagation has three main stages:

1. **Capturing phase:** The event travels from the document towards the target.
2. **Target phase:** The event reaches the target element.
3. **Bubbling phase:** The event travels back up through the ancestors.

By default, `addEventListener()` listens during the bubbling phase. To listen during capturing, pass `true` as the third argument or use the `capture` option.

**Example:**

```javascript
const parent = document.querySelector("#parent");
const child = document.querySelector("#child");

parent.addEventListener("click", () => {
    console.log("Parent capturing");
}, true);

child.addEventListener("click", () => {
    console.log("Child clicked");
});
```

When the child is clicked, the parent capturing listener runs before the event reaches the child.

## 7. What is the difference between HTTP and HTTPS?

HTTP stands for Hypertext Transfer Protocol, while HTTPS stands for Hypertext Transfer Protocol Secure.

Both protocols are used for communication between clients and servers, but HTTPS protects the communication using TLS encryption.

| HTTP | HTTPS |
|---|---|
| Data is sent without TLS encryption. | Data is protected using TLS encryption. |
| URL starts with `http://`. | URL starts with `https://`. |
| Does not provide TLS-based protection against reading or modifying data in transit. | Provides encryption and helps protect data integrity and server authentication. |
| Commonly uses port 80 by default. | Commonly uses port 443 by default. |

HTTPS is recommended for websites, especially when handling login credentials, personal information, or payment details.

## 8. What is the default database used in Django?

Django uses **SQLite** as its default database configuration when a project is created.

SQLite is a lightweight, file-based relational database. It does not require a separate database server to be installed or run.

Django also supports other databases, including:

- PostgreSQL
- MySQL
- Oracle

The database configuration is defined in the `DATABASES` setting in `settings.py`.

**Example of the default SQLite configuration:**

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

## 9. What is middleware in Django?

Middleware is a component in Django that processes requests and responses globally.

It works between the web server and the Django view.

When a request comes in, it passes through middleware before reaching the view. The response then passes back through middleware before being returned to the client.

Common uses of middleware include:

- Authentication.
- Session management.
- Security checks.
- CSRF protection.
- Logging requests and responses.

Django provides built-in middleware, such as `SecurityMiddleware`, `SessionMiddleware`, and `AuthenticationMiddleware`.

Middleware is configured in the `MIDDLEWARE` list in `settings.py`.

## 10. What is the use of CSRF in Django?

CSRF stands for Cross-Site Request Forgery. It is a type of attack in which an attacker tricks a user's browser into sending an unwanted request to a website where the user is already authenticated.

Django provides CSRF protection to help prevent these attacks.

For example, when submitting a POST form in a Django template, we include the `{% csrf_token %}` template tag:

```html
<form method="POST">
    {% csrf_token %}

    <input type="text" name="username">

    <button type="submit">Submit</button>
</form>
```

Django checks the CSRF token when processing protected requests. If the token is missing or invalid, Django rejects the request.

CSRF protection is especially important for requests that change data, such as POST, PUT, PATCH, and DELETE.

## 11. What is the difference between `ListView` and `DetailView` in Django?

Both `ListView` and `DetailView` are built-in generic class-based views in Django.

| ListView | DetailView |
|---|---|
| Displays a list of objects. | Displays details of a single object. |
| Commonly used for listing records. | Commonly used for viewing one record. |
| Uses `object_list` as the default context variable. | Uses `object` as the default context variable. |
| Usually uses a queryset. | Usually retrieves one object using a primary key or slug. |

**Example:**

```python
from django.views.generic import ListView, DetailView
from .models import Book

class BookListView(ListView):
    model = Book
    template_name = "books/book_list.html"


class BookDetailView(DetailView):
    model = Book
    template_name = "books/book_detail.html"
```

- `BookListView` displays multiple books.
- `BookDetailView` displays information about one selected book.

## 12. Which template tag is used to load static files in Django?

Django provides the `{% load static %}` template tag to load the static template library.

After loading it, we can use `{% static %}` to generate URLs for static files such as CSS, JavaScript, and images.

**Example:**

```html
{% load static %}

<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    <img src="{% static 'images/logo.png' %}" alt="Logo">
</body>
</html>
```

Here:

- `{% load static %}` loads Django's static template tags.
- `{% static 'css/style.css' %}` generates the URL for the CSS file.

## 13. What is the difference between a static website and a dynamic website?

A static website generally serves pre-written files, while a dynamic website can generate or change content based on user input, data, or application logic.

| Static Website | Dynamic Website |
|---|---|
| Usually serves fixed HTML, CSS, and JavaScript files. | Can generate content based on requests or data. |
| Content changes when files are manually updated or redeployed. | Content can change based on users, database records, or other conditions. |
| Often does not require a backend or database. | Often uses a backend and database. |
| Generally simpler to host and maintain. | Usually requires more application logic and infrastructure. |
| Example: A simple portfolio page. | Example: An online shopping application. |

A static website can still use JavaScript to provide interactive features. The main distinction is whether the website's content is generated or updated dynamically, often using server-side logic or data.
