# 415 Unsupported Media Type: Content-Type header is not supported.
> Encountering a 415 Unsupported Media Type error means the server refuses to accept your request payload because the format is not recognized; this guide explains how to fix it.

## What This Error Means
The HTTP `415 Unsupported Media Type` status code is a client error response indicating that the server does not support the media format of the requested data. In my experience, this typically occurs during POST, PUT, or PATCH requests where the client sends a payload—like JSON, XML, or form data—accompanied by a `Content-Type` header that the receiving API endpoint is not configured to parse. 

Unlike a `400 Bad Request`, which is a catch-all for malformed requests, or a `404 Not Found` where the endpoint path itself is wrong, a 415 error specifically isolates a mismatch between what the server expects to read and what the client is sending in the request body.

## Why It Happens
APIs are built to consume specific serialization formats. When you send an HTTP request, the `Content-Type` header acts as a label telling the server's routing layer or middleware how to deserialize the incoming byte stream. 

If your server-side application (whether written in Node.js, Python, Java, or Go) only has a parser registered for `application/json`, but your client sends a request with `Content-Type: text/plain` or omits the header entirely while sending a JSON string, the server rejects the payload before it ever reaches your business logic. I've seen this in production when microservices are refactored, and a downstream service changes its payload format without updating the upstream caller's headers.

## Common Causes
- **Missing Content-Type Header:** The client sends a request body (like a JSON object) but forgets to include the `Content-Type` header, causing the server to default to an unsupported type or fail outright.
- **Header-Payload Mismatch:** The header specifies one format (e.g., `application/x-www-form-urlencoded`), but the actual body of the request is raw JSON (`{"key": "value"}`).
- **Misconfigured Server Middleware:** The backend framework lacks the necessary body-parser middleware to handle specific content types.
- **Incorrect Client Library Defaults:** Certain HTTP clients automatically inject default headers that override your explicit settings.

## Step-by-Step Fix
1. **Inspect the outgoing request headers.** Use a tool like cURL with the `-v` (verbose) flag or inspect the Network tab in your browser's Developer Tools to verify what `Content-Type` header is actually leaving the client.
2. **Check the server-side route definitions.** Open your API codebase and locate the specific endpoint throwing the error. Verify which media types the route explicitly accepts or consumes.
3. **Add or correct the `Content-Type` header.** Update your client code to explicitly send the correct header matching the server's expectation. For REST APIs, this is almost always `application/json`.
4. **Configure server-side body parsers.** If you control the backend, ensure your framework has middleware enabled to parse the incoming media type. For example, in Express.js, ensure `app.use(express.json())` is present before your routes.
5. **Test the endpoint.** Run a manual verification test using cURL or Postman to confirm the server accepts the payload and returns a successful status code.

## Code Examples

Here is how you fix a missing or incorrect header using Python with the `requests` library.

```python
import requests

url = "https://api.example.com/v1/resources"
# Explicitly defining the Content-Type header prevents 415 errors
headers = {
    "Content-Type": "application/json",
    "Accept": "application/json"
}
payload = {"name": "test-resource", "status": "active"}

response = requests.post(url, json=payload, headers=headers)
print(response.status_code)
print(response.json())
```

If you are testing via the command line, ensure your cURL command includes the `-H` flag to specify the correct media type:

```bash
curl -X POST https://api.example.com/v1/resources \
  -H "Content-Type: application/json" \
  -d '{"name": "test-resource", "status": "active"}'
```

## Environment-Specific Notes
When working across different environments, discrepancies often trigger this error unexpectedly. In local development, your local server might use a flexible, auto-detecting framework setup, whereas a production environment behind an API Gateway, Nginx reverse proxy, or AWS API Gateway enforces strict content-type validation. 

In containerized deployments using Docker, ensure that environment variables or configuration files mapping routes to specific media types are identical across staging and production clusters. If you use an API gateway like Kong or Tyk, check your upstream service configurations to ensure header transformations are not stripping or altering the `Content-Type` header in transit.

## Frequently Asked Questions

**What is the difference between Content-Type and Accept headers?**
The `Content-Type` header tells the server what format the *request* payload is in. The `Accept` header tells the server what format the client wants to receive in the *response*. A 415 error is strictly related to `Content-Type`.

**Can an API gateway cause a 415 error?**
Yes. If your API gateway is configured to only allow specific content types (such as `application/json`) for security or routing purposes, it will reject requests with mismatched types before they reach your backend application servers.

**Why does my browser send text/plain instead of application/json?**
If you are using native JavaScript `fetch()` with a `FormData` object, the browser automatically sets the header to `multipart/form-data` with the correct boundary. However, if you pass a plain object to `fetch()` without JSON-stringifying it or setting headers, it may default incorrectly or fail. Always use `JSON.stringify()` on your body and set the header explicitly.

**How do I fix a 415 error in a multi-part file upload?**
When uploading files, your client must send `multipart/form-data`. If you accidentally set the header to `application/json` while trying to upload a binary file, the server will reject it with a 415 error. Drop the manual `Content-Type` header entirely when using FormData in fetch requests, allowing the browser to append the necessary boundary parameter automatically.

## Related Errors