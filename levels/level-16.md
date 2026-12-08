# Bandit Level 16 → 17

## Objective

Retrieve the credentials for the next level by submitting the current password to the correct SSL/TLS-enabled service listening on a port between 31000 and 32000.

## Solution

### 1. Scan the port range

Use Nmap to identify open ports:

```bash
nmap -p 31000-32000 localhost
```

### 2. Identify SSL/TLS-enabled services

Test the discovered ports using OpenSSL:

```bash
openssl s_client -connect localhost:PORT
```

### 3. Submit the password

Connect to the appropriate service using:

```bash
openssl s_client -connect localhost:PORT -quiet
```

The `-quiet` option also prevents OpenSSL from interpreting certain input characters as interactive commands, such as KeyUpdate.

Submit the current password. The correct service returns an OpenSSH private key instead of a conventional password.

### 4. Save the private key

Create a file on the local machine and paste the complete private key:

```bash
nano ~/bandit17.key
```

Restrict its permissions:

```bash
chmod 600 ~/bandit17.key
```

Authenticate using the private key:

```bash
ssh -i ~/bandit17.key bandit17@bandit.labs.overthewire.org -p 2220
```

## Concepts Learned

- Port scanning using Nmap.
- Identifying listening network services.
- Service enumeration and protocol identification.
- TLS handshake and interactive OpenSSL commands.
- OpenSSH private-key authentication.
- Secure storage of private keys.

## Key Takeaway

Port scanning combined with protocol identification allows us to discover and interact with network services. Understanding service responses is essential for successful network enumeration.
