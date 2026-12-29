# Docker OOMKilled – container killed due to out of memory
> Encountering Docker OOMKilled means your container exceeded its memory limit and was terminated by the Linux kernel; this guide explains how to fix it.

## What This Error Means

When you run `docker inspect <container_id>`, seeing `"OOMKilled": true` and a exit code of `137` means the Linux kernel's Out-Of-Memory killer terminated your process. In my experience, this is one of the most abrupt failures in containerized environments because it leaves almost no application-level stack trace. The process simply vanishes mid-execution. 

Exit code 137 is a combination of 128 plus the standard termination signal SIGKILL (9). Unlike SIGTERM, SIGKILL gives your application zero time to clean up connections, flush buffers, or write crash dumps. The kernel intervenes directly when the system or container hits a hard memory boundary to preserve host stability.

## Why It Happens

Linux relies on cgroups (control groups) to manage and isolate resource usage for processes. When you assign a memory limit to a Docker container using the `--memory` flag, Docker configures the cgroup memory limit for that container's namespace. 

As your application consumes RAM—whether through heap allocation, file caching, or memory leaks—the kernel tracks the total usage against this cgroup limit. The moment allocation requests exceed the permitted threshold and swap space is either exhausted or disabled, the kernel sweeps in. It selects the process consuming the most memory within that cgroup and issues an immediate SIGKILL. 

## Common Causes

I have seen this in production when several recurring anti-patterns manifest in backend workloads:

1. **Unbounded JVM or Node.js Heap Sizes**: Languages with garbage collectors often need explicit memory boundaries. If a Node.js process defaults to its V8 heap limit without accounting for container constraints, it will happily consume memory until the kernel kills it.
2. **Memory Leaks**: A slow leak in a long-running Python or Go service that goes unnoticed in staging can exhaust container limits over several days of production traffic.
3. **Heavy Data Processing**: Loading large CSVs, running unpaginated database queries, or processing massive payloads entirely in memory during an API request spike.
4. **Missing or Misconfigured Limits**: Running containers without a `-m` or `memory` limit flag causes them to consume all available host RAM until the entire Docker host goes down or triggers a system-wide OOM kill.

## Step-by-Step Fix

When diagnosing and resolving an OOMKilled incident, follow these steps systematically:

1. **Confirm the OOM Event**
   Run the inspect command to verify that the exit code is 137 and `OOMKilled` is true.
   ```bash
   docker inspect --format='{{json .State}}' your_container_name
   ```

2. **Inspect System Kernel Logs**
   Check the host machine's system logs to see the exact memory footprint at the time of the kill.
   ```bash
   dmesg -T | grep -i oom
   ```
   Or on systemd-based hosts:
   ```bash
   journalctl -k -g "Out of memory" -n 50
   ```

3. **Analyze Current Container Memory Usage**
   Monitor live memory consumption to establish a baseline before making changes.
   ```bash
   docker stats your_container_name
   ```

4. **Adjust Container Memory Limits**
   Update your Docker run command or orchestration configuration to allocate more RAM. Ensure you test under load.
   ```bash
   docker run -d --memory="2g" --memory-swap="2g" my-backend-service:latest
   ```

5. **Tune Application Runtimes**
   Configure your application's internal memory flags (such as JVM `-Xmx` or Node.js `--max-old-space-size`) to sit safely *below* the container's hard limit, leaving room for non-heap allocations like buffers and native modules.

## Code Examples

When configuring Docker Compose or Kubernetes, explicit limits prevent unexpected container termination. Here is a production-ready snippet for Docker Compose:

```yaml
version: '3.8'

services:
  api:
    image: my-backend-service:latest
    ports:
      - "8000:8000"
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 1024M
        reservations:
          cpus: '1'
          memory: 512M
    environment:
      - NODE_OPTIONS=--max-old-space-size=768
```

For a Python application processing large batches of data, streaming chunks instead of loading everything into memory prevents OOM errors entirely:

```python
def process_large_file(file_path, chunk_size=1024 * 1024):
    # Stream the file in 1MB chunks to keep memory flat
    with open(file_path, "rb") as f:
        while True:
            chunk = f.read(chunk_size)
            if not chunk:
                break
            # Process the chunk safely without spiking RAM
            handle_chunk(chunk)
```

## Environment-Specific Notes

Local development environments often mask memory issues. On Docker Desktop for Mac or Windows, the underlying Linux virtual machine has a default global memory ceiling (often 2GB or 4GB). If you run multiple heavy microservices locally, you might hit system-wide OOM events that do not manifest identically in cloud environments where limits are enforced per-container via orchestration tools like Kubernetes or AWS ECS.

In cloud environments, cloud providers handle container orchestration differently. For instance, AWS ECS with Fargate strictly enforces the task-level memory limit. If your task exceeds its allocated memory, Fargate stops the task immediately with an `Essential container in task exited` error code. Kubernetes will evict or kill pods with an `OOMKilled` status as soon as they cross the container spec limit, triggering a restart loop if the traffic pattern or payload size remains constant.

## Frequently Asked Questions

**Q: Why does my container get killed even though `docker stats` showed it was only using 50% memory?**
A: `docker stats` calculates memory usage over an interval, whereas the kernel tracks allocations in real-time. A sudden spike—such as parsing a massive JSON payload or garbage collection overhead—can exceed the limit between polling intervals, leading to an instantaneous OOM kill.

**Q: Should I configure swap memory inside my Docker containers?**
A: In most backend microservice architectures, I recommend disabling or matching swap to the memory limit (`--memory-swap` equal to `--memory`). Allowing unlimited swap can cause your application to page to disk during high load, resulting in severe performance degradation and latency spikes rather than a clean failure.

**Q: How do I know if the host machine ran out of memory or just my container?**
A: Check `dmesg`. If the log entry specifies that a specific cgroup or container process was killed, it was an isolated container limit. If the log points to the system kernel killing arbitrary processes globally, the entire Docker host ran out of memory.

**Q: Can I catch an OOM kill inside my application code to log it gracefully?**
A: No. Because the SIGKILL signal is sent by the operating system kernel directly to the process space without passing through the application runtime, your code cannot catch or handle the termination event.

## Related Errors

*(none)*