# Django Models and Fields

## 1. What a model is

A model is a Python class that describes a **database table**. Each attribute is a **column**. Each object of the class is a **row**.

```python
from django.db import models


class Student(models.Model):
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)
    email = models.EmailField(unique=True)
    marks = models.IntegerField(default=0)
```

| Python | Database |
|---|---|
| `class Student` | Table `students_student` |
| `first_name = CharField(...)` | Column `first_name` |
| `Student(first_name="Asha", ...)` | One row |

Rules:

- Every model inherits from `models.Model`.
- Models live in `models.py` of the app, and the app must be in `INSTALLED_APPS`.
- The table name is `<appname>_<modelname>` in lowercase, for example `polls_question`.
- Django adds an automatic primary key column named `id` (an auto-increment integer). You do not write it.
- After any model change, run `makemigrations` and `migrate`.

## 2. Common field types

| Field | Stores | Example |
|---|---|---|
| `CharField(max_length=N)` | Short text. `max_length` is required. | name, title |
| `TextField()` | Long text, no length limit | description, blog body |
| `IntegerField()` | Whole number | marks, age |
| `PositiveIntegerField()` | Whole number, zero or more | votes, quantity |
| `BigIntegerField()` | Very large whole number | population |
| `FloatField()` | Decimal number (approximate) | rating, height |
| `DecimalField(max_digits, decimal_places)` | Exact decimal number | price, money |
| `BooleanField()` | `True` or `False` | is_active, is_published |
| `DateField()` | Date only | date of birth |
| `TimeField()` | Time only | opening time |
| `DateTimeField()` | Date and time | pub_date, created_at |
| `EmailField()` | Text checked as an email | email |
| `URLField()` | Text checked as a URL | website |
| `SlugField()` | Letters, numbers, hyphens, underscores | URL part like `my-first-post` |
| `UUIDField()` | A UUID | public id |
| `FileField()` | An uploaded file | resume.pdf |
| `ImageField()` | An uploaded image (needs the Pillow package) | profile photo |
| `JSONField()` | JSON data | settings, extra details |

Examples with arguments:

```python
price = models.DecimalField(max_digits=8, decimal_places=2)   # up to 999999.99
pub_date = models.DateTimeField('date published')             # readable name
```

Use `DecimalField` for money. `FloatField` can give small rounding errors.

## 3. Field options

Options go inside the field's parentheses and work on almost every field type.

| Option | Meaning | Default |
|---|---|---|
| `null=True` | The **database column** may hold NULL | `False` |
| `blank=True` | The **form** may be left empty (validation allows it) | `False` |
| `default=value` | Value used when none is given | none |
| `unique=True` | No two rows may have the same value | `False` |
| `choices=[...]` | Limits the value to a fixed list | none |
| `db_index=True` | Adds an index to make searches faster | `False` |
| `verbose_name="..."` | Human-readable name for forms and admin | field name |
| `help_text="..."` | Hint shown under the field in forms | none |
| `editable=False` | Field does not appear in forms and admin | `True` |
| `validators=[...]` | Extra validation rules | none |
| `primary_key=True` | Use this field as the primary key instead of `id` | `False` |

### null vs blank

This is the most common confusion.

| Option | Affects | Question it answers |
|---|---|---|
| `null=True` | The database | May the column contain NULL? |
| `blank=True` | Validation (forms, admin) | May the user leave it empty? |

```python
middle_name = models.CharField(max_length=50, blank=True)               # text fields
birth_date = models.DateField(null=True, blank=True)                    # non-text fields
```

Rules of thumb:

- For text fields (`CharField`, `TextField`), use `blank=True` only. An empty value is stored as an empty string `''`, and you avoid having two kinds of "empty" (NULL and `''`).
- For dates, numbers and foreign keys, use **both** `null=True, blank=True` when the field is optional.

### default

```python
votes = models.IntegerField(default=0)
is_active = models.BooleanField(default=True)
```

For values that must be calculated at save time, pass a **function without calling it**:

```python
from django.utils import timezone

created = models.DateTimeField(default=timezone.now)     # correct
created = models.DateTimeField(default=timezone.now())   # wrong, fixed at server start
```

### choices

```python
class Student(models.Model):
    STATUS_CHOICES = [
        ('A', 'Active'),
        ('G', 'Graduated'),
        ('D', 'Dropped'),
    ]
    status = models.CharField(max_length=1, choices=STATUS_CHOICES, default='A')
```

- The first value (`'A'`) is stored in the database.
- The second value (`'Active'`) is shown to users.
- Get the readable text with `student.get_status_display()`.

A cleaner modern style uses `TextChoices`:

```python
class Student(models.Model):
    class Status(models.TextChoices):
        ACTIVE = 'A', 'Active'
        GRADUATED = 'G', 'Graduated'
        DROPPED = 'D', 'Dropped'

    status = models.CharField(max_length=1, choices=Status.choices, default=Status.ACTIVE)
```

```python
student.status == Student.Status.ACTIVE
```

### unique

```python
email = models.EmailField(unique=True)
```

Saving a second row with the same email raises an `IntegrityError`. A `ModelForm` checks this earlier and shows a friendly message.

### verbose_name

The first positional argument is the readable name for most fields:

```python
pub_date = models.DateTimeField('date published')
```

For relationship fields (`ForeignKey` and others), use `verbose_name=` as a keyword argument instead.

## 4. Automatic date fields

```python
created_at = models.DateTimeField(auto_now_add=True)
updated_at = models.DateTimeField(auto_now=True)
```

| Option | Behavior |
|---|---|
| `auto_now_add=True` | Set **once**, when the row is first created |
| `auto_now=True` | Set to the current time **every time** the row is saved |

Both make the field non-editable in forms and admin.

## 5. Validators

Validators are rules that check a value.

```python
from django.core.validators import MaxValueValidator, MinValueValidator

marks = models.IntegerField(
    default=0,
    validators=[MinValueValidator(0), MaxValueValidator(100)],
)
```

Other built-in validators: `MinLengthValidator`, `MaxLengthValidator`, `RegexValidator`, `EmailValidator`.

**Important:** validators do **not** run on `save()`. They run when:

- a `ModelForm` or the admin validates the data, or
- you call `full_clean()` yourself.

```python
student = Student(first_name="A", last_name="B", email="a@b.com", marks=500)
student.save()           # works, no error
student.full_clean()     # raises ValidationError for marks
```

Because of this, always validate through a form, or call `full_clean()` before `save()` when you create rows in code.

### Custom validator

```python
from django.core.exceptions import ValidationError

def validate_even(value):
    if value % 2 != 0:
        raise ValidationError(f"{value} is not an even number")

number = models.IntegerField(validators=[validate_even])
```

## 6. The __str__ method

```python
class Student(models.Model):
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)

    def __str__(self):
        return f"{self.first_name} {self.last_name}"
```

`__str__` decides how an object appears in the shell, the admin and `{{ student }}` in templates. Without it you get `Student object (1)`, which is not helpful.

## 7. Model methods and properties

Models can hold logic about a single row.

```python
class Student(models.Model):
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)
    marks = models.IntegerField(default=0)

    @property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"

    def get_grade(self):
        if self.marks >= 90:
            return "A"
        elif self.marks >= 75:
            return "B"
        elif self.marks >= 50:
            return "C"
        return "F"
```

| | `@property` | Normal method |
|---|---|---|
| Called as | `student.full_name` (no parentheses) | `student.get_grade()` |
| Best for | Simple derived values | Logic or values that take arguments |
| In templates | `{{ student.full_name }}` | `{{ student.get_grade }}` (still no parentheses) |

Methods and properties are **not** database columns. Adding them needs no migration.

### get_absolute_url

A common method that returns the URL of one object:

```python
from django.urls import reverse

class Student(models.Model):
    ...
    def get_absolute_url(self):
        return reverse("students:detail", args=[self.id])
```

Then a template can write `<a href="{{ student.get_absolute_url }}">`. Generic views such as `CreateView` also use it to redirect after saving.

## 8. The Meta class

`Meta` holds options about the model as a whole.

```python
class Student(models.Model):
    first_name = models.CharField(max_length=50)
    ...

    class Meta:
        ordering = ['first_name']
        verbose_name = 'student'
        verbose_name_plural = 'students'
        db_table = 'student_records'
        unique_together = [['first_name', 'last_name']]
        indexes = [models.Index(fields=['email'])]
```

| Option | Meaning |
|---|---|
| `ordering` | Default sort order for queries. Use `'-field'` for descending. |
| `verbose_name` | Readable singular name (used in admin) |
| `verbose_name_plural` | Readable plural name. Fixes the admin's "Categorys" mistake. |
| `db_table` | Custom table name instead of `app_model` |
| `unique_together` | A combination of fields must be unique |
| `indexes` | Extra database indexes |
| `constraints` | Database rules such as `CheckConstraint` and `UniqueConstraint` |

Changing `Meta` options like `ordering` does not alter the table, but Django may still create a migration for it. Run `makemigrations` anyway.

## 9. Primary keys

Django adds `id` automatically:

```python
id = models.BigAutoField(primary_key=True)    # (added for you, you do not write this)
```

To use your own primary key:

```python
class Country(models.Model):
    code = models.CharField(max_length=3, primary_key=True)
```

Use `pk` in queries as a shortcut for "whatever the primary key field is":

```python
Student.objects.get(pk=1)
```

The type of the automatic `id` is set by `DEFAULT_AUTO_FIELD` in `settings.py` (usually `BigAutoField`).

## 10. Creating and saving objects

### In the shell or code

```python
from students.models import Student

# Way 1: create, then save
s = Student(first_name="Asha", last_name="Rao", email="asha@example.com", marks=88)
s.save()

# Way 2: create and save in one step
s = Student.objects.create(first_name="Ravi", last_name="Kumar", email="ravi@example.com")
```

### Updating

```python
s = Student.objects.get(pk=1)
s.marks = 95
s.save()
```

### Deleting

```python
s.delete()
```

### After save

`s.id` and `s.pk` hold the new primary key. `auto_now_add` and `auto_now` fields are filled in.

## 11. From model to database: the migration flow

Whenever you add, remove or change a field:

```bash
python manage.py makemigrations     # writes the change script
python manage.py migrate            # runs it on the database
```

Adding a **required** field to a model that already has rows needs a default:

```python
phone = models.CharField(max_length=15, default='')
```

or make it optional with `blank=True` (text) or `null=True, blank=True` (others). Otherwise `makemigrations` asks you for a one-off default.

## 12. Full example

```python
import datetime

from django.core.validators import MaxValueValidator, MinValueValidator
from django.db import models
from django.urls import reverse
from django.utils import timezone


class Student(models.Model):
    class Status(models.TextChoices):
        ACTIVE = 'A', 'Active'
        GRADUATED = 'G', 'Graduated'

    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)
    email = models.EmailField(unique=True)
    phone = models.CharField(max_length=15, blank=True)
    birth_date = models.DateField(null=True, blank=True)
    marks = models.IntegerField(
        default=0,
        validators=[MinValueValidator(0), MaxValueValidator(100)],
    )
    status = models.CharField(max_length=1, choices=Status.choices, default=Status.ACTIVE)
    enrolled_on = models.DateField(auto_now_add=True)

    class Meta:
        ordering = ['first_name']

    def __str__(self):
        return self.full_name

    @property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"

    def get_grade(self):
        if self.marks >= 90:
            return "A"
        elif self.marks >= 75:
            return "B"
        elif self.marks >= 50:
            return "C"
        return "F"

    def is_new_student(self):
        today = timezone.localdate()
        return today - datetime.timedelta(days=7) <= self.enrolled_on <= today

    def get_absolute_url(self):
        return reverse("students:detail", args=[self.id])
```

## 13. Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Forgot `max_length` on `CharField` | Error when running checks or migrations | Add `max_length=...` |
| Used `blank=True` only on a date or number field | Database error when saving an empty value | Add `null=True` too |
| Used `null=True` on a text field | Two kinds of empty (NULL and `''`) | Use `blank=True` only |
| Changed the model but did not migrate | `OperationalError: no such column` or `no such table` | `makemigrations`, then `migrate` |
| Ran `migrate` without `makemigrations` | Table not created | Run `makemigrations <app>` first |
| App missing from `INSTALLED_APPS` | `makemigrations` says "No changes detected" | Add the app |
| Added a required field to a table with data | `makemigrations` asks for a default | Provide a default or make the field optional |
| `default=timezone.now()` (with parentheses) | Every row gets the server start time | Write `default=timezone.now` |
| Expected validators to run on `save()` | Invalid data gets saved | Use a form or call `full_clean()` |
| Used `FloatField` for money | Rounding errors | Use `DecimalField` |
| No `__str__` | Objects show as `Student object (1)` | Add `__str__` |
| Called a model method with parentheses in a template | `TemplateSyntaxError` | Write `{{ student.get_grade }}` |
| Duplicate unique value | `IntegrityError: UNIQUE constraint failed` | Check before saving, or use a form |

## 14. Quick summary

- A model class is a table, a field is a column, an object is a row. `id` is added automatically.
- Pick the field type that fits the data: `CharField`, `TextField`, `IntegerField`, `DecimalField`, `BooleanField`, `DateField`, `DateTimeField`, `EmailField` and more.
- `null` is about the database, `blank` is about validation. For text fields use `blank=True` only.
- Use `default`, `unique`, `choices` and `validators` to enforce rules. Validators run in forms and `full_clean()`, not on `save()`.
- Add `__str__` to every model. Put row-level logic in methods and properties.
- `Meta` sets ordering, names and constraints for the whole model.
- After every model change: `makemigrations`, then `migrate`.
