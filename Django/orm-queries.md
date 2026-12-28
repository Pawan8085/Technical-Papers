# Django ORM Queries

## 1. What the ORM is

The ORM (Object-Relational Mapper) lets you read and write the database using **Python code instead of SQL**.

```python
Student.objects.filter(marks__gte=75)
```

becomes

```sql
SELECT * FROM students_student WHERE marks >= 75;
```

Every model has a manager named **`objects`**. All queries start from it.

## 2. Models used in the examples

```python
class Course(models.Model):
    title = models.CharField(max_length=100)


class Student(models.Model):
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)
    email = models.EmailField(unique=True)
    marks = models.IntegerField(default=0)
    city = models.CharField(max_length=50, blank=True)
    enrolled_on = models.DateField(auto_now_add=True)
    courses = models.ManyToManyField(Course, related_name='students')


class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField()


class Choice(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)
```

Run the examples in the shell:

```bash
python manage.py shell
```

```python
>>> from students.models import Student, Course
>>> from polls.models import Question, Choice
```

## 3. QuerySet basics

A query like `Student.objects.filter(...)` returns a **QuerySet**: a lazy list of rows.

- **Lazy:** the database is **not** touched until you use the result (loop over it, print it, slice with a step, call `len()` or `list()`).
- **Chainable:** you can add more filters before the query runs.
- **Cached:** once evaluated, the results are kept, so reusing the same QuerySet does not query again.

```python
qs = Student.objects.filter(marks__gte=50)      # no query yet
qs = qs.order_by('first_name')                  # still no query
for s in qs:                                    # query runs here
    print(s.first_name)
```

Check the SQL Django will run:

```python
print(qs.query)
```

## 4. Create, update, delete

### Create

```python
# Way 1
s = Student(first_name="Asha", last_name="Rao", email="asha@example.com", marks=88)
s.save()

# Way 2: create and save in one step
s = Student.objects.create(first_name="Ravi", last_name="Kumar", email="ravi@example.com")

# Way 3: create many rows in one query
Student.objects.bulk_create([
    Student(first_name="A", last_name="One", email="a1@example.com"),
    Student(first_name="B", last_name="Two", email="b2@example.com"),
])

# Create only if it does not exist
s, created = Student.objects.get_or_create(
    email="asha@example.com",
    defaults={"first_name": "Asha", "last_name": "Rao"},
)
```

`get_or_create` returns a tuple: the object and `True` if it was created or `False` if it already existed.

### Update

```python
# One object
s = Student.objects.get(pk=1)
s.marks = 95
s.save()

# Many rows in one query
Student.objects.filter(city="Pune").update(city="Pune City")

# Only some fields
s.save(update_fields=['marks'])

# Create or update
s, created = Student.objects.update_or_create(
    email="asha@example.com",
    defaults={"marks": 90},
)
```

`update()` runs directly in the database. It does **not** call `save()` and does not run `auto_now` updates.

### Delete

```python
s.delete()                                      # one object
Student.objects.filter(marks__lt=35).delete()   # many rows
Student.objects.all().delete()                  # everything, be careful
```

`delete()` on a queryset returns a tuple with the number of rows deleted. Related rows follow the `on_delete` rule.

## 5. Reading data

### all

```python
Student.objects.all()          # every row
```

### get (exactly one row)

```python
Student.objects.get(pk=1)
Student.objects.get(email="asha@example.com")
```

| Result | What happens |
|---|---|
| One row found | Returns the object |
| No row found | Raises `Student.DoesNotExist` |
| More than one row found | Raises `Student.MultipleObjectsReturned` |

```python
try:
    s = Student.objects.get(pk=99)
except Student.DoesNotExist:
    s = None
```

In views, use `get_object_or_404(Student, pk=99)`.

### filter and exclude

```python
Student.objects.filter(city="Pune")          # rows that match
Student.objects.exclude(city="Pune")         # rows that do NOT match
Student.objects.filter(city="Pune", marks__gte=75)    # AND (both must match)
```

`filter` and `exclude` always return a QuerySet, even if it is empty.

### first, last, exists, count

```python
Student.objects.first()                    # first row, or None
Student.objects.order_by('-marks').first() # top scorer
Student.objects.last()                     # last row, or None
Student.objects.filter(marks__gt=90).exists()   # True or False (fast)
Student.objects.count()                    # number of rows
Student.objects.filter(city="Pune").count()
```

Use `.exists()` to check for rows and `.count()` to count them. Do not use `len(queryset)` for that, because it loads all rows.

## 6. Field lookups

A lookup is written after a double underscore: `field__lookup=value`.

| Lookup | Meaning | SQL idea |
|---|---|---|
| `exact` (default) | Equal | `= value` |
| `iexact` | Equal, ignoring case | `ILIKE` |
| `contains` | Contains text | `LIKE '%x%'` |
| `icontains` | Contains text, ignoring case | |
| `startswith` / `istartswith` | Starts with | `LIKE 'x%'` |
| `endswith` / `iendswith` | Ends with | `LIKE '%x'` |
| `gt` / `gte` | Greater than / or equal | `>` `>=` |
| `lt` / `lte` | Less than / or equal | `<` `<=` |
| `in` | In a list | `IN (...)` |
| `range` | Between two values (inclusive) | `BETWEEN` |
| `isnull` | Is NULL or not | `IS NULL` |
| `year`, `month`, `day` | Parts of a date | |
| `date` | Date part of a datetime | |
| `regex` | Regular expression | |

```python
Student.objects.filter(first_name="Asha")                    # exact
Student.objects.filter(first_name__iexact="asha")
Student.objects.filter(first_name__icontains="sh")
Student.objects.filter(first_name__startswith="A")
Student.objects.filter(marks__gt=80)
Student.objects.filter(marks__gte=50, marks__lte=75)
Student.objects.filter(marks__range=(50, 75))
Student.objects.filter(city__in=["Pune", "Mumbai"])
Student.objects.filter(city__isnull=True)
Student.objects.filter(enrolled_on__year=2026)
Student.objects.filter(enrolled_on__month=12)
```

`__isnull` checks for NULL. An empty string (`''`) is not NULL, so check text fields with `city=""`.

## 7. Q objects: OR, NOT and complex conditions

By default, conditions inside `filter()` are joined with **AND**. For OR and NOT, use `Q`.

```python
from django.db.models import Q

Student.objects.filter(Q(city="Pune") | Q(city="Mumbai"))               # OR
Student.objects.filter(Q(marks__gte=75) & Q(city="Pune"))               # AND
Student.objects.filter(~Q(city="Pune"))                                 # NOT
Student.objects.filter(Q(city="Pune") | Q(marks__gte=90), enrolled_on__year=2026)
```

Rules:

- `|` is OR, `&` is AND, `~` is NOT.
- Normal keyword arguments, when mixed with `Q` objects, must come **after** the `Q` objects.
- Wrap each `Q` in parentheses when combining them with operators.

Search across several fields:

```python
term = "asha"
Student.objects.filter(
    Q(first_name__icontains=term) | Q(last_name__icontains=term) | Q(email__icontains=term)
)
```

## 8. Ordering and slicing

### order_by

```python
Student.objects.order_by('first_name')            # A to Z
Student.objects.order_by('-marks')                # highest first (minus = descending)
Student.objects.order_by('city', '-marks')        # city A to Z, then marks high to low
Student.objects.order_by('?')                     # random order (slow on large tables)
```

### Slicing (LIMIT and OFFSET)

```python
Student.objects.order_by('-marks')[:5]            # top 5 (LIMIT 5)
Student.objects.order_by('-marks')[5:10]          # rows 6 to 10 (OFFSET 5 LIMIT 5)
Student.objects.order_by('-marks')[0]             # the first one (IndexError if empty)
```

- Negative indexes (`[-1]`) are **not** allowed.
- Always combine slicing with `order_by`, or the order is not guaranteed.
- After slicing, you cannot call `filter()` on the result.

## 9. Getting specific columns

### values

Returns **dictionaries**.

```python
Student.objects.values('first_name', 'marks')
# <QuerySet [{'first_name': 'Asha', 'marks': 88}, {'first_name': 'Ravi', 'marks': 60}]>

list(Student.objects.values('id', 'first_name'))     # a plain list, ready for JsonResponse
```

### values_list

Returns **tuples**.

```python
Student.objects.values_list('first_name', 'marks')
# <QuerySet [('Asha', 88), ('Ravi', 60)]>

Student.objects.values_list('first_name', flat=True)   # one field: a flat list
# <QuerySet ['Asha', 'Ravi']>
```

### distinct

```python
Student.objects.values_list('city', flat=True).distinct()     # unique cities
```

### only and defer

Load only some fields as full model objects:

```python
Student.objects.only('first_name', 'last_name')
Student.objects.defer('email')          # load everything except email
```

## 10. Queries across relationships

Use a double underscore to follow a relationship.

```python
# Many side to the parent: choices of questions that start with "What"
Choice.objects.filter(question__question_text__startswith="What")
Choice.objects.filter(question__pub_date__year=2026)

# Parent to the children: questions that have a choice with more than 10 votes
Question.objects.filter(choice__votes__gt=10).distinct()

# Many-to-many
Student.objects.filter(courses__title="Python")
Course.objects.filter(students__city="Pune")
```

### Reverse access on one object

```python
q = Question.objects.get(pk=1)
q.choice_set.all()                       # all choices of the question
q.choice_set.filter(votes__gt=5)
q.choice_set.count()
q.choice_set.create(choice_text="New", votes=0)

c = Choice.objects.get(pk=1)
c.question.question_text                 # go from child to parent
```

### Many-to-many on one object

```python
s = Student.objects.get(pk=1)
s.courses.all()
s.courses.add(course)
s.courses.remove(course)
course.students.all()                    # uses related_name='students'
```

Use `.distinct()` when a filter through a "many" relationship might return the same parent twice.

## 11. Joins: select_related and prefetch_related

Reading a related object inside a loop causes **one extra query per row** (the N+1 problem).

```python
for c in Choice.objects.all():
    print(c.question.question_text)       # a new query for every choice
```

Fix it:

| Method | Use for | How it works |
|---|---|---|
| `select_related('field')` | `ForeignKey`, `OneToOneField` | One SQL **JOIN**, one query |
| `prefetch_related('field')` | `ManyToManyField`, reverse `ForeignKey` | A second query, combined in Python |

```python
# SQL JOIN
choices = Choice.objects.select_related('question')
for c in choices:
    print(c.question.question_text)       # no extra queries

# Reverse and many-to-many
questions = Question.objects.prefetch_related('choice_set')
students = Student.objects.prefetch_related('courses')

# Follow several levels
Choice.objects.select_related('question__author')
```

To count queries while learning:

```python
from django.db import connection, reset_queries
from django.conf import settings

settings.DEBUG = True
reset_queries()
# ... run your code ...
print(len(connection.queries))
```

## 12. Aggregation: Count, Sum, Avg, Min, Max

`aggregate()` calculates **one value** over the whole queryset and returns a dictionary.

```python
from django.db.models import Avg, Count, Max, Min, Sum

Student.objects.aggregate(Avg('marks'))
# {'marks__avg': 71.5}

Student.objects.aggregate(avg=Avg('marks'), top=Max('marks'), low=Min('marks'), total=Count('id'))
# {'avg': 71.5, 'top': 98, 'low': 35, 'total': 40}

Student.objects.filter(city="Pune").aggregate(Sum('marks'))
```

Pass a name (`avg=Avg('marks')`) to control the key in the result.

## 13. Group by: annotate

`annotate()` adds a calculated value **to every row** (or every group). Together with `values()`, it does a SQL **GROUP BY**.

### Add a count to each object

```python
questions = Question.objects.annotate(num_choices=Count('choice'))
for q in questions:
    print(q.question_text, q.num_choices)
```

### Group by a field

```python
# Students per city
Student.objects.values('city').annotate(total=Count('id'))
# [{'city': 'Pune', 'total': 12}, {'city': 'Mumbai', 'total': 8}]

# Average marks per city
Student.objects.values('city').annotate(avg_marks=Avg('marks'))

# Sorted: biggest cities first
Student.objects.values('city').annotate(total=Count('id')).order_by('-total')
```

The pattern is:

```
Model.objects.values('group_field').annotate(name=Aggregate('field'))
```

- `values('city')` chooses what to **group by**.
- `annotate(...)` calculates a value **per group**.
- The SQL is `SELECT city, COUNT(id) FROM ... GROUP BY city`.

### Group by across a relationship

```python
# Total votes per question
Choice.objects.values('question__question_text').annotate(total_votes=Sum('votes'))

# Number of students per course
Course.objects.annotate(student_count=Count('students'))
```

### Filter on the calculated value (HAVING)

Filter **after** `annotate` to filter on the aggregate:

```python
# Cities with more than 5 students
Student.objects.values('city').annotate(total=Count('id')).filter(total__gt=5)
```

### Order matters: filter before or after annotate

```python
# WHERE first, then group (count only students with marks >= 50)
Student.objects.filter(marks__gte=50).values('city').annotate(total=Count('id'))

# group first, then HAVING
Student.objects.values('city').annotate(total=Count('id')).filter(total__gt=5)
```

### Conditional counts

```python
from django.db.models import Count, Q

Student.objects.values('city').annotate(
    total=Count('id'),
    passed=Count('id', filter=Q(marks__gte=50)),
)
```

## 14. F expressions and calculated fields

`F()` refers to the value of **a field in the database**.

```python
from django.db.models import F

# Update using the current value (safe from race conditions)
Choice.objects.filter(pk=1).update(votes=F('votes') + 1)

# Compare two fields of the same row
Student.objects.filter(marks__gt=F('passing_marks'))

# Calculated column
Student.objects.annotate(bonus_marks=F('marks') + 5)
```

On a single object:

```python
choice.votes = F('votes') + 1
choice.save()
choice.refresh_from_db()        # reload the real number afterwards
```

Why `F`: reading the number into Python, adding 1, and saving back can lose a vote when two users vote at once. `F` lets the database do the math in a single statement.

### Other helpers

```python
from django.db.models import Case, Value, When
from django.db.models.functions import Concat, Lower, Upper

Student.objects.annotate(full_name=Concat('first_name', Value(' '), 'last_name'))

Student.objects.annotate(
    grade=Case(
        When(marks__gte=90, then=Value('A')),
        When(marks__gte=75, then=Value('B')),
        default=Value('C'),
    )
)
```

## 15. Other useful methods

| Method | Use |
|---|---|
| `.exists()` | Are there any rows? (`True`/`False`) |
| `.count()` | Number of rows |
| `.first()` / `.last()` | One object or `None` |
| `.earliest('field')` / `.latest('field')` | Row with the smallest or largest value of a date or field |
| `.in_bulk([1, 2, 3])` | Dictionary `{id: object}` for several ids |
| `.reverse()` | Reverse the current order |
| `.none()` | An empty QuerySet |
| `.union(qs2)` | Combine results of two querysets |
| `.iterator()` | Loop through a huge queryset without loading everything into memory |
| `.explain()` | Shows the database's query plan |
| `.raw("SELECT ...")` | Run raw SQL (as a last resort) |

```python
Student.objects.latest('enrolled_on')
Student.objects.in_bulk([1, 2, 3])
```

Raw SQL is for rare cases only. Always pass values as parameters, never by string formatting:

```python
Student.objects.raw("SELECT * FROM students_student WHERE city = %s", ["Pune"])
```

## 16. Using queries in views and JSON

```python
from django.http import JsonResponse
from django.shortcuts import render
from django.db.models import Avg, Count


def students_by_city(request):
    data = list(
        Student.objects.values('city')
        .annotate(total=Count('id'), avg_marks=Avg('marks'))
        .order_by('-total')
    )
    return JsonResponse(data, safe=False)


def top_students(request):
    students = Student.objects.order_by('-marks')[:5]
    return render(request, 'students/top.html', {'students': students})
```

- Convert a queryset with `list(qs.values(...))` before returning it in `JsonResponse`.
- A queryset of model objects cannot be turned into JSON directly.

## 17. SQL to ORM cheat table

| SQL | Django ORM |
|---|---|
| `SELECT * FROM student` | `Student.objects.all()` |
| `WHERE city = 'Pune'` | `.filter(city='Pune')` |
| `WHERE marks > 80` | `.filter(marks__gt=80)` |
| `WHERE city = 'A' OR city = 'B'` | `.filter(Q(city='A') \| Q(city='B'))` |
| `WHERE city IN ('A','B')` | `.filter(city__in=['A','B'])` |
| `WHERE name LIKE '%sh%'` | `.filter(name__icontains='sh')` |
| `ORDER BY marks DESC` | `.order_by('-marks')` |
| `LIMIT 5` | `[:5]` |
| `SELECT first_name, marks` | `.values('first_name', 'marks')` |
| `SELECT DISTINCT city` | `.values('city').distinct()` |
| `COUNT(*)` | `.count()` |
| `AVG(marks)` | `.aggregate(Avg('marks'))` |
| `GROUP BY city` + `COUNT(*)` | `.values('city').annotate(total=Count('id'))` |
| `HAVING COUNT(*) > 5` | `.annotate(...).filter(total__gt=5)` |
| `JOIN` | `select_related()` or `__` lookups |
| `UPDATE ... SET marks = marks + 1` | `.update(marks=F('marks') + 1)` |
| `DELETE FROM ... WHERE ...` | `.filter(...).delete()` |

## 18. Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Used `get()` for a row that may not exist | `DoesNotExist` error | Use `filter().first()`, `try/except`, or `get_object_or_404` |
| Used `get()` when several rows match | `MultipleObjectsReturned` | Use `filter()` or make the condition unique |
| Used `=` instead of `__` for lookups (`marks>80`) | Syntax error | Write `marks__gt=80` |
| Wrong lookup spelling (`contain`) | `FieldError: Unsupported lookup` | Use `contains` or `icontains` |
| Returned a queryset in `JsonResponse` | `TypeError: ... not JSON serializable` | `list(qs.values(...))` and `safe=False` |
| Slice with a negative index | `AssertionError` | Use `order_by('-field')[:n]` |
| Filtered after slicing | `TypeError: Cannot filter a query once a slice has been taken` | Filter first, slice last |
| Looped over objects and read a related object | N+1 queries, slow page | `select_related` or `prefetch_related` |
| Used `len(qs)` to check for rows | Loads every row | Use `.exists()` or `.count()` |
| Filter through a "many" relation gives duplicates | Same parent appears many times | Add `.distinct()` |
| Called `.annotate()` without `values()` and expected group by | Annotates each object, not each group | Use `values('field').annotate(...)` |
| `order_by` forgotten before slicing | Random-looking results | Always order before `[:n]` |
| `update()` expected to run `save()` logic | `auto_now` and signals do not run | Use `save()` in a loop if you need them |
| Used `Student.objects.all().delete()` by accident | All data deleted | Always check the filter first |
| Compared with `None` using `=` | Wrong result | Use `__isnull=True` |
| Read-modify-write counter in Python | Lost updates | Use `F('field') + 1` |

## 19. Quick summary

- Every query starts from `Model.objects`. Results are lazy QuerySets that run when you use them.
- Create: `create`, `save`, `bulk_create`, `get_or_create`. Update: `save`, `update`, `update_or_create`. Delete: `delete`.
- Read: `all`, `get` (exactly one), `filter`, `exclude`, `first`, `exists`, `count`.
- Lookups use double underscores: `marks__gte`, `name__icontains`, `city__in`, `date__year`.
- Use `Q` for OR, AND and NOT. Use `order_by('-field')` for descending and `[:n]` for limits.
- `values()` gives dictionaries, `values_list()` gives tuples.
- Follow relationships with `__`, reverse access with `_set` or `related_name`.
- `select_related` (foreign keys) and `prefetch_related` (many-to-many and reverse) avoid N+1 queries.
- `aggregate` gives one value. `values('x').annotate(...)` is GROUP BY. `.filter()` after `annotate` is HAVING.
- Use `F()` to calculate in the database, for example `votes=F('votes') + 1`.
