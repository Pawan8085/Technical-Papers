# Django Model Relationships

## 1. The three relationship types

Tables in a database are linked to each other. Django has one field type for each kind of link.

| Relationship | Field | Meaning | Example |
|---|---|---|---|
| One-to-many | `ForeignKey` | Many rows of A belong to one row of B | Many choices belong to one question |
| One-to-one | `OneToOneField` | One row of A belongs to exactly one row of B | One profile per user |
| Many-to-many | `ManyToManyField` | Many rows of A relate to many rows of B | Students and courses |

The relationship field is written **on one side only**. Django makes the other side available automatically.

## 2. ForeignKey (one-to-many)

A foreign key is placed on the **"many"** side.

```python
from django.db import models


class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField('date published')


class Choice(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)
```

- One `Question` has many `Choice` rows.
- Each `Choice` belongs to exactly one `Question`.
- The `Choice` table gets a column named `question_id` that holds the question's id.

### Rules

- The `ForeignKey` goes on the model that has **many** rows (`Choice`), not on the "one" side.
- `on_delete` is required in newer Django versions.
- The model it points to must be defined first in the file, or referenced as a string:

```python
question = models.ForeignKey('Question', on_delete=models.CASCADE)    # string reference
question = models.ForeignKey('polls.Question', on_delete=models.CASCADE)    # from another app
```

## 3. on_delete

`on_delete` decides what happens to the child rows when the parent row is deleted.

| Option | What happens | Example |
|---|---|---|
| `CASCADE` | Child rows are deleted too | Delete a question, its choices are deleted |
| `PROTECT` | Deleting the parent is blocked with an error | Cannot delete a category that still has products |
| `SET_NULL` | The foreign key is set to NULL (needs `null=True`) | Delete an author, posts stay with no author |
| `SET_DEFAULT` | The foreign key is set to its default value | Posts move to a default category |
| `SET(value)` | The foreign key is set to the given value or function result | Posts move to a "deleted user" |
| `DO_NOTHING` | Nothing is done, which can break database integrity | Rarely used |

```python
author = models.ForeignKey(
    User,
    on_delete=models.SET_NULL,
    null=True,
    blank=True,
)
```

Choosing the option:

| Question | Choose |
|---|---|
| Child makes no sense without the parent | `CASCADE` |
| Parent must never be deleted while children exist | `PROTECT` |
| Child should survive the parent | `SET_NULL` with `null=True` |

## 4. Reverse access (the other side)

Django lets you go from the "one" side to its related rows. The default name is the model name in lowercase plus `_set`.

```python
q = Question.objects.get(pk=1)

q.choice_set.all()                    # all choices of this question
q.choice_set.count()                  # how many
q.choice_set.filter(votes__gt=5)      # filtered
q.choice_set.create(choice_text="Not much", votes=0)    # create and link in one step
```

And from the "many" side to the "one" side, use the field name:

```python
c = Choice.objects.get(pk=1)
c.question                 # the Question object
c.question.question_text   # a field of that question
c.question_id              # just the id (no extra query)
```

In templates:

```django-html
{% for choice in question.choice_set.all %}
    {{ choice.choice_text }} - {{ choice.votes }}
{% endfor %}
```

`.all` has no parentheses in a template.

## 5. related_name

`related_name` replaces the default `choice_set` with a name of your choice.

```python
class Choice(models.Model):
    question = models.ForeignKey(
        Question,
        on_delete=models.CASCADE,
        related_name='choices',
    )
```

```python
q.choices.all()        # instead of q.choice_set.all()
```

Use it when:

- You want a more readable name (`q.choices` is nicer than `q.choice_set`).
- A model has **two** foreign keys to the same model. Without `related_name`, the reverse names clash:

```python
class Message(models.Model):
    sender = models.ForeignKey(User, on_delete=models.CASCADE, related_name='sent_messages')
    receiver = models.ForeignKey(User, on_delete=models.CASCADE, related_name='received_messages')
```

```python
user.sent_messages.all()
user.received_messages.all()
```

Related names are also used in lookups:

```python
Question.objects.filter(choices__votes__gt=10)       # with related_name='choices'
Question.objects.filter(choice__votes__gt=10)        # default (no related_name)
```

Note the default **query** name is `choice` (no `_set`), while the default **attribute** name is `choice_set`. With `related_name`, both use the same name.

## 6. OneToOneField

Use it when each row of A links to **exactly one** row of B, and the other way around.

```python
from django.contrib.auth.models import User
from django.db import models


class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    phone = models.CharField(max_length=15, blank=True)
```

```python
profile = user.profile        # reverse side: the single Profile object (lowercase model name)
user = profile.user
```

- It is like a `ForeignKey` with `unique=True`.
- The reverse side returns **one object**, not a set. There is no `profile_set`.
- If the user has no profile yet, `user.profile` raises `Profile.DoesNotExist`.

Typical uses: extending the built-in `User` with extra data, or splitting a big table into two.

## 7. ManyToManyField

Use it when many rows of A relate to many rows of B.

```python
class Course(models.Model):
    title = models.CharField(max_length=100)


class Student(models.Model):
    name = models.CharField(max_length=100)
    courses = models.ManyToManyField(Course, related_name='students')
```

Django automatically creates a hidden **join table** (here `app_student_courses`) with two columns: `student_id` and `course_id`. You do not write it.

The field can be placed on either model. Put it on the side where it makes more sense.

### Working with a many-to-many field

```python
s = Student.objects.get(pk=1)
c = Course.objects.get(pk=1)

s.courses.add(c)                 # link
s.courses.add(c1, c2, c3)        # link several
s.courses.remove(c)              # unlink
s.courses.set([c1, c2])          # replace all links with this list
s.courses.clear()                # remove all links
s.courses.all()                  # all courses of this student
s.courses.count()

c.students.all()                 # reverse: all students of this course (uses related_name)
```

Important points:

- The two objects must be **saved** before you link them.
- `add`, `remove`, `set` and `clear` change the database **immediately**. There is no need to call `save()`.
- You cannot pass the list directly in the constructor: `Student(courses=[...])` fails. Create the student first, then use `add` or `set`.

### Extra data on the link: the through model

If the relationship itself needs data (for example the grade a student got in a course), create your own join model:

```python
class Student(models.Model):
    name = models.CharField(max_length=100)
    courses = models.ManyToManyField('Course', through='Enrollment')


class Course(models.Model):
    title = models.CharField(max_length=100)


class Enrollment(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_on = models.DateField(auto_now_add=True)
    grade = models.CharField(max_length=2, blank=True)
```

```python
Enrollment.objects.create(student=s, course=c, grade="A")
```

With a custom `through` model, create the link by creating an `Enrollment` object. In older Django versions `add()` does not work for these fields. Newer versions allow `add(c, through_defaults={...})`.

## 8. Querying across relationships

Use a double underscore (`__`) to follow a relationship in a filter.

```python
# From the "many" side, filter by a field of the parent
Choice.objects.filter(question__question_text__startswith="What")
Choice.objects.filter(question__pub_date__year=2026)

# From the "one" side, filter by a field of the children
Question.objects.filter(choice__votes__gt=10).distinct()

# Many-to-many
Student.objects.filter(courses__title="Python")
Course.objects.filter(students__name="Asha")
```

- Use `.distinct()` when a filter through a "many" relationship could return the same parent more than once.
- Use the field name (or `related_name`) on the "many" side, and the lowercase model name (or `related_name`) on the reverse side.

## 9. Reducing queries: select_related and prefetch_related

Each time you read a related object, Django may run another query. In a loop, this becomes slow (the "N+1 problem").

```python
choices = Choice.objects.all()
for c in choices:
    print(c.question.question_text)     # one extra query per choice
```

Fix it with:

| Method | Use for | How |
|---|---|---|
| `select_related('field')` | `ForeignKey` and `OneToOneField` | One SQL **JOIN**, one query |
| `prefetch_related('field')` | `ManyToManyField` and reverse `ForeignKey` | A second query, joined in Python |

```python
choices = Choice.objects.select_related('question')
for c in choices:
    print(c.question.question_text)     # no extra queries

questions = Question.objects.prefetch_related('choice_set')
for q in questions:
    for c in q.choice_set.all():        # no extra queries
        print(c.choice_text)
```

## 10. Self-referencing and cross-app relations

### A model pointing to itself

```python
class Category(models.Model):
    name = models.CharField(max_length=50)
    parent = models.ForeignKey(
        'self',
        on_delete=models.CASCADE,
        null=True,
        blank=True,
        related_name='children',
    )
```

### A model from another app

```python
class Order(models.Model):
    customer = models.ForeignKey('customers.Customer', on_delete=models.PROTECT)
```

### The built-in User model

Do not import `User` directly in reusable code. Use the setting, so a custom user model also works:

```python
from django.conf import settings

class Post(models.Model):
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
```

## 11. The database tables

For the polls example:

```
polls_question                polls_choice
+----+---------------+        +----+-------------+-------+-------------+
| id | question_text |        | id | choice_text | votes | question_id |
+----+---------------+        +----+-------------+-------+-------------+
| 1  | What's new?   |  <---  | 1  | Not much    | 0     | 1           |
|    |               |  <---  | 2  | The sky     | 0     | 1           |
+----+---------------+        +----+-------------+-------+-------------+
```

`question_id` is the foreign key column. Many choices share the same `question_id`.

## 12. Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Put the `ForeignKey` on the wrong side | Reverse of what you wanted | Put it on the "many" side |
| Missing `on_delete` | `TypeError: ForeignKey.__init__() missing ... 'on_delete'` | Add `on_delete=models.CASCADE` (or another option) |
| `SET_NULL` without `null=True` | Error when checking the model | Add `null=True` |
| Used `choices_set` or wrong reverse name | `AttributeError` | Default is `<modelname>_set`, lowercase, singular: `choice_set` |
| Two foreign keys to the same model without `related_name` | Reverse accessor clash error | Add a different `related_name` to each |
| Linked unsaved objects in a many-to-many | `ValueError` | Save both objects first |
| `Student(courses=[...])` | `TypeError` | Create the object, then `s.courses.add(...)` |
| Called `save()` after `add()` expecting it to be needed | Not needed, harmless | Many-to-many changes are immediate |
| Forgot `.distinct()` when filtering through a "many" side | Duplicate rows | Add `.distinct()` |
| Looping and reading related objects with no prefetching | Hundreds of queries | Use `select_related` or `prefetch_related` |
| Accessed a missing one-to-one (`user.profile`) | `RelatedObjectDoesNotExist` | Create the profile first or use `try/except` |
| Used `.all()` with parentheses in a template | `TemplateSyntaxError` | Write `question.choice_set.all` |
| Referenced a model defined later in the file | `NameError` | Use a string: `'Question'` |

## 13. Quick summary

- `ForeignKey` = one-to-many. Put it on the "many" side. The column is named `<field>_id`.
- `on_delete` is required. `CASCADE` deletes children, `PROTECT` blocks, `SET_NULL` keeps children with a NULL.
- Reverse access: `parent.child_set.all()`. `related_name` changes `child_set` to a name you choose, and is required when two foreign keys point to the same model.
- `OneToOneField` links exactly one row to one row. The reverse side returns a single object.
- `ManyToManyField` creates a hidden join table. Use `add`, `remove`, `set`, `clear`. Use a `through` model when the link needs extra data.
- Follow relationships in queries with double underscores: `question__pub_date__year`.
- Use `select_related` for foreign keys and `prefetch_related` for many-to-many and reverse relations, to avoid many small queries.
