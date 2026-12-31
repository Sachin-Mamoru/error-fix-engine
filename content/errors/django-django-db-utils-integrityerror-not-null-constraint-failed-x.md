# django.db.utils.IntegrityError: NOT NULL constraint failed: X
> Encountering django.db.utils.IntegrityError: NOT NULL constraint failed: X means Django attempted to save a database record without supplying a value for a column that requires one; this guide explains how to fix it.

## What This Error Means
When you run into a `django.db.utils.IntegrityError` with the message `NOT NULL constraint failed`, the database engine itself is rejecting an insert or update query. In my experience, this happens at the runtime boundary between your Django application logic and the underlying SQL database. The database schema strictly defines a column as `NOT NULL`, meaning every row must contain a valid value. Your Django ORM code executed a `.save()` or `.create()` operation that failed to populate that specific field, causing the database driver to throw an integrity violation.

## Why It Happens
This error occurs because Django model definitions and database constraints are temporarily out of sync, or your application code is failing to pass required data during instantiation. 

When you define a Django model field, it defaults to `null=False`. If you add a new field to an existing model in your `models.py` file, forget to specify a default value, and run your application without properly handling existing rows or migration states, you trigger this exception. Alternatively, your form, serializer, or view logic might be stripping out required fields before the model instance hits the database layer.

## Common Causes
I've seen this in production when developers introduce database changes or miss input validation steps. The most frequent triggers include:
- Adding a new model field without `null=True`, `blank=True`, or a `default` value, then running code that queries or creates objects without providing it.
- Forms, Django REST Framework serializers, or Admin views that do not mark the field as required, passing `None` down to the ORM.
- Manual SQL insertions or data migration scripts that omit required columns.
- Incorrect handling of foreign keys where the related object fails to save or return an ID prior to the parent object's creation.

## Step-by-Step Fix
To resolve this issue permanently, follow these systematic steps in your development environment:

1. Identify the offending field by reading the exact column name mentioned in the error message after `NOT NULL constraint failed:`.
2. Inspect the corresponding Django model in `models.py`. Determine if the field *should* be optional.
3. If the field can be empty, update your model definition to explicitly allow nulls or provide a safe default value.
4. Generate and apply a new database migration to update your schema using the terminal:
```bash
python manage.py makemigrations
python manage.py migrate
```
5. If the field must remain strictly required, locate the code path (such as a view, form, or management command) that creates the model instance, and ensure a valid value is explicitly passed to the constructor.

## Code Examples
Here is a corrected model definition where a previously breaking field has been given a sensible default value to prevent integrity errors:

```python
from django.db import models

class UserProfile(models.Model):
    user = models.OneToOneField('auth.User', on_delete=models.CASCADE)
    # Adding a default prevents NOT NULL constraint failures on existing rows
    biography = models.TextField(default="No bio provided yet.")
    preferred_language = models.CharField(max_length=10, default="en")
```

Here is how you handle instantiation safely in your application logic when working with required relational fields:

```python
from django.shortcuts import get_object_or_404
from myapp.models import Article, Category

def create_article(request):
    category_id = request.POST.get('category_id')
    # Ensure the foreign key exists before assignment
    category = get_object_or_404(Category, id=category_id)
    
    Article.objects.create(
        title=request.POST.get('title'),
        content=request.POST.get('content'),
        category=category # Passing a valid model instance prevents database rejections
    )
```

## Environment-Specific Notes
Local development environments often mask these issues if you frequently drop and recreate your SQLite database via `python manage.py flush` or by deleting local db files. However, staging and production environments running PostgreSQL or MySQL will strictly enforce constraints against existing tables. Always test your migrations on a staging copy of production data rather than a pristine local SQLite file to catch these constraint violations early. Docker setups can also cause state desynchronization if volume mounts retain old migration files while application code changes, making it crucial to run `python manage.py showmigrations` inside your container shell.

## Frequently Asked Questions

**Why didn't Django catch this error before it reached the database?**
Django performs validation at the form and serializer levels, but standard ORM `.save()` calls only validate fields if you explicitly call `full_clean()`. Otherwise, raw data types are passed straight to the database driver.

**How do I add a NOT NULL column to a populated production table safely?**
You must provide a `default` value in your field definition during `makemigrations` so that existing rows receive that default value when the migration applies.

**Can I use blank=True to fix a database NOT NULL error?**
No. `blank=True` only affects Django Admin and form validation. To satisfy database constraints, you must use `null=True` or supply a `default`.

**What if the error points to a ForeignKey field?**
This means the database column expects an integer ID of a related row, but received `NULL`. Ensure the related object is saved to the database first so it possesses a primary key before you assign it.

## Related Errors
*(none)*