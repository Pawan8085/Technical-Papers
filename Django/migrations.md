# Django Migrations

## 1. What migrations are

A migration is a file that records **a change to the database structure** (create a table, add a column, rename a field). Django **generates these files from your models**, so you do not write SQL by hand.

```
models.py  →  makemigrations  →  migration file  →  migrate  →  database tables
```

| Command | Job |
|---|---|
| `makemigrations` | Compares your models with the earlier migrations and **writes** a new migration file |
| `migrate` | **Runs** the migration files on the database |

Short rule: `makemigrations` writes the plan, `migrate` carries it out.

## 2. The standard workflow

Every time you change a model (add a model, add or remove a field, change a field option):

```bash
python manage.py makemigrations
python manage.py migrate
```

Three steps:

1. Edit `models.py`.
2. Run `makemigrations`. Django writes a file in `<app>/migrations/`.
3. Run `migrate`. Django changes the database.

For a brand new app, name the app on the first run:

```bash
python manage.py makemigrations polls
python manage.py migrate
```

An app needs to be in `INSTALLED_APPS`, or `makemigrations` says "No changes detected."

## 3. Where migrations live

```
polls/
├── migrations/
│   ├── __init__.py
│   ├── 0001_initial.py
│   ├── 0002_student_phone.py
│   └── 0003_auto_20261228_1010.py
└── models.py
```

- Files are numbered in order: `0001`, `0002`, `0003`.
- `0001_initial.py` creates the first tables of the app.
- Each file depends on the previous one, which forms a chain.
- Commit migration files to Git. They are part of the project.

## 4. What a migration file looks like

```python
from django.db import migrations, models


class Migration(migrations.Migration):

    initial = True

    dependencies = []

    operations = [
        migrations.CreateModel(
            name='Question',
            fields=[
                ('id', models.BigAutoField(primary_key=True, serialize=False)),
                ('question_text', models.CharField(max_length=200)),
                ('pub_date', models.DateTimeField(verbose_name='date published')),
            ],
        ),
    ]
```

| Part | Meaning |
|---|---|
| `dependencies` | Migrations that must run before this one |
| `operations` | The list of changes: `CreateModel`, `AddField`, `RemoveField`, `AlterField`, `RenameField`, `DeleteModel` and others |
| `initial = True` | Marks the first migration of the app |

You rarely edit these files. You read them to understand what will happen.

## 5. Where Django remembers what has run

Django keeps a table named `django_migrations` in your database. Each row records one migration that has been applied.

- `migrate` looks at the migration files, compares with this table, and runs only the **missing** ones.
- Running `migrate` twice is safe. The second time prints "No migrations to apply."

## 6. Useful commands

| Command | What it does |
|---|---|
| `python manage.py makemigrations` | Creates migration files for all apps with changes |
| `python manage.py makemigrations polls` | Creates them for one app only |
| `python manage.py makemigrations --dry-run` | Shows what would be created, without writing files |
| `python manage.py makemigrations --name add_phone polls` | Creates a migration with a custom name |
| `python manage.py makemigrations --empty polls` | Creates an empty migration (for custom data changes) |
| `python manage.py migrate` | Applies all unapplied migrations |
| `python manage.py migrate polls` | Applies migrations of one app |
| `python manage.py migrate polls 0002` | Moves the app to exactly migration `0002` (forward or back) |
| `python manage.py migrate polls zero` | Reverses **all** migrations of the app (drops its tables) |
| `python manage.py showmigrations` | Lists all migrations, applied ones marked `[X]` |
| `python manage.py showmigrations polls` | Lists migrations of one app |
| `python manage.py sqlmigrate polls 0001` | Prints the SQL for a migration, without running it |
| `python manage.py migrate --plan` | Shows what `migrate` would run |
| `python manage.py migrate --fake polls 0001` | Marks a migration as applied **without running it** |

### showmigrations output

```
polls
 [X] 0001_initial
 [X] 0002_student_phone
 [ ] 0003_auto_20261228_1010
```

- `[X]`: applied.
- `[ ]`: created but not applied. Run `migrate`.

### sqlmigrate output

```bash
python manage.py sqlmigrate polls 0001
```

```sql
BEGIN;
CREATE TABLE "polls_question" ("id" integer NOT NULL PRIMARY KEY AUTOINCREMENT, ...);
CREATE TABLE "polls_choice" (... "question_id" bigint NOT NULL REFERENCES "polls_question" ("id") ...);
COMMIT;
```

It only **prints**. Nothing is changed. Use it to check what a migration does, for example the table names (`polls_question`) and the foreign key column (`question_id`).

## 7. Common changes and what Django does

| You change the model | Operation | Notes |
|---|---|---|
| Add a new model | `CreateModel` | New table |
| Delete a model | `DeleteModel` | Table and its data are dropped |
| Add a field | `AddField` | Needs a default if the field is required and rows exist |
| Remove a field | `RemoveField` | The column and its data are dropped |
| Change a field's type or options | `AlterField` | May fail if existing data does not fit |
| Rename a field | `RenameField` | Django asks "Did you rename X to Y?" Answer `y` to keep the data |
| Change `Meta` options such as `ordering` | `AlterModelOptions` | No table change |

### Adding a required field to a table that already has rows

Old rows need a value for the new column. Django asks:

```
It is impossible to add a non-nullable field 'phone' to student without specifying a default...
 1) Provide a one-off default now
 2) Quit and manually define a default value in models.py
```

Fixes:

```python
phone = models.CharField(max_length=15, default='')              # give a default
phone = models.CharField(max_length=15, blank=True)              # text: allow empty
birth_date = models.DateField(null=True, blank=True)             # other types: allow null
```

### Renaming a field safely

1. Change the name in `models.py`.
2. Run `makemigrations`.
3. When Django asks `Did you rename student.name to student.full_name (a CharField)? [y/N]`, answer **y**.

If you answer `n`, Django treats it as "delete the old column, add a new one", and **the data is lost**.

## 8. Reversing (undoing) a migration

Go back to an earlier migration by naming it:

```bash
python manage.py showmigrations polls          # find the target
python manage.py migrate polls 0001            # roll back to 0001
```

Migrations `0002` and later are reversed. Then you can:

- delete the unwanted migration file and fix the model, then run `makemigrations` again, or
- edit the model and create a new migration.

**Rules:**

- Only delete a migration file if it has **not** been applied anywhere else (other developers, a server). Otherwise, create a new migration that undoes the change.
- Reversing a `RemoveField` or `DeleteModel` cannot bring the data back. Back up important data first.

## 9. Data migrations

Sometimes you need to change **data**, not structure (for example, fill a new field from old fields). Create an empty migration and write a function:

```bash
python manage.py makemigrations --empty --name fill_full_name students
```

```python
from django.db import migrations


def fill_full_name(apps, schema_editor):
    Student = apps.get_model('students', 'Student')
    for s in Student.objects.all():
        s.full_name = f"{s.first_name} {s.last_name}"
        s.save()


class Migration(migrations.Migration):

    dependencies = [
        ('students', '0002_student_full_name'),
    ]

    operations = [
        migrations.RunPython(fill_full_name, migrations.RunPython.noop),
    ]
```

- Use `apps.get_model(...)`, not a direct import of the model. It gives the model as it was at that point in history.
- The second argument of `RunPython` is the reverse function. `noop` means "do nothing when reversed."

## 10. Squashing and resetting

### Squashing

Over time an app collects many small migrations. `squashmigrations` combines them into one:

```bash
python manage.py squashmigrations polls 0001 0005
```

Use it later in a project's life, not while learning.

### Resetting everything during development

Only for a **learning or practice project** where you do not need the data:

1. Delete the database file (`db.sqlite3`).
2. Delete every migration file in each app's `migrations/` folder **except** `__init__.py`.
3. Run:

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

Never do this on a real project with production data.

## 11. Migrations and Git

- Commit migration files together with the model change that created them.
- Do not commit `db.sqlite3`. Add it to `.gitignore`.
- When someone else adds a migration, run `python manage.py migrate` after pulling.
- If two people create migration `0003` at the same time, Django reports a **conflict**. Fix it with:

```bash
python manage.py makemigrations --merge
```

## 12. Common errors

| Error or symptom | Cause | Fix |
|---|---|---|
| `no such table: polls_question` | Migration not applied | `python manage.py migrate` |
| `no such column: polls_student.phone` | Field added to the model but not migrated | `makemigrations`, then `migrate` |
| `No changes detected` after editing a model | App not in `INSTALLED_APPS`, or no `migrations` folder with `__init__.py`, or wrong app name | Register the app, or run `makemigrations <appname>` |
| `showmigrations` shows `[ ] 0001_initial` | File created but never applied | `python manage.py migrate` |
| `table "polls_question" already exists` | Table exists but Django thinks the migration has not run | Reset a practice database, or use `migrate --fake` if you understand why |
| `You are trying to add a non-nullable field...` | Required field with no default on a table with rows | Give `default=...` or make it optional |
| `InconsistentMigrationHistory` | A migration was applied before its dependency, often after deleting files by hand | Reset a practice project, or fix the history carefully |
| `Conflicting migrations detected` | Two migrations with the same parent | `makemigrations --merge` |
| `IntegrityError: NOT NULL constraint failed` | Existing rows have NULL for a column that is now required | Give a default or fill in data first |
| `You have N unapplied migration(s)` warning on `runserver` | New migrations have not been run | `python manage.py migrate` |
| `django.db.utils.OperationalError: no such table: django_session` | The first `migrate` was never run | `python manage.py migrate` |

## 13. Quick checklist

After changing a model, answer these:

1. Is the app in `INSTALLED_APPS`?
2. Did I run `makemigrations`? Did it show my change?
3. Did I run `migrate`?
4. Does `showmigrations` show `[X]` for the new migration?
5. If something is wrong, did I check the SQL with `sqlmigrate`?

## 14. Quick summary

- A migration file records one structural change to the database. Django generates it from your models.
- `makemigrations` writes the files. `migrate` runs them. Always do both, in that order.
- Files live in `<app>/migrations/` and are numbered. Commit them to Git.
- Django tracks applied migrations in the `django_migrations` table.
- `showmigrations` lists status, `sqlmigrate` prints the SQL, `migrate app 0001` rolls back.
- New required fields on tables with data need a default. Answer `y` when Django asks about a rename.
- For data changes, use an empty migration with `RunPython`.
- For a practice project, you can reset by deleting `db.sqlite3` and the migration files. Never do that with real data.
