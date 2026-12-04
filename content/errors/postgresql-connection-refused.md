# PostgreSQL: connection refused – could not connect to server
> Encountering PostgreSQL connection refused means your client application cannot establish a network socket with the database instance; this guide explains how to fix it.

## What This Error Means
When you run a psql command or fire up your web application and see `psql: error: connection to server on socket "/var/run/postgresql/.s.PGSQL.5432": Connection refused`, it means the operating system actively rejected the connection attempt. 

In my experience, this is fundamentally different from a connection timeout. A timeout implies something is dropping packets silently or a firewall is blackholing traffic. A "connection refused" message means the target host received your packet on the specified port, but no process was listening on that port, or the listener explicitly denied the connection configuration.

## Why It Happens
PostgreSQL runs as a daemon service that must be actively running, bound to the correct network interface, and configured to accept incoming authentication requests. If the database process crashes, is never started, or listens exclusively on a local Unix domain socket while your app tries to reach it over TCP/IP, the kernel immediately throws back a connection refused error.

## Common Causes
I've seen this in production when deployments or unexpected reboots leave the database unstarted. The most frequent triggers include:
- The PostgreSQL service is simply stopped or crashed.
- The application is trying to connect via TCP/IP (localhost:5432), but PostgreSQL is only listening on Unix sockets.
- The port configuration (`port` in `postgresql.conf`) has been changed from the default `5432`.
- A local firewall (like UFW or firewalld) or cloud security group is blocking the traffic.
- The `listen_addresses` parameter in `postgresql.conf` is restricted to internal loopback (`localhost`), preventing external or containerized access.

## Step-by-Step Fix
Follow these sequential troubleshooting steps to isolate and resolve the issue.

1. **Check if the PostgreSQL service is running**
   Verify the status of the database daemon using your system's service manager.
   ```bash
   sudo systemctl status postgresql
   ```
   If it is stopped, start it immediately:
   ```bash
   sudo systemctl start postgresql
   ```

2. **Verify listening ports and network interfaces**
   Confirm that PostgreSQL is actually bound to the expected port (default 5432).
   ```bash
   sudo ss -nltp | grep postgres
   ```
   If no output returns, the database process is not listening. If it shows `127.0.0.1:5432`, it will only accept local connections.

3. **Inspect configuration files**
   Open your `postgresql.conf` file (usually located in `/etc/postgresql/{version}/main/postgresql.conf` on Ubuntu/Debian or `/var/lib/pgsql/data/` on RHEL/CentOS). Look for these parameters:
   ```text
   listen_addresses = '*'          # Or specific IP addresses
   port = 5432
   ```
   If you change `listen_addresses`, you must restart the service: `sudo systemctl restart postgresql`.

4. **Review client connection strings**
   Ensure your application environment variables match the server reality. If your app connects via Docker bridge networks, `localhost` refers to the container itself, not the host machine. Use the correct service name or bridge gateway IP.

5. **Test socket vs TCP connectivity**
   Force psql to use TCP instead of a local socket to test network stack behavior:
   ```bash
   psql -h 127.0.0.1 -U postgres
   ```

## Code Examples
Here are concise, production-ready snippets to handle connections safely and debug effectively in code and shell environments.

**Bash Connection Diagnostic Script**
```bash
#!/usr/bin/env bash
HOST="127.0.0.1"
PORT="5432"

nc -zvw3 $HOST $PORT
if [ $? -eq 0 ]; then
  echo "Port $PORT is open and accepting connections."
else
  echo "Connection refused or port closed."
fi
```

**Python Connection Retry Pattern**
```python
import time
import psycopg2
from psycopg2 import OperationalError

def connect_with_retry():
    while True:
        try:
            conn = psycopg2.connect(
                dbname="mydb",
                user="myuser",
                password="mypassword",
                host="127.0.0.1",
                port="5432"
            )
            print("Successfully connected to PostgreSQL!")
            return conn
        except OperationalError as e:
            print(f"Connection failed: {e}. Retrying in 3 seconds...")
            time.sleep(3)

if __name__ == "__main__":
    connection = connect_with_retry()
```

## Environment-Specific Notes
Troubleshooting varies significantly depending on your hosting tier:

- **Local Development:** On macOS or Linux desktops, PostgreSQL is often installed via Homebrew or apt. If you encounter connection refused errors after a reboot, you likely need to run `brew services start postgresql` or ensure background auto-start is configured.
- **Docker and Kubernetes:** In containerized environments, "connection refused" almost always points to a networking misconfiguration. If your Node.js or Python container tries to hit `localhost:5432`, it fails because the database lives in a separate container. You must use the Docker Compose service name (e.g., `postgres://user:pass@db:5432/dbname`) or the Kubernetes service DNS. Furthermore, ensure the database container has finished its initialization scripts before your application container starts.
- **Cloud Managed Services (AWS RDS, Google Cloud SQL):** When connecting to managed databases, connection refused is rare unless you are behind a strict corporate VPN or corporate proxy. More commonly, you will see timeouts. If you *do* get connection refused, verify that your client IP is whitelisted in the database security group or VPC ingress rules, and confirm you are using the correct endpoint URL rather than an internal IP.

## Frequently Asked Questions

**Q: Why does psql work when I run it locally, but my web app fails with connection refused?**
A: Local psql commands often default to connecting via a Unix domain socket located at `/var/run/postgresql/.s.PGSQL.5432`. Your web application, however, might be attempting a TCP/IP connection to `127.0.0.1:5432`. If TCP/IP is disabled or misconfigured in `postgresql.conf` or `pg_hba.conf`, the socket succeeds while the TCP connection is refused.

**Q: How do I know if my firewall is blocking PostgreSQL?**
A: If a local port scan using `nmap` or `nc -zv` shows the port as closed or filtered while the PostgreSQL process is confirmed running, a firewall is likely interfering. On Ubuntu, check `sudo ufw status`. If active, ensure port 5432 is allowed: `sudo ufw allow 5432/tcp`.

**Q: Can I change the default PostgreSQL port to avoid conflicts?**
A: Yes. Edit the `port` directive in `postgresql.conf`, restart the service, and ensure your client applications update their connection strings accordingly. Note that client tools will no longer connect without an explicit port flag (`-p` in psql or the port parameter in connection URIs).

**Q: What does the pg_hba.conf file have to do with connection refused errors?**
A: Strictly speaking, `pg_hba.conf` handles client authentication rules (who can log in and how). However, overly restrictive rules usually result in authentication failures ("password authentication failed" or "peer authentication failed"). If you see a hard "connection refused" before even reaching authentication, the issue sits at the network socket or service layer, not `pg_hba.conf`.

## Related Errors