# requests.exceptions.TooManyRedirects: Exceeded X redirects.
> Encountering requests.exceptions.TooManyRedirects means your Python client has hit the maximum allowable HTTP redirection limit; this guide explains how to fix it.

## What This Error Means

When working with APIs and web scraping in Python, you rely heavily on the `requests` library to handle HTTP traffic smoothly. By default, `requests` automatically follows redirects like HTTP 301, 302, 303, 307, and 308. However, if the server configuration is misconfigured or a URL points back to itself, a continuous redirection loop occurs. 

To protect your system from infinite loops and resource exhaustion, the library halts execution and throws `requests.exceptions.TooManyRedirects: Exceeded 30 redirects.` (or whatever the limit is set to). In my experience, this usually pops up suddenly during runtime when an upstream service gets updated, a load balancer rule breaks, or SSL termination fails on a reverse proxy.

## Why It Happens

The HTTP protocol uses redirect status codes to tell a client that the resource has moved to a different URI. When your Python script sends a GET or POST request, `requests` follows the `Location` header provided in the response. 

If Service A responds with a redirect to Service B, but Service B is configured to redirect right back to Service A, an infinite loop is born. The Python process will keep following these hops until it reaches the default internal ceiling of 30 redirects. At that exact moment, the runtime stops execution and yields the `TooManyRedirects` exception. I've seen this in production when staging environments are promoted without updating internal base URLs, forcing the application to bounce indefinitely between HTTP and HTTPS endpoints.

## Common Causes

- **HTTP to HTTPS Force Loops:** A web server is configured to redirect HTTP traffic to HTTPS, but the application code requests the HTTPS version with an internal proxy that downgrades it back to HTTP.
- **Trailing Slash Misconfigurations:** Nginx or Apache rules add or remove trailing slashes automatically, conflicting with how the application routing handles the incoming URL.
- **Broken Authentication Flows:** An expired OAuth token or missing session cookie causes the server to redirect the client back to the login page repeatedly.
- **Incorrect Domain Mappings:** A DNS change or load balancer rule points a domain to an alias that redirects back to the original domain without resolving the payload.
- **Hardcoded Legacy Endpoints:** An API endpoint was retired and permanently redirected to a new path, but a trailing query parameter triggers an unexpected cyclical rule on the server side.

## Step-by-Step Fix

1. **Inspect the Redirect Chain:** Before changing any code, you need to see where the requests are actually going. Use the `history` attribute in the `requests` response object to print every single URL visited before the failure.
2. **Increase the Redirect Limit (Temporary Workaround):** If your application genuinely needs to traverse a legitimate long chain of redirects, subclass the default adapter to increase the maximum limit.
3. **Disable Automatic Redirects:** Set `allow_redirects=False` in your request call to inspect the initial response headers, specifically looking at the `Location` header to spot the loop manually.
4. **Fix Server-Side Configuration:** Coordinate with your infrastructure team to fix Nginx, Apache, or load balancer routing rules that create the circular dependency.
5. **Update Base URLs:** Ensure your application configuration uses the exact final destination URL rather than an outdated entry point.

## Code Examples

Here is how you can inspect the redirect history to diagnose which URLs are causing the loop:

```python
import requests

url = "https://api.example.com/legacy-endpoint"

try:
    response = requests.get(url, timeout=10)
    # If successful, print the final URL
    print(f"Final URL: {response.url}")
except requests.exceptions.TooManyRedirects as e:
    print(f"Redirect loop detected: {e}")
    # Inspect the history of redirects
    print("Redirect chain:")
    for resp in e.response.history:
        print(f"Status: {resp.status_code} -> URL: {resp.url}")
```

If you need to adjust the maximum number of allowed redirects or disable them entirely for debugging, use the following patterns:

```python
import requests
from requests.adapters import HTTPAdapter

class CustomSession(requests.Session):
    def __init__(self, max_redirects=50, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Customizing max redirects via adapter
        self.mount("https://", HTTPAdapter(max_retries=3))

# Alternatively, disable redirects to catch the first 302 response directly
url = "https://internal.service/login"
response = requests.get(url, allow_redirects=False)

print(response.status_code)
print(response.headers.get('Location'))
```

## Environment-Specific Notes

When moving code between local development, Docker containers, and cloud environments like AWS, GCP, or Azure, redirect behaviors often change unexpectedly. 

In local development, you might hit a local proxy or reverse proxy (like Traefik or local Nginx) that handles SSL termination differently than production. This frequently causes local environments to bounce between port 80 and port 443 infinitely, whereas production works fine—or vice versa. 

Inside Docker containers, ensure your environment variables (like `BASE_URL` or `API_HOST`) match the exact protocol (`http` vs `https`) expected by the remote service. If your container makes requests to an internal service over plain HTTP, but the service enforces strict TLS, you may inadvertently trigger a redirect loop handled by an API gateway.

## Frequently Asked Questions

**Q: Can I catch this specific exception without breaking my entire application?**
**A:** Yes, you can wrap your request calls in a try-except block targeting `requests.exceptions.TooManyRedirects`, log the URL history, and fallback to a default state or alert your monitoring system.

**Q: Is there a global setting to change the redirect limit for all requests sessions?**
**A:** There is no global variable in the `requests` library to change this. You must configure it on a per-session basis or subclass the HTTP adapter to override default behaviors.

**Q: Why does my browser load the page fine, but Python throws TooManyRedirects?**
**A:** Browsers often cache redirect paths, handle cookies differently, or send specific headers (like `Sec-Fetch-Mode`) that alter how server-side routing rules evaluate your request compared to a stateless Python script.

**Q: How do query parameters affect redirect loops?**
**A:** Sometimes a server-side rule appends or strips query parameters on redirect. If the new URL strips a parameter required to bypass a login check, the server redirects you back to the login page, creating an endless cycle.

## Related Errors