# PostgreSQL FATAL: remaining connection slots are reserved
> Encountering PostgreSQL FATAL remaining connection slots are reserved means your database has hit its max_connections limit; this guide explains how to fix it.

## What This Error Means
When you run into the `FATAL: remaining connection slots are reserved` error in PostgreSQL, it means your database instance has reached the absolute ceiling defined by the `max_connections` parameter. Furthermore, the remaining available slots are specifically withheld for superusers or roles with the `BYPASSRLS` attribute. 

When normal application traffic attempts to connect and hits this wall, PostgreSQL rejects the incoming connection entirely. In my experience, this usually happens suddenly during a traffic spike, a deployment rollout, or when a connection pooler fails. Applications hang, health checks fail, and your monitoring tools light up. You need to clear the bottleneck quickly and then address the root cause to prevent it from happening again.

## Why It Happens
PostgreSQL allocates a fixed amount of memory and process slots for incoming connections when it starts up. The `max_connections` setting dictates this hard limit. 

By default, PostgreSQL also reserves a small buffer of connection slots via the `superuser_reserved_connections` parameter (usually set to 3). These reserved slots are strictly kept open so that a database administrator can log in via a superuser account, even when the database is completely saturated by normal traffic. If your application connections—or leaking connection handles—consume every single slot up to `max_connections`, any new connection attempt from a standard user fails with this specific fatal error.

## Common Causes
I have seen this in production when several specific architectural or configuration anti-patterns occur:

1. **Lack of Connection Pooling:** Applications spawn a new database connection for every incoming HTTP request or background job without properly closing them.
2. **Under-provisioned `max_connections`:** The default PostgreSQL configuration ships with `max_connections = 100`, which is far too low for modern web applications or microservice architectures.
3. **Connection Leaks:** Application code opens a database transaction or connection inside a try-catch block, but an exception occurs before the connection is returned to the pool, leading to orphaned backends.
4. **Scaling Out Microservices:** Adding more instances of your backend service linearly increases connection counts. If 10 instances each use a pool of 20 connections, you immediately need 200 slots.
5. **Hung Queries and Idle-in-Transaction Sessions:** Long-running queries or idle sessions holding open transactions prevent PostgreSQL from reclaiming connection memory and slots.

## Step-by-Step Fix
When this error hits your production environment, follow these steps to recover and stabilize the system.

1. **Access the database as a superuser**
   Because regular users are locked out by this error, you must use your superuser or admin credentials to bypass the block using the reserved slots.
   ```bash
   psql -h your-database-host -U postgres -d your_database_name
   ```

2. **Identify current connection usage and culprits**
   Run a query to inspect active connections, their states, and which applications or users are consuming them.
   ```sql
   SELECT usename, datname, client_addr, state, count(*) 
   FROM pg_stat_activity 
   GROUP BY usename, datname, client_addr, state 
   ORDER BY count(*) DESC;
   ```

3. **Terminate idle or stuck connections**
   If you find runaway processes or leaked connections from a dead deployment, terminate them selectively to free up slots immediately.
   ```sql
   SELECT pg_terminate_backend(pid) 
   FROM pg_stat_activity 
   WHERE state = 'idle in transaction' 
     AND query_start < NOW() - INTERVAL '10 minutes';
   ```

4. **Temporarily increase max_connections (Requires Restart)**
   If your server has sufficient RAM, increase `max_connections` in your `postgresql.conf` file. Note that each connection consumes shared memory and RAM, so do not raise this infinitely.
   ```text
   max_connections = 300
   ```

5. **Restart the PostgreSQL service**
   If editing the configuration file, restart the database engine to apply the new limit.
   ```bash
   sudo systemctl restart postgresql
   ```

## Code Examples
To prevent connection exhaustion in your application tier, ensure you are utilizing a robust connection pooler like PgBouncer or configuring your application's internal pool correctly. 

Here is an example of properly configuring a connection pool in a Node.js application using `pg`:

```javascript
const { Pool } = require('pg');

const pool = new Pool({
  host: 'localhost',
  database: 'production_db',
  user: 'app_user',
  password: process.env.DB_PASSWORD,
  max: 20,              // Limit connections per application instance
  idleTimeoutMillis: 30000, // Close idle clients after 30 seconds
  connectionTimeoutMillis: 2000, // Return an error after 2 seconds if connection could not be established
});

pool.on('error', (err, client) => {
  console.error('Unexpected error on idle client', err);
  process.exit(-1);
});

module.exports = {
  query: (text, params) => pool.query(text, params),
};
```

And here is a quick Python snippet using SQLAlchemy to ensure connection pooling and overflow management are configured correctly:

```python
from sqlalchemy import create_engine

# Configure pool size and max overflow to prevent exhausting PostgreSQL limits
engine = create_engine(
    "postgresql://app_user:password@localhost/production_db",
    pool_size=15,
    max_overflow=5,
    pool_timeout=30,
    pool_recycle=1800
)

connection = engine.connect()
# Perform operations...
connection.close()
```

## Environment-Specific Notes
The way you handle this error varies depending on your hosting environment. 

In local development, you rarely hit this error unless you are running multiple local containers or test suites concurrently. Simply bumping `max_connections` in your local `postgresql.conf` usually solves it.

In Docker environments, remember that your application containers and database container share the same Docker network. If you run multiple web containers without shared pooling, they scale past the default PostgreSQL limit instantly. You should deploy PgBouncer as a sidecar container or a standalone proxy layer between your app containers and PostgreSQL.

In managed cloud environments (such as AWS RDS, Google Cloud SQL, or Azure Database for PostgreSQL), modifying `max_connections` is tied directly to your instance tier and available RAM. If you scale up your instance memory, the cloud provider automatically scales your maximum allowable connections. However, relying solely on scaling instance sizes is an expensive anti-pattern. Instead, implement a connection pooler like PgBouncer on an intermediary proxy layer or inside your application framework.

## Frequently Asked Questions

**Q: Can I change max_connections without restarting PostgreSQL?**
A: No. `max_connections` is a static parameter in PostgreSQL. Changing it requires a full restart of the database service, which will drop all existing active connections. Plan this maintenance window carefully.

**Q: How many max_connections should I configure?**
A: It depends entirely on your available RAM and CPU. Each connection consumes roughly 2MB to 10MB of memory depending on work_mem and query complexity. If you set `max_connections` too high, your server will run out of RAM, trigger the Linux Out-Of-Memory (OOM) killer, and crash the database.

**Q: What is the purpose of superuser_reserved_connections?**
A: This setting reserves a set number of connection slots exclusively for administrative superusers. If your application exhausts all available normal connection slots, an admin can still log in using a superuser account to investigate issues and terminate stuck sessions.

**Q: Why does my application leak connections?**
A: Connection leaks typically happen when application code opens a connection or transaction but fails to execute a `close()` or `release()` statement inside a `finally` block or context manager when an exception interrupts execution.

## Related Errors
*(none)*