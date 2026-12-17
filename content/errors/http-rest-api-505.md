# 505 HTTP Version Not Supported: HTTP/1.0 is not supported.
> Encountering a 505 HTTP Version Not Supported error means the server rejected your request protocol; this guide explains how to fix it.

## What This Error Means
When a client sends an HTTP request to a server, it specifies the protocol version in the request line, such as `GET /api/v1/status HTTP/1.0`. The 505 HTTP Version Not Supported status code indicates that the server refuses to support the major HTTP version used in that request. Specifically, when you see the message stating that `HTTP/1.0 is not supported`, the application runtime, reverse proxy, or API gateway has been configured to reject legacy HTTP/1.0 connections entirely, demanding HTTP/1.1, HTTP/2, or HTTP/3 instead.

In my experience, this is rarely an issue with modern web browsers, which naturally default to HTTP/1.1 or HTTP/2. Instead, I've seen this in production when legacy monitoring scripts, internal microservices, or misconfigured load balancers make raw socket calls using archaic hardcoded protocol strings. 

## Why It Happens
The HTTP/1.0 specification lacks modern web features like persistent connections, robust host header handling, and chunked transfer encoding. Modern API gateways, service meshes (like Istio or Linkerd), and cloud-native load balancers often disable HTTP/1.0 support to enforce security compliance, prevent connection hanging, and optimize resource utilization. 

When your client library or custom script attempts to communicate using `HTTP/1.0`, the receiving server parses the request line, identifies the unsupported version token, and immediately terminates the request lifecycle by returning a 505 response before the payload ever reaches your application business logic.

## Common Causes
- **Hardcoded HTTP Clients:** Legacy internal tools, shell scripts using `nc` (netcat) or `telnet`, or old wrapper scripts that explicitly send `HTTP/1.0` in the request header.
- **Reverse Proxy and API Gateway Configurations:** Nginx, Apache, AWS ALB, or Envoy explicitly configured to drop or reject requests older than HTTP/1.1.
- **Outdated SDKs and HTTP Libraries:** Using unmaintained third-party client libraries that default to HTTP/1.0 when fallback mechanisms fail or when TLS session resumption behaves unexpectedly.
- **Load Balancer Health Checks:** Cloud load balancers performing health probes configured with outdated protocol strings against strict backend services.

## Step-by-Step Fix
1. **Identify the offending client:** Review your API gateway access logs or load balancer metrics to pinpoint which IP address, service account, or user agent is generating the HTTP/1.0 requests.
2. **Inspect the request generation code:** Locate where the HTTP request is built in your application or script. Look for manual string formatting of the request line, such as `GET /path HTTP/1.0\r\n`.
3. **Upgrade the protocol version:** Modify the client configuration or request builder to explicitly use `HTTP/1.1` or higher. 
4. **Update underlying HTTP libraries:** If your application framework is automatically downgrading requests, check for outdated dependencies, SSL/TLS handshake failures, or proxy configurations that force protocol downgrades.
5. **Adjust gateway configurations if necessary:** If this is an internal network requirement and you must support legacy systems temporarily, update your reverse proxy configuration to accept HTTP/1.0, though upgrading the client remains the correct long-term fix.

## Code Examples
Here is how you might fix a raw Python socket connection that is accidentally hardcoded to use HTTP/1.0:

```python
import socket

def send_api_request():
    # Incorrect: Using HTTP/1.0 triggers the 505 error on modern servers
    # request = "GET /health HTTP/1.0\r\nHost: api.example.com\r\n\r\n"
    
    # Correct: Upgraded to HTTP/1.1
    request = "GET /health HTTP/1.1\r\nHost: api.example.com\r\nConnection: close\r\n\r\n"
    
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect(("api.example.com", 80))
    s.sendall(request.encode("utf-8"))
    
    response = s.recv(4096)
    print(response.decode("utf-8"))
    s.close()

if __name__ == "__main__":
    send_api_request()
```

If you are using `curl` or debugging with shell commands, ensure your flags do not force older behaviors. Modern `curl` defaults to HTTP/1.1 or HTTP/2, but legacy wrappers might manipulate this:

```bash
# Verify the HTTP version being sent using verbose mode
curl -v -X GET "https://api.example.com/v1/data"

# If testing raw HTTP/1.1 via netcat, ensure proper headers are present
printf "GET /v1/data HTTP/1.1\r\nHost: api.example.com\r\n\r\n" | nc api.example.com 80
```

## Environment-Specific Notes
- **Local Development:** When running behind tools like Docker Compose, local API gateways (like Kong or Traefik), or local emulators, you might encounter this if your local proxy enforces stricter protocol validation than your development server. Always mirror your production gateway configuration locally.
- **Cloud Environments:** Cloud providers like AWS Application Load Balancers (ALB) and Google Cloud HTTP(S) Load Balancers natively handle HTTP/1.1 and HTTP/2. However, custom EC2 instances running Nginx or Apache behind these balancers might throw a 505 if backend keepalive settings or protocol limits are misconfigured.
- **Docker Containers:** If an internal microservice running inside a containerized environment (such as Kubernetes) communicates with an external API via an outdated internal library, the container's network namespace will log these 505 errors at the egress gateway level.

## Frequently Asked Questions
**Q: Can I force my Nginx server to accept HTTP/1.0 requests to bypass this error?**
A: Yes, Nginx supports HTTP/1.0 by default for `GET`, `HEAD`, and `POST` methods, but custom configurations or restrictive security modules might strip it. However, fixing the client to use HTTP/1.1 is always the recommended engineering approach.

**Q: Why would a modern application suddenly start sending HTTP/1.0?**
A: This usually happens after an upgrade to an underlying system library, a change in a reverse proxy configuration, or when a fallback mechanism in an HTTP client library triggers due to a network timeout or TLS handshake failure.

**Q: Does HTTP/2 or HTTP/3 cause 505 errors?**
A: No. HTTP/2 and HTTP/3 use entirely different framing mechanisms at the transport layer (binary framing vs. plain text). A 505 specifically deals with the version token in textual HTTP/1.x request lines.

**Q: Is a 505 error a client-side or server-side issue?**
A: It spans both. It is triggered because the client sent an unsupported protocol version, but it is enforced because the server strictly disabled backward compatibility for that version.

## Related Errors
*(none)*