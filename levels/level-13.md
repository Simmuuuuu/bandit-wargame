# Bandit Level 13 → 14

## Objective
Log in to Bandit Level 14 using the SSH private key provided in the home directory of Bandit Level 13.

## Solution

### 1. Locate the private key

List the files in the remote home directory:

```bash
ls -la
```

The private key is named `sshkey.private`.

### 2. Copy the key to the local machine

Use `scp` to transfer the private key from the Bandit server:

```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private ~/sshkey.private
```

### 3. Set secure permissions

SSH requires private keys to have restricted permissions.

```bash
chmod 600 ~/sshkey.private
```

### 4. Authenticate using the private key

Use SSH's `-i` option to specify the private key:

```bash
ssh -i ~/sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

This authenticates directly as Bandit Level 14 using the supplied private key.

## Concepts Learned

- `scp` — securely copies files between local and remote systems.
- `-P` — specifies the port for SCP connections.
- `chmod 600` — restricts file access to the owner.
- SSH private keys — authenticate users without requiring a password.
- `ssh -i` — specifies the identity file (private key) for authentication.

## Key Takeaway

SSH supports public-key authentication, allowing users to authenticate using a private key instead of a password. Private keys must have appropriately restricted permissions to prevent unauthorized access, and ofcourse this level was another one that almost felt like my brain will be "spaghettified".
