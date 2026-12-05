# fastapi.routing.Mount: Missing ASGI callable for Mount
> Encountering the fastapi.routing.Mount Missing ASGI callable for Mount error means FastAPI cannot find a valid ASGI application to route your sub-app to; this guide explains how to fix it.

## What This Error Means
When you spin up a FastAPI application and encounter the `fastapi.routing.Mount: Missing ASGI callable for Mount` exception, it means the Starlette routing layer (upon which FastAPI is built) has tried to initialize a `Mount` object without receiving a callable object that conforms to the ASGI specification. In my experience, this typically surfaces immediately upon application startup during the import or routing registration phase. 

FastAPI relies heavily on Starlette's `Mount` class to delegate requests to sub-applications, static file handlers, or external ASGI frameworks (like Django Channels or Dash). When you pass `None`, an uninstantiated class, a standard WSGI callable, or a generic variable instead of a proper ASGI application instance, FastAPI throws this configuration error. It is fundamentally a routing contract violation where the framework expects an asynchronous callable taking `(scope, receive, send)` but receives something entirely incompatible.

## Why It Happens
Under the hood, FastAPI and Starlette treat mounted routes as independent ASGI applications. When you call `app.mount("/path", app=something)`, the routing engine inspects the `app` parameter to ensure it is a valid callable implementing the ASGI protocol. If the variable evaluates to `None`—often due to circular imports, incorrect module paths, or forgetting to instantiate a class—the internal check fails.

I've seen this in production when refactoring large codebases where a sub-application is imported incorrectly, or when environment-based conditional logic accidentally passes `None` to the mount definition. Because Python is dynamically typed, the syntax is valid, but the runtime type contract required by ASGI is broken.

## Common Causes
- **Uninstantiated Classes:** Passing a FastAPI class reference (e.g., `app.mount("/api", sub_app=FastAPI)`) instead of an instance (`sub_app = FastAPI()`, then mounting that variable).
- **Circular Imports:** A sub-application failing to import correctly, resulting in a `NoneType` or module-level import failure that silently or explicitly passes `None` to the mount function.
- **WSGI Mismatch:** Attempting to mount a legacy WSGI application (like standard Flask or Django) directly using `Mount` without wrapping it in an ASGI compatibility layer like `a2wsgi`.
- **Typo in Module Exports:** Referencing a variable name that does not exist in the imported module, leading to an unassigned or empty variable being passed into the mount argument.
- **Conditional Configuration Errors:** Feature flags or environment variables resolving to empty strings or `None`, which are then passed as the application target.

## Step-by-Step Fix
1. **Locate the Traceback:** Check your application startup logs to identify the exact line number where `.mount()` is called. The traceback will point directly to the offending file and line.
2. **Inspect the Target Variable:** Navigate to the line where `app.mount()` is invoked and inspect the second positional argument or the `app=` keyword argument. Verify that the variable is actually defined and imported correctly.
3. **Ensure Instantiation:** Check if you passed a class instead of an instance. Ensure your sub-application is instantiated with parentheses (e.g., `sub_app = FastAPI()`).
4. **Wrap WSGI Apps if Necessary:** If you are migrating an older application, ensure you wrap any WSGI callables using an adapter before mounting:
   ```bash
   pip install a2wsgi
   ```
5. **Restart the Server:** Once corrections are made, restart your development server or container to ensure the new ASGI callable is registered properly.

## Code Examples
Here is an example of what causes the error versus how to fix it correctly.

Incorrect implementation passing an uninstantiated class:
```python
from fastapi import FastAPI

app = FastAPI()

sub_app = FastAPI

# This will raise: fastapi.routing.Mount: Missing ASGI callable for Mount
app.mount("/sub", app=sub_app) 
```

Correct implementation using a properly instantiated ASGI application:
```python
from fastapi import FastAPI

app = FastAPI()

sub_app = FastAPI() # Properly instantiated instance

@sub_app.get("/ping")
def ping():
    return {"status": "ok"}

# This works seamlessly
app.mount("/sub", app=sub_app)
```

Another common scenario involves importing a sub-application from another module. Ensure your imports are clean and free of circular dependencies.

```python
# api/router.py
from fastapi import FastAPI

api_v1 = FastAPI()

@api_v1.get("/users")
def get_users():
    return [{"id": 1, "name": "Alice"}]
```

```python
# main.py
from fastapi import FastAPI
from api.router import api_v1

app = FastAPI()

# Correctly mounted imported ASGI instance
app.mount("/v1", api_v1)
```

## Environment-Specific Notes
When working across different environments, configuration drift is a frequent culprit behind this error. In local development, you might manually instantiate everything correctly, but in Docker or CI/CD environments, environment variables might override your app initialisation paths. 

If you are using dynamic app loaders like Gunicorn with Uvicorn workers, ensure your string paths point directly to the file and variable name. For example, running `uvicorn main:app --factory` expects a function that returns an ASGI app, not a static variable. If your factory function returns `None` due to a missing configuration file inside a container, Starlette will raise this exact mount error during the worker spawn phase. Always verify that your container volume mounts and environment variables match your local setup before building production images.

## Frequently Asked Questions

**What is an ASGI callable?**
An ASGI callable is an asynchronous function or callable object that accepts three arguments: `scope`, `receive`, and `send`. FastAPI and Starlette instances are valid ASGI callables because they implement this protocol.

**Can I mount a plain Python function?**
No. Plain functions do not implement the ASGI specification. If you need custom request handling at a specific route, use standard FastAPI routing decorators (`@app.get`, `@app.post`) instead of `.mount()`.

**How do I mount a Flask app in FastAPI?**
Flask is a WSGI application, not ASGI. You must use an adapter library like `a2wsgi` to convert the WSGI app into an ASGI callable before passing it to `app.mount()`.

**Why does this error only appear on startup?**
FastAPI validates all routing configurations, middleware, and mounts when the application boots up. Because routing is statically bound during initialization, any missing or invalid callable is caught immediately rather than at runtime during an incoming request.

## Related Errors
*(none)*