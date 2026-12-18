# requests.exceptions.ConnectTimeout: HTTPSConnectionPool(...) Connection to host timed out.
> Encountering requests.exceptions.ConnectTimeout means the Python client failed to establish a TCP connection to the remote server within the allotted time; this guide explains how to fix it.

## What This Error Means

When you see a `requests.exceptions.ConnectTimeout` while using the Python `requests` library, it tells you that the client attempted to reach a remote server over HTTPS, but the initial TCP handshake (or the subsequent TLS handshake) took longer than the configured timeout threshold. 

In my experience, this is distinct from a `ReadTimeout`. A connect timeout means your script couldn't even start talking to the server. The packet left your machine or container, but the target server never acknowledged the connection request, or an intermediary network device dropped the packet entirely.

## Why It Happens

The Python `requests` library defaults to blocking indefinitely on network calls if no timeout parameter is set. However, when explicit timeouts are defined—or when underlying system defaults kick in—the library raises this exception to prevent your application threads from hanging forever. 

I've seen this in production when deploying services into strict cloud VPCs where egress traffic rules block outbound HTTPS requests to external third-party APIs. It also frequently occurs during sudden DNS resolution spikes, severe network congestion, or when hitting a remote API that is completely down or heavily rate-limiting incoming TCP connections.

## Common Causes

1. **Missing or overly aggressive firewall rules:** Outbound network traffic on port 443 is blocked by a security group, network ACL, or local firewall.
2. **DNS resolution failures:** The domain name resolves slowly or fails entirely, eating up the connection window before a socket can even be opened.
3. **Misconfigured proxies:** Corporate HTTP/HTTPS proxies are dropping the tunnel request or failing to authenticate the client.
4. **Target server downtime:** The remote API endpoint is down, overloaded, or crashing under heavy load.
5. **Inadequate default timeouts:** The default timeout set in your code is too short for a reliable handshake over a wide-area network.

## Step-by-Step Fix

1. **Verify network connectivity and routing.** 
   Before changing code, test if your host can actually reach the target destination from the command line. Use `curl` or `nc` to isolate whether it is a code issue or an infrastructure issue.
   ```bash
   curl -Iv https://api.example.com/v1/resource
   ```

2. **Inspect your timeout configuration.**
   Ensure you are passing a tuple timeout or a sufficiently high float value if you are calling endpoints across high-latency networks. A tuple allows you to specify separate connect and read timeouts.
   ```python
   import requests

   # (connect_timeout, read_timeout)
   response = requests.get('https://api.example.com/data', timeout=(5.0, 30.0))
   ```

3. **Check cloud VPC and security group egress rules.**
   If this is happening inside AWS, GCP, or Azure, verify that your instances or serverless functions have proper NAT gateway configurations or internet gateways attached to allow outbound traffic on port 443.

4. **Test DNS resolution from the runtime environment.**
   Sometimes the delay happens entirely during DNS lookup. Run an `nslookup` or `dig` command from inside your application container to verify resolution times.
   ```bash
   nslookup api.example.com
   ```

## Code Examples

Here is how to properly handle the exception in your Python codebase with a clean try-except block and custom retry logic using urllib3 adapters if necessary.

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

def fetch_data_with_retries(url):
    session = requests.Session()
    
    # Configure retries for connection timeouts
    retries = Retry(
        total=3,
        backoff_factor=1,
        status_forcelist=[500, 502, 503, 504],
        raise_on_status=False
    )
    session.mount("https://", HTTPAdapter(max_retries=retries))

    try:
        # 3.0 seconds for connection, 10.0 seconds for reading response
        response = session.get(url, timeout=(3.0, 10.0))
        response.raise_for_status()
        return response.json()
        
    except requests.exceptions.ConnectTimeout:
        print(f"Connection timed out while trying to reach {url}")
        # Implement fallback or alert monitoring here
        raise
    except requests.exceptions.RequestException as e:
        print(f"An unexpected error occurred: {e}")
        raise
```

## Environment-Specific Notes

When running Python applications in different environments, the root cause of a connect timeout often changes:

- **Local Development:** Usually caused by local VPN software intercepting traffic, corporate proxy configurations blocking external APIs, or simple typos in the target URL.
- **Docker Containers:** Containers often lack default DNS configurations or external network routes if bridges are misconfigured. Ensure your container has proper DNS servers (like `8.8.8.8` or internal corporate DNS) explicitly passed or inherited.
- **Cloud Environments (AWS ECS, Lambda, Kubernetes):** In cloud architectures, this error almost always points to a missing NAT Gateway for private subnets, or overly restrictive Security Groups and Network Policies blocking outbound traffic to external endpoints.

## Frequently Asked Questions

**Q: What is the difference between ConnectTimeout and ReadTimeout?**
**A:** A `ConnectTimeout` occurs when the client cannot establish the initial TCP connection to the server. A `ReadTimeout` occurs after the connection is successfully established, but the server takes too long to send back any data.

**Q: How do I set a global timeout for all requests in my application?**
**A:** The `requests` library does not provide a native global timeout setting out of the box. To enforce this, I typically subclass `requests.Session` and override the `request` method to inject a default tuple timeout whenever a timeout parameter is omitted by the caller.

**Q: Is it safe to automatically retry on a ConnectTimeout?**
**A:** Generally yes, provided you use an exponential backoff factor. However, ensure the remote API is idempotent, especially if the request involves state-changing operations like POST or PUT.

**Q: Why does my script time out only during peak traffic hours?**
**A:** This usually indicates network saturation, DNS bottlenecking, or the remote server hitting its max connection concurrency limits, causing it to drop incoming TCP SYN packets.

## Related Errors