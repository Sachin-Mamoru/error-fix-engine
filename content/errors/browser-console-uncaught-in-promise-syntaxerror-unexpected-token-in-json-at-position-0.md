# Uncaught (in promise) SyntaxError: Unexpected token < in JSON at position 0
> Encountering Uncaught (in promise) SyntaxError: Unexpected token < in JSON at position 0 means the browser tried to parse HTML as JSON; this guide explains how to fix it.

## What This Error Means

When you see `Uncaught (in promise) SyntaxError: Unexpected token < in JSON at position 0` in your browser console, it tells you something very specific. Your client-side JavaScript made an asynchronous request—usually using the `fetch` API or an axios instance—expecting a structured JSON payload back. Instead, the server responded with a document starting with an opening angle bracket `<`. In web development, that almost always means an HTML document. 

Position 0 indicates the very first character of the response body. Because JavaScript engines start parsing JSON by looking for characters like `{` or `[`, finding a `<` completely breaks the parser, throwing a SyntaxError inside a Promise rejection.

In my experience troubleshooting web applications, this error is one of the classic symptoms of a disconnect between what the frontend expects and what the backend actually delivers. 

## Why It Happens

Modern single-page applications heavily rely on API endpoints returning pure JSON data. However, the request lifecycle from browser to database is long and passes through multiple layers: reverse proxies, load balancers, web servers, and application routers. 

If any component along this chain fails, it handles the failure by generating a fallback response. Web servers like Nginx or Apache, application frameworks like Node.js, Django, or Spring Boot, and cloud gateways like AWS API Gateway will default to rendering an HTML error page—such as a 404 Not Found, a 500 Internal Server Error, or a 502 Bad Gateway—when something goes wrong. 

When your JavaScript executes `.json()` on a response containing an HTML error page, the parser chokes on that initial `<` character.

## Common Causes

I have investigated this error countless times in production, and it usually boils down to a few recurring culprits:

1. **Incorrect API Endpoints:** A typo in the URL path means the web server serves a default index.html file or a 404 HTML page instead of routing to your API handler.
2. **Unhandled Server Crashes:** An unhandled exception on the backend causes the application server to crash or return a default error page formatted in HTML.
3. **Authentication Redirects:** Your API request hit a protected route without a valid token, and the backend or reverse proxy redirected the request to an HTML login page.
4. **Incorrect Content-Type Headers:** The server responds with a 200 OK status code, but accidentally serves an HTML template instead of serializing the data to JSON.
5. **Proxy or Gateway Timeouts:** Nginx or a cloud load balancer times out waiting for your backend service, returning a standard HTML gateway timeout page.

## Step-by-Step Fix

When I debug this issue in a live environment, I follow a systematic checklist to isolate the root cause.

1. **Inspect the Network Tab:** Open your browser developer tools, navigate to the Network tab, and reproduce the error. Locate the failing request.
2. **Examine Response Headers:** Click on the request and check the `Content-Type` header. If it says `text/html` instead of `application/json`, you have found your source.
3. **Read the Response Body:** Switch from the Headers tab to the Preview or Response tab in your dev tools. Do not just look at the error popup in the console. Read the actual HTML being returned. It will usually contain the exact stack trace, error message, or routing failure code.
4. **Verify the URL:** Check the request URL in your code. Make sure environment variables defining your API base URL are not missing or pointing to the wrong domain.
5. **Add Safe Parsing Logic:** Update your client-side fetch wrapper to check the content type before attempting to parse the payload as JSON.

```javascript
async function safeFetch(url, options) {
  const response = await fetch(url, options);
  const contentType = response.headers.get("content-type");
  
  if (!contentType || !contentType.includes("application/json")) {
    const text = await response.text();
    throw new Error(`Expected JSON, got ${contentType}. Response body: ${text.slice(0, 100)}...`);
  }
  
  return response.json();
}
```

## Code Examples

Here is how you typically trigger the error using standard `fetch` without defensive checks:

```javascript
// Problematic code that throws the syntax error
fetch('/api/user/profile')
  .then(response => response.json()) // Fails if HTML is returned
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

Here is the robust, production-ready pattern I use across all my client-side applications to catch non-JSON responses gracefully and avoid breaking the user experience:

```javascript
// Resilient code handling unexpected responses
async function fetchUserProfile() {
  try {
    const response = await fetch('/api/user/profile');
    
    // Check if the server returned an error status code
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    const contentType = response.headers.get('content-type');
    if (contentType && contentType.indexOf('application/json') === -1) {
      throw new TypeError('Server returned non-JSON response');
    }

    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Failed to fetch profile:', error.message);
    // Handle error state in UI
  }
}
```

## Environment-Specific Notes

The manifestation of this error can vary depending on where your code is running. 

In local development, you will often see this error when your frontend development server (like Vite or Webpack Dev Server) fails to proxy API requests to your local backend. The proxy falls back to serving the index.html file for unmatched routes, resulting in the dreaded `<` token error. 

In Docker environments, misconfigured Nginx or reverse proxy routing inside containers frequently causes API requests to miss their intended upstream application service, returning default web server error pages instead.

In cloud environments such as AWS, GCP, or Azure, API gateways or serverless functions might time out or experience IAM permission blocks, returning generic HTML error documents generated by the cloud infrastructure layer.

## Frequently Asked Questions

**Why does the error mention position 0?**
The JavaScript engine attempts to parse the response string as JSON starting from the very first index (position 0). Because HTML documents start with an opening angle bracket `<` rather than a valid JSON structural token like `{` or `[`, the parser immediately halts and throws an error at that exact index.

**How can I see what the HTML actually says?**
Do not rely solely on the console error. Go to your browser developer tools, open the Network tab, click on the failed request, and select the Preview or Response tab. This will display the raw HTML content sent by the server.

**Could this happen if the API returns a 200 OK status?**
Yes. I've seen this in production when a misconfigured server returns an HTML error page or maintenance splash screen while still sending an HTTP 200 OK status code. 

**Is this error caused by Axios or native Fetch?**
It can happen with both. While Axios automatically throws errors on non-2xx status codes, it will still attempt to parse the response body if the server returns a 200 OK status with an HTML body, resulting in a similar parsing failure.

## Related Errors