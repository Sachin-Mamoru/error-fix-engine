# requests.exceptions.ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))
> Encountering ConnectionResetError(104) means the remote server forcibly closed an established TCP connection; this guide explains how to fix it.

## What This Error Means
When you run a Python script using the `requests` library and encounter a `requests.exceptions.ConnectionError` wrapping a `ConnectionResetError(104, 'Connection reset by peer')`, it means your client successfully completed the initial TCP handshake and started transmitting data, but the remote server abruptly terminated the socket. 

Unlike a timeout where the server simply stops responding, a reset (RST packet) is an active rejection. The server is essentially telling your client to drop the connection immediately. In my experience, debugging this error requires looking past simple network drops and examining application-layer behavior, proxy configurations, and rate-limiting rules on the remote end.

## Why It Happens
The TCP `ECONNRESET` (error 104 on Linux systems) occurs at the operating system level when the remote host receives data it did not expect, or when it decides to shed load aggressively. 

From a client-side perspective using Python `requests`, your script assumes the socket is open and ready for reuse or transmission. However, state mismatches between your local network stack and the remote server cause the server to reply with a TCP RST packet instead of a graceful FIN packet. When Python's underlying `urllib3` library tries to read from or write to that dead socket, the OS throws the reset error, which `requests` catches and wraps in its custom `ConnectionError`.

## Common Causes
I've seen this in production when several specific conditions arise:
1. **Aggressive Rate Limiting / WAF Intervention:** Web Application Firewalls (like Cloudflare or AWS WAF) often drop connections instantly if they detect suspicious payloads, missing user agents, or too many requests in a short window.
2. **Keep-Alive Mismatch:** Reusing pooled connections (`requests.Session`) where the remote server has already closed its idle socket timeout. Your client tries to send a request over a stale connection.
3. **Payload Size Restrictions:** Sending an HTTP POST or PUT request with a body larger than the server or an intervening load balancer (like Nginx or an API Gateway) allows. Nginx will often close the connection immediately if a client body exceeds `client_max_body_size`.
4. **SSL/TLS Handshake Drops:** Mid-stream negotiation failures or deep packet inspection (DPI) interfering with encrypted streams.

## Step-by-Step Fix
To resolve this error systematically, follow these steps in your development or production environment:

1. **Implement Retries with Backoff:**
   Since transient network glitches or temporary server-side throttling can trigger this, use `urllib3` retry adapters via a `requests.Session` object to safely retry idempotent requests.
2. **Inspect and Increase Timeouts:**
   Ensure you are explicitly defining timeout parameters on your requests so your client does not hang indefinitely or misinterpret a slow server response as a dropped socket.
3. **Check Payload and Headers:**
   Verify that your request headers match what the API expects. Ensure you include a valid `User-Agent` and that your JSON or multipart payloads do not exceed limits enforced by intermediate proxies.
4. **Disable Connection Reuse (If Necessary):**
   If you suspect stale socket pooling, test your script without a persistent session to see if forcing a fresh TCP handshake for every request bypasses the error.

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

def create_robust_session():
    session = requests.Session()
    retries = Retry(
        total=5,
        backoff_factor=1,
        status_forcelist=[500, 502, 503, 504],
        raise_on_status=False
    )
    adapter = HTTPAdapter(max_retries=retries)
    session.mount("https://", adapter)
    session.mount("http://", adapter)
    return session
```

## Code Examples
Here is how to properly structure a request with timeouts and error handling to catch and log the connection reset cleanly without crashing your application pipeline.

```python
import requests
from requests.exceptions import ConnectionError

url = "https://api.example.com/v1/data"
headers = {"User-Agent": "DataCollectorBot/1.0"}

try:
    # Always set explicit connect and read timeouts
    response = requests.get(url, headers=headers, timeout=(3.0, 10.0))
    response.raise_for_status()
    print("Success:", response.json())
    
except ConnectionError as e:
    print(f"Network connection failed: {e}")
    # Implement fallback, alert, or logging logic here
except requests.exceptions.Timeout:
    print("The request timed out waiting for the server.")
except requests.exceptions.RequestException as e:
    print(f"An unexpected error occurred: {e}")
```

## Environment-Specific Notes
The behavior of `ConnectionResetError(104)` can vary depending on where your Python code is executing:

- **Local Development:** Usually happens due to local VPNs, corporate firewalls, or strict antivirus software inspecting local HTTPS traffic and resetting connections.
- **Docker Containers:** If your container is resource-constrained or running behind a misconfigured bridge network, packet fragmentation can lead to abrupt TCP resets during heavy payload transfers. Ensure your container's MTU (Maximum Transmission Unit) matches the host network configuration.
- **Cloud Environments (AWS ECS, Kubernetes, Lambda):** In cloud runtimes, idle connection timeouts on Application Load Balancers (ALBs) are often set to 60 seconds. If your backend service or Python script takes longer than that to process or stream data back, the ALB will forcibly reset the connection. Always tune your load balancer idle timeouts to exceed your maximum expected request duration.

## Frequently Asked Questions

**Does a ConnectionResetError mean my code is broken?**
Not necessarily. While it can indicate a malformed request body, it frequently points to external infrastructure factors like rate limiters, firewalls, or server resource exhaustion outside your direct control.

**Why does this error happen intermittently?**
Intermittent connection resets usually suggest network flakiness, round-robin load balancing where only one backend server is misconfigured, or threshold-based rate limiting that triggers only after a specific volume of traffic.

**Can I fix this by simply catching the exception and retrying immediately?**
Retrying immediately in a tight loop is an anti-pattern that can worsen server-side rate limiting. Always implement an exponential backoff strategy when retrying failed connections.

**Does using requests.Session() cause ConnectionResetError?**
`requests.Session()` pools TCP connections for performance. If a pooled connection sits idle longer than the server's keep-alive timeout, the server closes it. When your script tries to reuse that dead socket, you get a reset error. Configuring proper retry adapters mitigates this.

## Related Errors
*(none)*