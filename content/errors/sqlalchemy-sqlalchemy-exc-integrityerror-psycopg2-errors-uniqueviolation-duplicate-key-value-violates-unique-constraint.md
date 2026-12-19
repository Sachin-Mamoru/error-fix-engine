# sqlalchemy.exc.IntegrityError: (psycopg2.errors.UniqueViolation) duplicate key value violates unique constraint
> Encountering sqlalchemy.exc.IntegrityError means your application is trying to insert or update data that conflicts with an existing unique constraint in PostgreSQL; this guide explains how to fix it.

## What This Error Means
When you run a Python application using SQLAlchemy as your ORM alongside Psycopg2 and PostgreSQL, the database enforces data integrity rules. A unique constraint ensures that all values in a column—or a group of columns—are distinct. When your application attempts to commit a transaction that inserts a duplicate value into one of these protected columns, PostgreSQL rejects the operation with a unique violation. SQLAlchemy catches this database-level exception and wraps it into a `sqlalchemy.exc.IntegrityError`, exposing the underlying Psycopg2 error. 

In my experience building high-throughput API integrations, this error frequently surfaces during concurrent write operations, bulk data imports, or when user registration endpoints lack proper upfront validation. It is not necessarily a bug in your code, but rather a sign that your application logic and your database schema are out of sync regarding how they handle uniqueness.

## Why It Happens
PostgreSQL evaluates uniqueness at the moment of the write or commit. If two application processes check for the existence of a record simultaneously and both find nothing, both will attempt to insert the same record. The first transaction succeeds, but the second transaction violates the unique index. 

I've seen this in production when race conditions bypass application-level checks like `if not exists()`. SQLAlchemy attempts to flush the session, executes the `INSERT` statement, and PostgreSQL halts execution, returning the error to the driver. The transaction enters a failed state, requiring a rollback before any further database operations can occur on that session.

## Common Causes
- **Race conditions in concurrent requests:** Two API threads check for an existing username or email at the exact same millisecond and both proceed to insert.
- **Missing database migrations:** The application code expects a column to be unique, but the database schema lacks the corresponding `UNIQUE` constraint or unique index.
- **Unsynchronized auto-incrementing sequences:** After manually inserting records with explicit integer IDs, the underlying PostgreSQL sequence falls out of sync, attempting to reuse an existing primary key.
- **Flawed bulk upsert logic:** Attempting to insert a batch of records without specifying conflict resolution handling (such as `ON CONFLICT DO UPDATE`).

## Step-by-Step Fix
1. **Identify the offending constraint and table.** Read the full traceback to find the constraint name mentioned in the Psycopg2 error message. It usually looks like `uk_users_email` or `users_pkey`.
2. **Inspect the database schema.** Run a query in your PostgreSQL console to verify the columns included in the unique index:
   ```sql
   \d users
   ```
3. **Implement proper transaction rollbacks.** Ensure your SQLAlchemy session handles the exception cleanly so it does not poison subsequent requests:
   ```python
   try:
       db.session.add(new_user)
       db.session.commit()
   except IntegrityError:
       db.session.rollback()
       # Handle the duplicate gracefully
   ```
4. **Use database-level upserts where applicable.** If your business logic permits updating existing records on conflict, leverage SQLAlchemy's insert constructs with PostgreSQL's `ON CONFLICT` clauses instead of separate check-then-insert blocks.
5. **Fix sequence mismatches if dealing with primary keys.** If the duplicate key is an auto-incrementing ID, reset the PostgreSQL sequence:
   ```sql
   SELECT setval('users_id_seq', (SELECT MAX(id) FROM users));
   ```

## Code Examples
Here is how I typically handle unique constraint violations cleanly in a FastAPI or Flask service using SQLAlchemy, utilizing a try-except block with session rollback:

```python
from sqlalchemy.exc import IntegrityError
from flask import jsonify

def create_user(session, username, email):
    new_user = User(username=username, email=email)
    try:
        session.add(new_user)
        session.commit()
        return jsonify({"status": "success", "user_id": new_user.id}), 201
    except IntegrityError as e:
        session.rollback()
        # Parse the error or return a generic conflict response
        if "users_email_key" in str(e.orig):
            return jsonify({"error": "Email address already registered."}), 409
        elif "users_username_key" in str(e.orig):
            return jsonify({"error": "Username is already taken."}), 409
        raise e
```

For high-concurrency ingestion pipelines, I prefer using PostgreSQL's native upsert functionality directly through SQLAlchemy core or ORM extensions to bypass race conditions entirely:

```python
from sqlalchemy.dialects.postgresql import insert

def upsert_user(session, external_id, email):
    stmt = insert(User).values(external_id=external_id, email=email)
    stmt = stmt.on_conflict_do_update(
        index_elements=['external_id'],
        set_=dict(email=stmt.excluded.email)
    )
    session.execute(stmt)
    session.commit()
```

## Environment-Specific Notes
When working across different environments, unique violation behaviors can expose subtle configuration bugs. In local development using SQLite, you might not catch PostgreSQL-specific syntax errors or constraint behaviors, especially regarding case sensitivity. SQLite is often case-insensitive by default for text columns, whereas PostgreSQL treats `'User@Domain.com'` and `'user@domain.com'` as completely distinct values unless a functional unique index or lower-case constraint is explicitly defined. 

In Dockerized environments, ensure your initialization scripts or migration tools (like Alembic) run in the correct order before any worker services start accepting traffic. If a containerized API spins up and attempts to seed data simultaneously with another worker, you will hit unique violations instantly unless your seed scripts are idempotent. In cloud environments like AWS RDS or Google Cloud SQL, connection pooling configurations (such as PgBouncer) can hold onto stale transaction states if an `IntegrityError` is not caught and rolled back properly, leading to cascading transaction abort errors (`current transaction is aborted, queries ignored until end of transaction block`).

## Frequently Asked Questions

**Q: Why didn't my `if not session.query(...).filter_by(...).first():` check prevent this error?**
A: That check is vulnerable to race conditions. Between the moment your application reads the database to confirm the record does not exist and the moment it writes the new record, another process can insert the exact same data.

**Q: Does catching `IntegrityError` require rolling back the session?**
A: Yes. In SQLAlchemy and PostgreSQL, once a query fails due to an integrity violation, the entire transaction enters an aborted state. Any subsequent queries executed on that same session will fail until you explicitly call `session.rollback()`.

**Q: How do I handle case-insensitive uniqueness in PostgreSQL?**
A: Standard unique constraints in PostgreSQL are case-sensitive. To prevent duplicate emails differing only by capitalization, you should define a unique index using the `lower()` function: `CREATE UNIQUE INDEX idx_users_lower_email ON users (lower(email));`.

**Q: Can I ignore unique violations during batch inserts?**
A: Yes. By using PostgreSQL's `ON CONFLICT DO NOTHING` clause via SQLAlchemy's insert statement builder, you can instruct the database to silently skip rows that would violate unique constraints.

## Related Errors