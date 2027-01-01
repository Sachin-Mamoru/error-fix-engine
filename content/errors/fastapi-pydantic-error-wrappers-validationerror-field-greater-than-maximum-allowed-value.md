# pydantic.error_wrappers.ValidationError: field greater than maximum allowed value
> Encountering pydantic.error_wrappers.ValidationError: field greater than maximum allowed value means a numeric payload has breached defined upper bounds; this guide explains how to fix it.

## What This Error Means
When building high-performance APIs with FastAPI, data integrity relies heavily on Pydantic models. If you encounter the `pydantic.error_wrappers.ValidationError: field greater than maximum allowed value` exception, it means that an incoming request payload contained a number—either an integer or a float—that exceeded the maximum allowable limit defined in your schema configuration. 

FastAPI intercepts this discrepancy during the request parsing phase before your path operation function ever executes. Pydantic evaluates the incoming JSON body against the type annotations and constraints (like `le` or `lt`) specified in your Pydantic `BaseModel` or `Field` definitions. When the validation fails, FastAPI automatically catches the exception, aborts execution, and returns a `422 Unprocessable Entity` response to the client alongside a detailed JSON body outlining the failure.

## Why It Happens
I've seen this in production when client-side applications—such as single-page apps, mobile clients, or third-party webhooks—send raw data that bypasses expected form constraints or database limitations. It frequently happens during updates or profile edits where an integer representing age, price, inventory count, or pagination limits (like `per_page=10000`) is submitted with an unreasonably high value.

In Pydantic v1 (which uses the `pydantic.error_wrappers` import path), numeric constraints are explicitly enforced using Field parameters like `le` (less than or equal to) or `lt` (strictly less than). When the runtime parser evaluates the incoming payload and sees a value violating these constraints, it halts the validation pipeline and raises this specific error. 

## Common Causes
In my experience debugging FastAPI services, this error usually stems from a few recurring patterns:
1. Hardcoded pagination limits where a client requests an excessively large page size, triggering a strict `le=100` constraint on a query parameter.
2. Unit mismatches, such as a client sending a timestamp in milliseconds instead of seconds, causing numerical fields bounded by a reasonable epoch or offset to blow past their maximum limit.
3. Outdated frontend validation logic that allows users to type numbers higher than database schema thresholds (e.g., trying to save an integer exceeding standard SQL column boundaries).
4. Automated third-party webhooks testing endpoints with stress-test payloads containing boundary-breaking integers.

## Step-by-Step Fix
To resolve this error efficiently, follow these structured steps in your FastAPI codebase:

1. Identify the failing field by inspecting the FastAPI error response body or the server traceback logs. The validation error payload will pinpoint the exact locators in the JSON schema where the violation occurred.
2. Locate the corresponding Pydantic model in your codebase where the field is declared.
3. Evaluate whether the maximum threshold defined in the `Field` definition is too restrictive for actual business needs, or if the client payload genuinely contains malformed data.
4. Adjust the constraint parameters (`le`, `lt`, or maximum items) if your business logic has changed to accommodate larger values.
5. Implement proper client-side validation or input sanitization so users cannot submit invalid numbers in the first place.

Here is how you update a constrained field in your Pydantic schema:

```python
from pydantic import BaseModel, Field

class ItemUpdate(BaseModel):
    # Adjusting the maximum allowed value from 100 to 500
    quantity: int = Field(..., ge=1, le=500)
```

## Code Examples
Let us look at a complete, reproducible example demonstrating both the triggering of the error and the corrected implementation. 

First, a FastAPI application that enforces a strict maximum limit on a discount percentage:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field, ValidationError

app = FastAPI()

class DiscountRequest(BaseModel):
    item_id: int
    discount_percentage: float = Field(..., ge=0.0, le=100.0)

@app.post("/apply-discount")
def apply_discount(payload: DiscountRequest):
    return {"status": "success", "discount": payload.discount_percentage}
```

If a client sends a JSON payload like `{"item_id": 42, "discount_percentage": 105.5}`, Pydantic immediately rejects it, raising the validation error because `105.5` is greater than the maximum allowed value of `100.0`.

To handle this gracefully or log the issue without crashing unexpectedly in custom middleware, you can catch the validation error explicitly:

```python
from pydantic import ValidationError

def validate_payload_manually(data: dict):
    try:
        validated = DiscountRequest(**data)
        return validated
    except ValidationError as e:
        print(f"Validation failed: {e}")
        raise
```

## Environment-Specific Notes
When dealing with this error across different environments, keep the following infrastructure differences in mind:
- **Local Development:** You will likely spot this error immediately in your terminal logs or interactive Swagger documentation (`/docs`) when testing edge cases.
- **Docker Containers:** Ensure your application logs capture the full traceback, including the incoming request body, so you can see the exact offending numeric value sent by clients.
- **Cloud Deployments:** If your API sits behind an API gateway or load balancer (like AWS API Gateway or Nginx), verify that request body size limits and payload transformations are not inadvertently corrupting incoming JSON numbers before they reach your FastAPI ASGI application.

## Frequently Asked Questions

**Q: How do I change the maximum allowed value dynamically based on user roles?**
**A:** Pydantic models alone evaluate statically upon instantiation. If you need dynamic validation bounds dependent on the current user's permissions, you should perform that validation inside your FastAPI path operation function or pass the constraints via a validator factory pattern.

**Q: Can I catch this error globally to return a custom error message to clients?**
**A:** Yes. FastAPI allows you to register a custom exception handler for `pydantic.ValidationError` or `RequestValidationError` using `@app.exception_handler(RequestValidationError)` to customize the JSON response structure returned to the client.

**Q: What is the difference between `le` and `lt` in Pydantic fields?**
**A:** The `le` parameter stands for "less than or equal to", meaning the boundary value is valid. The `lt` parameter stands for "strictly less than", meaning the boundary value itself will trigger a validation error.

**Q: Why does my error message reference `pydantic.error_wrappers` instead of modern Pydantic v2 paths?**
**A:** The `pydantic.error_wrappers` import path is specific to Pydantic v1. If your codebase or dependencies rely on older libraries that haven't migrated to Pydantic v2, you will see this exact module path in your tracebacks.

## Related Errors