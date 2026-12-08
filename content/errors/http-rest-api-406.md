# 406 Not Acceptable: Could not find an acceptable representation.
> Encountering a 406 Not Acceptable error means the server cannot return a response matching the format requested in your headers; this guide explains how to fix it.

## What This Error Means
In my experience troubleshooting REST APIs and microservices, the HTTP `406 Not Acceptable` status code is one of the more misunderstood responses. Unlike a `404 Not Found` or a `500 Internal Server Error`, a 406 means the server successfully processed your request, but it refuses to return the data in the format you asked for. 

During runtime, this usually happens when the client sends an explicit proactive content negotiation header—such as `Accept: application/xml`—but the underlying API endpoint is only programmed, configured, or serialized to output `application/json`. The server evaluates the request headers, determines it cannot fulfill the formatting constraints, and halts transmission by throwing the `Could not find an acceptable representation` message.

## Why It Happens
HTTP content negotiation is a mechanism where the client and server agree on the best representation of a resource. When you make an API call, you pass headers that tell the server what data types you are capable of parsing. 

The most common culprit is the `Accept` header. When this header is absent, most servers default to their preferred format, which is typically JSON. However, if your testing tool, frontend application, or downstream service injects a strict `Accept` header, the server’s serialization layer kicks in. If the framework (like Spring Boot, Express, or ASP.NET) cannot map the outgoing object to the requested media type, it rejects the payload with a 406. I've seen this in production when legacy monitoring agents or poorly configured API gateways inject default XML accept headers into endpoints that were refactored years ago to be JSON-only.

## Common Causes
- **Mismatched `Accept` Header:** The client requests a media type (e.g., `application/xml`, `text/plain`) that the server-side controller cannot produce.
- **Missing Serializer Dependencies:** In frameworks like Java Spring, the server might know how to handle JSON via Jackson, but lacks the libraries (like `jackson-dataformat-xml`) to satisfy an XML request.
- **Incorrect API Gateway Transformations:** An upstream API gateway, proxy, or load balancer modifies or injects content negotiation headers before routing the request to the backend service.
- **Overly Restrictive Produces Declarations:** The API route explicitly restricts its output format via code annotations (e.g., `@Produces("application/json")`), but the client requests a different format.
- **Browser Default Behaviors:** Modern web browsers sometimes send complex `Accept` headers containing multiple weighted media types, which can occasionally confuse poorly configured custom API endpoints.

## Step-by-Step Fix
1. **Inspect the outgoing request headers.** Use a tool like `curl` with the `-v` (verbose) flag or open your browser's Network tab to check the exact `Accept` header being sent to the server.
2. **Identify the server's supported formats.** Review the API documentation, controller code, or routing configurations to see what media types the endpoint is actually designed to return.
3. **Update the client `Accept` header.** Change the client request to match a supported format, or broaden the header to accept any format by using `Accept: */*`.
4. **Adjust server-side serialization.** If your application needs to support multiple formats, ensure the required content converters or serializers are installed and registered in your runtime environment.
5. **Test the fix.** Run a targeted request against the endpoint to verify that the server returns a `200 OK` status with the correct payload representation.

```bash
curl -X GET "https://api.example.com/v1/users/42" \
     -H "Accept: application/json" \
     -v
```

## Code Examples
To resolve this issue programmatically, you either need to fix the client-side request headers or configure your server to handle the requested representation. 

Here is how you adjust a Python requests call to ensure it explicitly asks for JSON, preventing accidental 406 errors:

```python
import requests

url = "https://api.example.com/v1/status"
headers = {
    "Accept": "application/json",
    "User-Agent": "DevOps-HealthCheck/1.0"
}

response = requests.get(url, headers=headers)

if response.status_code == 406:
    print("Server rejected the requested representation.")
else:
    print(response.json())
```

If you are managing a Java Spring Boot application that triggers this error because clients are requesting XML without the proper backing libraries, you can either explicitly configure the controller or add the missing dataformat dependency to your build configuration.

```java
@RestController
@RequestMapping("/api/data")
public class DataController {

    // Restricting or explicitly defining produces prevents ambiguity
    ResourceType getData() {
        return new ResourceType("example");
    }
}
```

## Environment-Specific Notes
When troubleshooting this error, environment discrepancies often mask the root cause. In a local development environment, your IDE or local test client might omit strict `Accept` headers, causing the API to default to JSON smoothly. However, once deployed to a containerized Docker environment or pushed behind a cloud API gateway (such as AWS API Gateway or Azure API Management), incoming requests might be rewritten. 

In Kubernetes clusters, ingress controllers and service meshes (like Istio or Linkerd) occasionally inject headers or strip transformations. If you notice 406 errors occurring exclusively in a staging or production cluster, check your ingress routing rules and API gateway policies to ensure they are not forcing unwanted content negotiation headers onto your backend pods.

## Frequently Asked Questions

**Q: Can a 406 error occur if the request body is formatted incorrectly?**
A: No. A 406 status code is strictly related to response content negotiation (what the server *sends back* based on the `Accept` header). If your request body payload is formatted incorrectly, the server will typically respond with a `400 Bad Request` or a `415 Unsupported Media Type` based on the `Content-Type` header.

**Q: How do I force my API to ignore client Accept headers entirely?**
A: Most modern web frameworks allow you to disable content negotiation. For example, in Spring MVC, you can configure `ContentNegotiationManager` to ignore the `Accept` header and rely solely on a fixed default format or path extensions.

**Q: Why does my API return 406 only when hit from a web browser?**
A: Browsers send complex, multi-value `Accept` headers that often prioritize HTML or XHTML over JSON. If your API endpoint is a pure REST service that does not return HTML representations, the server rightly rejects the browser's request with a 406.

**Q: Is a 406 error considered a client-side or server-side failure?**
A: HTTP specifications classify 4xx status codes as client-side errors, meaning the request as formulated could not be satisfied. However, in practice, it is often a contract mismatch caused by undocumented server behavior or overly restrictive backend configurations.

## Related Errors
*(none)*