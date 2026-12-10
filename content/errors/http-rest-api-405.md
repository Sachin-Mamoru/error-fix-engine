# 405 Method Not Allowed: HTTP method GET is not supported for this URL.
> Encountering a 405 Method Not Allowed error means the server understands your request but the target endpoint rejects the HTTP verb you used; this guide explains how to fix it.

## What This Error Means

When you hit a `405 Method Not Allowed` response, the HTTP status code explicitly tells you that the communication path to the server is working, but the specific HTTP method you supplied (such as `GET`, `POST`, `PUT`, or `DELETE`) is not registered or permitted for that route. 

In my experience running distributed systems and managing API gateways, this error is almost always a mismatch between what the client expects to do and how the routing layer or backend handler was defined. Unlike a `404 Not Found`—where the URL itself might be wrong—a `405` means the URL exists, but the server is actively refusing to process that specific action on it. 

## Why It Happens

HTTP protocol specifications dictate that servers must respond with the `Allow` header whenever a 405 status is returned, listing the valid methods for that resource. Despite this, many application frameworks intercept the request earlier in the lifecycle, returning a generic 405 page or JSON payload without detailing the allowed verbs.

I've seen this in production when backend refactoring changes an endpoint from a `GET` to a `POST` for security or payload size reasons, but client applications, mobile apps, or hardcoded scripts are still firing the legacy request method. It also occurs frequently when reverse proxies, web application firewalls (WAFs), or API gateways strip or alter incoming request methods before they reach the core application.

## Common Causes

- **Routing Mismatch:** The URL path is correct, but the controller or router is only configured for specific verbs (e.g., defining a route as `@app.route('/users', methods=['POST'])` and hitting it with a browser's default `GET`).
- **Trailing Slash Issues:** Web servers or frameworks often handle trailing slashes by performing internal redirects. If a redirect changes a `POST` request to a `GET` request, the destination endpoint may reject it with a 405.
- **API Gateway or Reverse Proxy Misconfiguration:** Tools like Nginx, Kong, or AWS API Gateway might have rules that restrict methods or forward requests incorrectly.
- **CORS Preflight Failures:** While preflight uses `OPTIONS`, misconfigured CORS policies can sometimes result in unexpected method rejections upstream.

## Step-by-Step Fix

1. **Inspect the Request Method and URL**
   Verify the exact HTTP verb you are using in your client tool (cURL, Postman, or frontend application code) and compare it against the API documentation or backend route definitions.

2. **Check the Server-Side Route Definitions**
   Open your backend codebase and locate the router file for the target URL. Ensure the method you are trying to use is explicitly registered in the route decorator or handler.

3. **Examine Network Response Headers**
   Look at the response headers sent back by the server. Check for the `Allow` header to see what methods the server actually expects for that URL. Use cURL to inspect headers directly:
   ```bash
   curl -i -X GET https://api.example.com/v1/resource
   ```

4. **Review Reverse Proxy and API Gateway Rules**
   If your application sits behind Nginx, Envoy, or an API gateway, inspect the configuration files. Ensure that proxy rules are not filtering out specific HTTP methods or incorrectly rewriting requests.

5. **Test with the Correct Verb**
   Once you identify the discrepancy, update your client request to use the correct HTTP method and test the endpoint again.

## Code Examples

Here is how a routing mismatch commonly appears in a Python Flask application and how to correct it. 

Incorrect setup causing a 405 when accessed via `GET`:
```python
from flask import Flask

app = Flask(__name__)


# This route only accepts POST requests
@app.route("/submit", methods=["POST"])
def submit_data():
    return {"status": "success"}, 200
```

Corrected setup to support both `GET` and `POST` if the endpoint requires dual handling:
```python
from flask import Flask, request

app = Flask(__name__)


# Explicitly allow both GET and POST methods
@app.route("/submit", methods=["GET", "POST"])
def handle_data():
    if request.method == "GET":
        return {"status": "ready"}, 200
    # Handle POST logic here
    return {"status": "received"}, 201
```

## Environment-Specific Notes

Debugging a 405 error often depends on where your code is running. In local development, you might be hitting a mock server or a lightweight development server (like `flask run` or `node server.js`) that handles routing loosely, whereas production uses a robust WSGI/ASGI server behind Nginx. 

In cloud environments like AWS, API Gateway routing rules must match your Lambda function or backend integration methods exactly. If you configure a resource in API Gateway with a `GET` method integration but your Lambda code expects a `POST`, the API Gateway layer will often throw a 405 or 502 depending on the proxy integration setup. Always check your cloud provider's API mapping configurations if local tests pass but production fails.

## Frequently Asked Questions

**Is a 405 error a client-side or server-side issue?**
It is fundamentally a client-server contract mismatch. The client is sending a request method that the server's routing logic has not enabled for that specific resource. 

**Does a 405 error mean the endpoint does not exist?**
No. If the endpoint did not exist, the server would return a `404 Not Found` status code instead. A 405 confirms the URL path was resolved successfully.

**Why does my browser trigger a 405 error automatically?**
Browsers default to making `GET` requests when you type a URL into the address bar. If you navigate to a URL that only accepts `POST`, `PUT`, or `DELETE` operations, the browser will receive a 405 error.

**How do I check which methods are allowed on an endpoint?**
You can send an `OPTIONS` request to the URL if the server supports CORS or OPTIONS handlers, or you can inspect the `Allow` header returned in the 405 response payload.

## Related Errors