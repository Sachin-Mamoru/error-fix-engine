# CURL error 7: Failed to connect to host port 80: Connection refused
> Encountering CURL error 7 means the client cannot establish a TCP connection to the target server; this guide explains how to fix it.

## What This Error Means
When you run a cURL command and receive `CURL error 7: Failed to connect to host port 80: Connection refused`, it means that your local machine successfully resolved the domain name (if applicable) and reached out to the target IP address on port 80, but the remote host actively rejected the connection attempt. 

In my experience as a Platform Reliability Engineer, this is strictly a transport-layer issue. Unlike timeout errors where packets are dropped silently by a firewall, a "connection refused" response means the target machine received your TCP SYN packet and explicitly replied with a TCP RST (reset) packet. This tells us definitively that something is listening at the network routing level, but the specific port you are targeting is not open or not accepting traffic.

## Why It Happens
This error happens when the TCP three-way handshake fails because the operating system on the receiving end has no active socket listening on the requested port—in this case, port 80 (HTTP). 

I've seen this in production when developers attempt to hit a service that has crashed, has not yet started, or is bound to a completely different port. It can also occur due to misconfigured security groups, local firewalls, or incorrect IP routing within containerized environments. The client side (your cURL command) is functioning correctly; it is simply reporting that the destination refused to talk on that port.

## Common Causes
- **Service is Down:** The web server or application daemon (such as Nginx, Apache, or Node.js) is not running on the target machine.
- **Wrong Port Specified:** The application is running, but on a non-standard port (like 3000, 8080, or 443 for HTTPS) while you explicitly requested port 80.
- **Firewall or Security Group Rules:** Local iptables, cloud security groups, or network ACLs are explicitly blocking inbound traffic on port 80.
- **Localhost vs. Container Isolation:** Inside Docker or Kubernetes networks, using `localhost` points to the container itself rather than the host machine or a sibling container.
- **Binding to Loopback Only:** The service is running, but it is bound exclusively to `127.0.0.1`, preventing external or bridged network interfaces from accessing it.

## Step-by-Step Fix

1. **Verify if the service is actually running**
   Log into the target server (if you have access) and check the process list or service status. For systemd-based Linux distributions, run:
   ```bash
   sudo systemctl status nginx
   ```
   If the service is stopped, start it using `sudo systemctl start nginx`.

2. **Check listening ports on the server**
   Confirm that the application is listening on port 80 and bound to the correct network interface (`0.0.0.0` or the specific external IP) rather than just `127.0.0.1`.
   ```bash
   sudo ss -tulpn | grep :80
   ```
   If you see nothing, or if it shows binding to `127.0.0.1:80` while you are trying to access it externally, reconfigure your application's binding settings.

3. **Test basic network reachability**
   Use `nc` (netcat) or `telnet` to check if the port is reachable from your client machine:
   ```bash
   nc -zv your-server-ip 80
   ```
   If netcat returns "Connection refused", the network path is clear, but the server application is absent or rejecting the handshake.

4. **Inspect firewall and security groups**
   Check your cloud provider's firewall rules (AWS Security Groups, GCP Firewall Rules, Azure Network Security Groups) to ensure inbound traffic on TCP port 80 is allowed. Also check local firewalls:
   ```bash
   sudo ufw status
   ```

5. **Correct the port or protocol**
   If the server only accepts secure traffic, hitting port 80 will fail. Switch your cURL request to use HTTPS and port 443:
   ```bash
   curl -I https://your-domain.com
   ```

## Code Examples

Here are a few concise, copy-paste ready examples of how to debug and work around connection issues using cURL and networking tools.

Verbose debugging with cURL to inspect connection steps:
```bash
curl -v http://localhost/
```

Testing connection with Python to verify if the port is reachable programmatically:
```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
result = sock.connect_ex(('127.0.0.1', 80))

if result == 0:
    print("Port 80 is open and accepting connections.")
else:
    print(f"Connection failed with error code: {result}")

sock.close()
```

Using netcat to quickly spin up a temporary listener for testing:
```bash
nc -l 80
```

## Environment-Specific Notes

The manifestation of CURL error 7 varies significantly depending on where your code runs:

- **Local Development:** When developing locally, developers often switch between `localhost` and `127.0.0.1`. Ensure that your local application server is configured to accept connections from the interface you are calling.
- **Docker Environments:** If your cURL command runs inside a Docker container and tries to reach a service running on the host machine, `localhost` will fail with a connection refused error. You must use `host.docker.internal` on Docker Desktop, or the specific bridge gateway IP address on Linux.
- **Kubernetes Clusters:** Within Kubernetes, Pod-to-Pod communication relies on correct Service definitions and ClusterIPs. If you receive error 7 inside a cluster, verify that your Kubernetes Service has matching selector labels and that the target Pod is fully ready and passing its liveness probes.
- **Cloud Infrastructure:** Cloud environments frequently drop unencrypted HTTP traffic on port 80 by default, redirecting traffic to HTTPS on port 443. If a load balancer or reverse proxy is misconfigured, backend instances may return connection refused errors to the edge router.

## Frequently Asked Questions

**Q: Does CURL error 7 mean my DNS lookup failed?**
A: No. DNS resolution failures result in a different error code, typically `CURL error 6: Could not resolve host`. Error 7 means DNS succeeded, an IP was reached, but the TCP handshake was rejected.

**Q: Why do I get connection refused on port 80 when I can ping the server?**
A: Ping uses ICMP packets, which operate at Layer 3 (Network Layer). cURL uses TCP, which operates at Layer 4 (Transport Layer). A server can successfully respond to ICMP pings while having no web server running on port 80.

**Q: How can I check if a port is closed versus blocked by a firewall?**
A: A closed port responds immediately with a TCP RST packet, triggering the "Connection refused" error. A firewall configured to drop packets will typically cause cURL to hang until a timeout occurs (`CURL error 28`).

**Q: Can I use cURL to test a port other than 80 or 443?**
A: Yes. You can explicitly specify any port in the URL scheme, such as `curl http://example.com:8080/api`.

## Related Errors
*(none)*