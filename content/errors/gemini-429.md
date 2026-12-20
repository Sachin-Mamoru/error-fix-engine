# ResourceExhausted: 429 Quota Exceeded
> Encountering ResourceExhausted: 429 Quota Exceeded means your application has surpassed the rate limit or usage cap imposed by the Gemini API; this guide explains how to fix it.

## What This Error Means
When you hit a `ResourceExhausted: 429 Quota Exceeded` response while integrating with the Gemini API, the platform is telling you that you have made too many requests within a specific timeframe, or you have breached your maximum token allocation for the current billing cycle. 

In my experience, this typically surfaces as an unhandled exception in your backend logs, often breaking critical request-response lifecycles or background worker threads. It is a protective mechanism designed to maintain cluster stability and prevent rogue scripts from monopolizing shared resources.

## Why It Happens
Cloud infrastructure and API gateways rely on rate-limiting algorithms, most commonly token bucket or leaky bucket implementations, to control traffic flow. When your client application fires requests faster than the designated rate—or when your payload sizes exceed the per-minute token thresholds—the gateway rejects the payload instantly with HTTP status code 429. 

I've seen this in production when microservices scale horizontally and each node independently fires requests to an external API without a centralized rate limiter, quickly compounding the total request volume past the threshold.

## Common Causes
- **Free-Tier Limits:** You are operating on the Gemini free tier, which enforces strict Requests Per Minute (RPM) and Requests Per Day (RPD) caps.
- **Unbatched Loop Processing:** Your code iterates through a large dataset and sends an individual API request for every single item without a delay.
- **Large Context Windows:** Passing massive payloads (like entire codebase directories or log files) in a single request quickly exhausts your Tokens Per Minute (TPM) quota.
- **Missing Backoff Logic:** Your application retries failed requests immediately in a tight loop instead of backing off exponentially, worsening the traffic spike.

## Step-by-Step Fix
1. **Identify the exact constraint:** Check your Google Cloud console or AI Studio dashboard to see whether you are hitting RPM, TPM, or RPD limits.
2. **Implement exponential backoff:** Wrap your API calls in a retry wrapper that introduces a randomized delay before each subsequent attempt.
3. **Optimize your payloads:** Strip out unnecessary whitespace, comments, and verbose structures before sending text to the model to conserve token usage.
4. **Upgrade your tier:** If your application requirements naturally exceed free limits, transition your project to a paid pay-as-you-go billing tier.
5. **Add client-side rate limiting:** Introduce a semaphore or queue mechanism in your backend worker pool to throttle outbound requests before they leave your server.

```bash
# Example of checking your local service limits or proxying requests
curl -X POST "https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=YOUR_API_KEY" \
-H 'Content-Type: application/json' \
-d '{"contents":[{"parts":[{"text":"Diagnose network latency"}]}]}'
```

## Code Examples
Here is a robust Python snippet demonstrating how to handle `ResourceExhausted` exceptions using exponential backoff and jitter, ensuring your backend recovers gracefully without crashing.

```python
import time
import random
from google.api_core.exceptions import ResourceExhausted
import google.generativeai as genai

genai.configure(api_key="YOUR_API_KEY")
model = genai.GenerativeModel('gemini-pro')

def generate_content_with_retry(prompt, max_retries=5):
    delay = 1.0
    for attempt in range(max_retries):
        try:
            response = model.generate_content(prompt)
            return response.text
        except ResourceExhausted as e:
            if attempt == max_retries - 1:
                raise e
            
            # Exponential backoff with jitter
            sleep_time = delay * (2 ** attempt) + random.uniform(0, 1)
            print(f"Quota exceeded. Retrying in {sleep_time:.2f} seconds...")
            time.sleep(sleep_time)
            
    raise Exception("Max retries reached without success.")

# Usage
result = generate_content_with_retry("Explain distributed locking.")
print(result)
```

## Environment-Specific Notes
When deploying applications across different environments, quota management requires distinct strategies:
- **Local Development:** You will likely hit free-tier limits quickly if you run hot-reloading servers (like Vite or nodemon) that re-trigger API calls on every file save. Use environment variables to mock responses or cache output locally.
- **Docker Containers:** Containers often share a single host IP or communicate through a gateway. If you scale container replicas without a shared redis-backed rate limiter, each container will consume its own quota stream independently, accelerating total usage.
- **Cloud Functions / Serverless:** Serverless architectures scale up instantly under heavy load. A traffic spike can spin up hundreds of concurrent functions, each firing an API request simultaneously and instantly triggering a 429 cascade. Use a centralized queue service like SQS or Pub/Sub to pace requests.

## Frequently Asked Questions
**Q: What is the difference between RPM and TPM limits?**
A: RPM stands for Requests Per Minute, which counts the total number of calls you make. TPM stands for Tokens Per Minute, which measures the volume of input and output text processed. You can hit a TPM limit even with low RPM if your prompts are exceptionally long.

**Q: Can I increase my free-tier quota?**
A: No. Free-tier allocations are hard limits set by the platform. The only way to increase your capacity is to link a billing account and move to the paid tier.

**Q: Why does my code fail immediately even with a low request volume?**
A: Check if you are accidentally executing API calls inside a nested loop or a recursive function. A single user action might inadvertently trigger dozens of parallel background requests.

**Q: Does the SDK handle retries automatically?**
A: Standard client libraries handle transient network errors (like 503 Service Unavailable), but they generally do not retry 429 Resource Exhausted errors by default because doing so without backoff could exacerbate platform congestion. You must implement custom retry logic for rate limits.

## Related Errors