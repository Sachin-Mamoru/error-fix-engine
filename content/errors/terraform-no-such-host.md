# Terraform Error: dial tcp: no such host
> Encountering dial tcp: no such host means Terraform cannot resolve the DNS name of a provider endpoint; this guide explains how to fix it.

## What This Error Means

When you run `terraform init`, `terraform plan`, or `terraform apply` and hit `dial tcp: no such host`, you are looking at a fundamental networking failure. Go, the language Terraform is written in, is attempting to open a TCP connection to a specified hostname, but the underlying operating system cannot resolve that hostname into an IP address. 

In my experience, this usually stops Terraform dead in its tracks before it can even authenticate with an API. It is not an authentication failure or a timeout; it is a basic name resolution failure.

## Why It Happens

Terraform relies heavily on external providers—such as AWS, GCP, Azure, or Kubernetes—which are downloaded from registries or communicated with via their public or private API endpoints. When your configuration specifies a hostname, whether for the Terraform Registry, a module source, or a provider endpoint override, Terraform delegates the resolution to the host system via standard C library calls or Go's native resolver. 

If your DNS servers are unreachable, the hostname is misspelled, or your network sandbox isolates you from the public internet, the lookup returns an NXDOMAIN or temporary failure status. Go catches this and wraps it in the familiar `dial tcp: no such host` error message.

## Common Causes

I have diagnosed this exact error across dozens of client environments and personal projects. The root causes generally fall into a few predictable categories:

1. **Typographical Errors:** A simple typo in a provider hostname, backend configuration, or custom module source URL.
2. **DNS Misconfiguration:** Local `/etc/resolv.conf`, corporate DNS forwarders, or VPN split-tunneling configurations failing to resolve external domains.
3. **Network Isolation:** Running Terraform inside a locked-down CI/CD runner, Docker container, or Kubernetes pod that lacks outbound internet access or internal DNS resolution.
4. **Corporate Proxies and Firewalls:** Intercepting firewalls that break TLS or corporate proxies that block standard DNS requests over port 53.
5. **VPN Disconnects:** Working remotely and having a VPN drop, leaving private registry endpoints unresolvable.

## Step-by-Step Fix

When I encounter this error in production or during local development, I follow a systematic troubleshooting workflow to isolate and resolve the issue.

### Step 1: Verify the Hostname
Check the exact error output. Look at the URL or hostname mentioned right before the error string. Open your terminal and test manual name resolution using standard command-line tools.

```bash
nslookup registry.terraform.io
dig registry.terraform.io
```

If these commands fail, your host machine cannot resolve the domain, confirming a system-level or network-level DNS issue rather than a Terraform bug.

### Step 2: Check Network and VPN Connectivity
If you are behind a corporate VPN, split-tunneling issues frequently block public registry lookups or private enterprise mirrors. Disconnect and reconnect your VPN, or test your connection without the VPN enabled to see if resolution succeeds.

### Step 3: Inspect DNS Settings inside Containers or CI/CD Runners
If this error occurs inside a Docker container, Kubernetes job, or a GitHub Actions runner, the local container network might lack proper DNS forwarding. Inspect the container's resolver configuration:

```bash
docker run --rm alpine cat /etc/resolv.conf
```

Ensure valid nameservers (like `8.8.8.8` or your corporate DNS server) are present. If you are using Docker, you may need to pass explicit DNS flags:

```bash
docker run --rm -it --dns=8.8.8.8 hashicorp/terraform:latest init
```

### Step 4: Validate Proxy and Environment Variables
If your organization routes traffic through an explicit proxy, Go requires standard environment variables to be set correctly. Ensure `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` are populated appropriately in your shell session.

```bash
export HTTPS_PROXY="http://proxy.company.com:8080"
export NO_PROXY="localhost,127.0.0.1,.internal"
```

## Code Examples

Here are examples of common configurations where misspellings or bad endpoints trigger this error, along with their corrections.

Incorrect provider endpoint or hostname:
```hcl
provider "aws" {
  region = "us-east-1"
  # Typo in custom endpoint triggers no such host
  endpoints {
    ec2 = "ec.us-east-1.amazonaws.com" 
  }
}
```

Corrected provider endpoint:
```hcl
provider "aws" {
  region = "us-east-1"
  endpoints {
    ec2 = "ec2.us-east-1.amazonaws.com"
  }
}
```

Incorrect module source URL:
```hcl
module "vpc" {
  # Missing or misspelled hostname in private registry source
  source = "app.terraform.io/my-org/vcp/aws"
  version = "1.0.0"
}
```

Corrected module source URL:
```hcl
module "vpc" {
  source = "app.terraform.io/my-org/vpc/aws"
  version = "1.0.0"
}
```

## Environment-Specific Notes

The manifestation of this error changes depending on where you execute Terraform. 

When running Terraform locally on macOS or Linux, the issue is almost always tied to Wi-Fi connectivity, local DNS caches, or VPN routing tables. Flushing the local DNS cache often clears it up quickly.

In Docker environments, the Docker daemon inherits DNS settings from the host upon startup. If you change networks (e.g., moving from home Wi-Fi to a coffee shop), the Docker daemon frequently retains stale DNS pointers until you restart the service.

In CI/CD pipelines—such as GitLab CI, Jenkins, or GitHub Actions—runners operating inside private VPC subnets require proper NAT gateways, VPC endpoints, or custom DNS resolvers configured in the runner infrastructure to reach public registries or private enterprise repositories.

## Frequently Asked Questions

**Q: Could this error be caused by an expired Terraform version?**
A: No. Version mismatches usually result in schema errors, provider incompatibility warnings, or HTTP 4xx/5xx status codes, not fundamental TCP hostname resolution failures.

**Q: Why does `ping` work while Terraform fails with `no such host`?**
A: `ping` uses ICMP and system resolvers that may behave differently than Go's native DNS resolver, or network routing policies might allow ICMP while blocking specific TCP ports or DNS queries.

**Q: How do I force Terraform to use a specific DNS server?**
A: Terraform relies entirely on the host operating system's DNS resolution stack and Go's net package. You must fix the DNS configuration of the underlying OS, container, or VM rather than configuring DNS servers directly inside Terraform files.

**Q: Is it possible that the Terraform Registry is down?**
A: While possible, a total outage of major registries like HashiCorp's is rare. If the registry is truly down, you will typically see connection timeouts (`dial tcp timeout`) rather than a `no such host` error, which strictly implies the name could not be resolved to an IP address.

## Related Errors

*(none)*