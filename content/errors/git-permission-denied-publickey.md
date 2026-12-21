# Git error: Permission denied (publickey)
> Encountering the Git permission denied error means your SSH handshake was rejected by the remote server; this guide explains how to fix it.

## What This Error Means

When you run a command like `git push` or `git pull` over SSH, Git attempts to authenticate your local machine with the remote repository host (such as GitHub, GitLab, or Bitbucket) using a cryptographic public-key pair. The `Permission denied (publickey)` error means the remote server received your connection request, checked its authorized keys, and found no cryptographic match for the key your local SSH client presented. 

In my experience, this is one of the most frequent friction points for developers setting up a new workstation, onboarding to a team, or rotating infrastructure credentials. The connection fails at the transport layer before Git even evaluates your repository permissions.

## Why It Happens

The SSH protocol relies on mutual trust. You hold a private key securely on your machine, and you upload the corresponding public key to your remote provider account. When you interact with a repository via an SSH URL (e.g., `git@github.com:username/repo.git`), your local SSH client negotiates the handshake by signing a challenge with your private key. 

This error happens when the remote host's `authorized_keys` file does not contain your public key, your local SSH agent cannot locate your private key, or the SSH configuration is pointing to the wrong identity file. 

## Common Causes

1. **Missing SSH Key:** You have not generated an SSH key pair on your current machine.
2. **Key Not Added to the SSH Agent:** The key exists on your disk, but the `ssh-agent` daemon is not loading it into memory.
3. **PublicKey Not Registered on the Remote:** The public key has been generated, but you forgot to paste it into your GitHub, GitLab, or Bitbucket settings.
4. **Incorrect Key Permissions:** The private key file permissions on your local machine are too open (e.g., world-readable), causing the SSH client to reject it automatically for security reasons.
5. **Wrong Remote URL:** Your local Git repository is configured to use an HTTPS URL instead of SSH, or vice versa, leading to mismatched credential requests.

## Step-by-Step Fix

Follow these steps to systematically diagnose and resolve the public key rejection.

### Step 1: Check for Existing SSH Keys
Open your terminal and check your local `.ssh` directory to see if a key already exists.

```bash
ls -la ~/.ssh
```

Look for files named `id_rsa`, `id_ed25519`, or similar pairs. If you do not see any files, or if this is a fresh machine, proceed to Step 2. If you do see keys, skip to Step 3.

### Step 2: Generate a New SSH Key
If you do not have an SSH key, generate a secure Ed25519 key pair. Replace the email placeholder with your actual address.

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Press Enter to accept the default file location, and optionally set a secure passphrase.

### Step 3: Start the SSH Agent and Add Your Key
Ensure the background SSH agent is running and load your private key into it.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

If you use macOS Sierra or later, you may need to update your `~/.ssh/config` file to automatically load keys into the keychain.

### Step 4: Copy Your Public Key to Clipboard
Display your public key content and copy it to your system clipboard.

```bash
cat ~/.ssh/id_ed25519.pub
```

Highlight the output starting with `ssh-ed25519` and ending with your email address, then copy it.

### Step 5: Add the Public Key to Your Remote Provider
Log into your remote Git hosting provider (GitHub, GitLab, Bitbucket), navigate to your account settings, locate the SSH and GPG keys section, and paste your public key with a descriptive title matching your machine.

### Step 6: Test the Connection
Verify that the remote host recognizes your key by running an authenticated SSH test command.

```bash
ssh -T git@github.com
```

Type `yes` if prompted about host authenticity. A successful connection returns a greeting welcoming you by your username, even if shell access is disabled.

## Code Examples

Here are concise, copy-paste ready snippets for fixing common edge cases during this troubleshooting process.

Fixing overly permissive local private key file permissions (often required on Linux and macOS):
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Configuring a custom SSH host block in `~/.ssh/config` when managing multiple accounts or enterprise servers:
```text
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_work_ed25519

Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_personal_ed25519
```

Switching an existing local Git repository from HTTPS to SSH transport:
```bash
git remote set-url origin git@github.com:username/repository.git
git remote -v
```

## Environment-Specific Notes

In my experience, environment boundaries often introduce subtle variations of this error. 

When working inside **Docker containers**, the container lacks access to your host machine's `~/.ssh` directory and running `ssh-agent` unless you explicitly mount the `.ssh` volume into the container or forward your SSH agent socket using the `-v /run/host-services/ssh-auth.sock:/run/host-services/ssh-auth.sock` flag. 

In **Cloud CI/CD environments** (such as GitHub Actions, GitLab CI, or Jenkins), you should never copy static private keys onto runner instances manually. Instead, inject private keys securely via repository secrets or pipeline environment variables, write them to a temporary file with strict `600` permissions during the build setup step, and load them into the agent before performing checkout operations.

In **local development setups** running Windows with WSL2, ensure your Linux subsystem has its own SSH key configuration or correctly shares keys with the Windows host, as path translation issues between Windows and WSL can sometimes prevent the SSH client from locating the correct private key file.

## Frequently Asked Questions

**Q: Why does Git keep asking for my passphrase every time I push?**
A: You likely generated your key with a passphrase, but you did not add the key to your operating system's credential manager or `ssh-agent`. On macOS, add the `-K` flag when running `ssh-add` (`ssh-add -K ~/.ssh/id_ed25519`) to store your passphrase in the Keychain.

**Q: Can I use the same SSH key for multiple Git hosting providers?**
A: Yes. A single public key can be uploaded to GitHub, GitLab, Bitbucket, and private self-hosted Git servers simultaneously. The remote server only validates that your local private key matches the public key registered in its specific database.

**Q: What does the `-v` flag do when debugging SSH connections?**
A: Running `ssh -vvv -T git@github.com` enables verbose debugging output. It prints every step of the cryptographic handshake, showing you exactly which local keys the SSH client is attempting to offer and why the remote server is rejecting them.

**Q: Why does the error mention `RSA` when I generated an `Ed25519` key?**
A: This usually happens because your SSH client falls back to older legacy keys or your `~/.ssh/config` forces a specific identity file that does not match the active repository requirements. Check your configuration file for explicit `IdentityFile` overrides.

## Related Errors