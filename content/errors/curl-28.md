# CURL error 28: Operation timed out after X milliseconds
> Encountering CURL error 28 means your HTTP client gave up waiting for a response; this guide explains how to fix it.

## What This Error Means
When you run a command-line request or execute an API call through cURL and receive `CURL error 28: Operation timed out after X milliseconds`, it simply means the underlying network operation exceeded the allotted time limit before it could finish. In my experience, this usually points to an unresponsive remote server, an overly restrictive timeout threshold in your configuration, or a bottleneck sitting somewhere in your network path. 

cURL has built-in safety mechanisms to prevent processes from hanging indefinitely if a remote host goes dark. When the clock runs out, cURL aborts the transfer and throws error 28. The exact millisecond value displayed in the error message depends on either your custom configuration or cURL's default limits.

## Why It Happens
At a fundamental level, cURL stops waiting because the time elapsed since the connection attempt started has breached the maximum threshold allowed. I've seen this in production when deploying codebases to new cloud environments where egress rules block outbound traffic, or when an external third-party webhook provider experiences severe degradation. 

The timeout can occur during two distinct phases of the request lifecycle: the connection phase (TCP handshake or SSL negotiation) or the data transfer phase (waiting for the server to generate and return the response body). Understanding which phase is failing is critical to resolving the root cause.

## Common Causes
- **Underpowered or overloaded remote servers:** The destination server is taking too long to query a database or process heavy business logic, resulting in slow Time to First Byte (TTFB).
- **Aggressive default timeouts:** Using default cURL timeout values that are too short for heavy payloads or slow API endpoints.
- **Firewall and network routing issues:** Stateful firewalls dropping silent packets, or faulty DNS resolution causing connection stalls.
- **VPN and proxy interference:** Local corporate VPNs or HTTP proxies adding latency or dropping packets mid-transit.
- **Resource exhaustion:** The local client machine running out of available ephemeral ports or suffering from high CPU utilization.

## Step-by-Step Fix

1. **Increase the timeout thresholds**
   If you know the remote endpoint is naturally slow, increase cURL's maximum time limit using the `--max-time` flag, or split connection and transfer timeouts using `--connect-timeout`.
   ```bash
   curl --max-time 30 https://api.example.com/v1/data
   ```

2. **Test network connectivity with verbose mode**
   Run your cURL command with `-v` (verbose) or `--trace-ascii` to pinpoint exactly where the operation hangs.
   ```bash
   curl -v https://api.example.com/v1/data
   ```
   Look at the output to see if it stalls during `Connected to...` or right after sending the HTTP request headers.

3. **Check DNS resolution**
   Sometimes error 28 masks a slow or failing DNS lookup. Test direct IP connectivity if possible, or bypass local DNS caching issues.
   ```bash
   curl --resolve api.example.com:443:192.0.2.1 https://api.example.com/v1/data
   ```

4. **Inspect intermediate firewalls and proxies**
   Verify that your local environment or cloud provider is not blocking outbound traffic on ports 80 and 443. Check if an environment-level HTTP proxy variable (`http_proxy` or `https_proxy`) is misconfigured.

5. **Optimize the server-side application**
   If the network path is healthy, shift your focus to the backend. Review server error logs, database query performance, and application worker pools to find out why the response is delayed.

## Code Examples

Here is how to adjust timeout parameters when using cURL programmatically in different languages.

**PHP (cURL extension):**
```php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, "https://api.example.com/v1/data");
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
// Set connection timeout to 10 seconds
curl_setopt($ch, CURLOPT_CONNECTTIMEOUT, 10);
// Set overall maximum execution timeout to 30 seconds
curl_setopt($ch, CURLOPT_TIMEOUT, 30);
$response = curl_exec($ch);
if(curl_errno($ch)){
    echo 'Curl error: ' . curl_error($ch);
}
curl_close($ch);
```

**Python (Requests library, which wraps underlying socket/cURL behaviors):**
```python
import requests
from requests.exceptions import Timeout

try:
    # Tuple format: (connect timeout, read timeout)
    response = requests.get("https://api.example.com/v1/data", timeout=(5.0, 25.0))
    response.raise_for_status()
    print(response.json())
except Timeout:
    print("The request timed out while waiting for the server.")
except requests.exceptions.RequestException as e:
    print(f"An error occurred: {e}")
```

## Environment-Specific Notes
When working inside Docker containers, CURL error 28 frequently pops up due to bridge network misconfigurations or restricted outbound DNS forwarding. Ensure your container has proper network access to the host or external internet. In cloud environments like AWS, Google Cloud, or Azure, verify that your Security Groups, Network ACLs, and NAT Gateways permit outbound traffic to the target external ports. In local development environments, corporate VPN software often intercepts and drops SSL handshakes, triggering immediate connection timeouts. Disabling the VPN temporarily is a reliable way to isolate this variable.

## Frequently Asked Questions

**What is the default cURL timeout?**
By default, cURL has no timeout (`0`) for data transfers, meaning it will wait indefinitely. However, underlying operating systems or wrapper languages often enforce their own default limits, such as 30 or 60 seconds.

**Is CURL error 28 caused by the client or the server?**
It is typically a symptom of communication failure between both. The client initiates the abort because the server failed to respond within the designated window. The root cause could be a slow server, or an overly impatient client configuration.

**How do I separate connection timeouts from transfer timeouts?**
Use `--connect-timeout` to limit how long cURL spends trying to establish the initial TCP connection, and `--max-time` to limit the total duration of the entire operation including data transfer.

**Can a DNS issue trigger error 28?**
Yes. If the local resolver hangs or takes too long to return an IP address for the target hostname, cURL's internal timer runs out before the HTTP request even begins.

## Related Errors
*(none)*