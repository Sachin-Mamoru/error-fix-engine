# HTTP 301 Moved Permanently
> Encountering an HTTP 301 Moved Permanently means the target resource has been relocated to a new URI; this guide explains how to fix it.

## What This Error Means

When a client makes a request to a REST API and receives an HTTP 301 Moved Permanently status code, the server is communicating that the requested resource has been assigned a new URI permanently. Any future references to this resource should use one of the returned URIs. 

In my experience, developers often treat 301 responses casually in browser environments where redirects happen automatically. However, in automated API integrations, microservice communication, and runtime environments, an unexpected 301 can break your pipeline, cause connection failures, or degrade performance due to unnecessary round trips.

## Why It Happens

The HTTP 301 status code is a standard mechanism for web architecture evolution. Servers return this status to enforce canonical URLs, transition from HTTP to HTTPS, or reflect structural changes in an API versioning strategy. 

I have seen this in production when an API gateway rule updates or when a legacy endpoint is retired in favor of a newer microservice route. The challenge with 301 responses is that many HTTP clients automatically follow redirects using a `GET` request. If your initial request was a `POST`, `PUT`, or `DELETE`, an automatic redirect can strip the request body, convert the method to `GET`, and break the upstream mutation.

## Common Causes

- **Protocol Mismatch:** The client sends a request over HTTP, and the reverse proxy or load balancer issues a 301 redirect to enforce HTTPS.
- **API Versioning Shifts:** Endpoints like `/api/v1/users` are permanently moved to `/api/v2/users`.
- **Trailing Slash Normalization:** A web server or routing framework redirects requests lacking a trailing slash to the canonical version (or vice versa).
- **Infrastructure Migrations:** DNS or load balancer routing rules point old domain names or paths to new cloud resources.
- **Misconfigured Reverse Proxies:** Nginx or Envoy rules incorrectly map old paths without preserving the HTTP method.

## Step-by-Step Fix

1. **Identify the Redirect Source**
   Inspect the raw HTTP response headers to locate the `Location` header. You can use `curl` with the `-I` or `-v` flag to view the headers without downloading the full payload.
   ```bash
   curl -I https://api.example.com/v1/resource
   ```

2. **Update Client Configuration**
   If the resource has permanently moved, update your application code, environment variables, or API client configurations to point directly to the new URL. Hardcoding old URLs leads to unnecessary network latency.

3. **Check Method Preservation and Follow Behavior**
   Determine if your HTTP client library is automatically converting non-GET requests upon receiving a 301. Configure your client to disable automatic redirect following if you need to explicitly handle the payload or method change.

4. **Adjust Reverse Proxy Rules**
   If the 301 redirect is unintended, inspect your Nginx, Apache, or API gateway configuration. Look for `return 301` directives or rewrite rules that might be overly broad.

5. **Test the Updated Endpoint**
   Execute your API calls against the new target URI and verify that the response returns an expected success code (such as 200 OK or 201 Created) rather than another redirect.

## Code Examples

Here is how to handle 301 redirects and inspect the destination header in Python using the `requests` library. By default, `requests` follows redirects, but you can inspect the history.

```python
import requests

url = "https://api.example.com/legacy-endpoint"
response = requests.get(url, allow_redirects=False)

if response.status_code == 301:
    new_url = response.headers.get("Location")
    print(f"Resource moved permanently to: {new_url}")
    # Update your client configuration or make the request to new_url
else:
    print(f"Success: {response.status_code}")
```

For Node.js environments using `axios`, you can disable automatic redirect following to capture the 301 response explicitly.

```javascript
const axios = require('axios');

async function checkEndpoint(targetUrl) {
  try {
    const response = await axios.get(targetUrl, {
      maxRedirects: 0,
      validateStatus: function (status) {
        return status >= 200 && status <= 303; 
      }
    });

    if (response.status === 301) {
      console.log(`Redirect detected to: ${response.headers.location}`);
    } else {
      console.log('Endpoint is up-to-date.');
    }
  } catch (error) {
    console.error('Error checking endpoint:', error.message);
  }
}

checkEndpoint('https://api.example.com/legacy-endpoint');
```

## Environment-Specific Notes

- **Cloud Environments:** Cloud providers like AWS API Gateway, Google Cloud Load Balancing, or Azure Application Gateway frequently generate 301 responses for HTTPS enforcement or custom domain mappings. Always verify your SSL/TLS termination settings at the load balancer layer.
- **Docker Containers:** If you run microservices inside Docker containers communicating over internal bridge networks, ensure that environment variables containing base URLs do not point to public-facing domains that trigger external HTTP-to-HTTPS 301 redirects.
- **Local Development:** Local testing often fails when developers use HTTP locally while production environments enforce HTTPS via 301 redirects. Keep your local environment parity high by mirroring production proxy rules.

## Frequently Asked Questions

**Do HTTP 301 redirects cache in browsers and clients?**
Yes. Browsers and many HTTP client libraries aggressively cache 301 Moved Permanently responses. If you update server routing rules, you may need to clear client caches or wait for the cache TTL to expire.

**Should I use a 301 or a 302 for API updates?**
Use 301 only when the resource has permanently moved and clients should update their bookmarks or internal configurations. Use 302 Found or 307 Temporary Redirect if the move is temporary.

**Why did my POST request turn into a GET request after a 301?**
Historically, many HTTP clients automatically changed non-GET requests to GET requests when following 301 redirects. Modern standards define 307 Temporary Redirect and 308 Permanent Redirect to preserve the HTTP method, but many servers still issue 301.

**How do I prevent infinite redirect loops?**
Ensure your redirect destination does not point back to the original URL or trigger a circular routing rule in your reverse proxy. Use tracing tools like `curl --trace-ascii` to map the redirect chain.

## Related Errors
*(none)*