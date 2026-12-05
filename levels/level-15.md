# Bandit Level 15 → 16

## Objective
Submit the current level's password to a service running on localhost port `30001` using an encrypted SSL/TLS connection.

## Solution

### 1. Establish an SSL/TLS connection

Use OpenSSL's `s_client` utility:

```bash
openssl s_client -connect localhost:30001
```

### 2. Submit the password

Once the connection is established, enter the Bandit 15 password and press Enter.

The service responds with the password for Bandit Level 16.

## Concepts Learned

- `openssl` — command-line toolkit for cryptographic operations.
- `s_client` — OpenSSL utility for testing SSL/TLS connections.
- `-connect` — specifies the destination hostname and port.
- TLS — provides encrypted communication over a network.
- Difference between plain TCP connections and encrypted TLS connections.

## Key Takeaway

Unlike a plain TCP connection using Netcat, an SSL/TLS-enabled service requires an encrypted connection. OpenSSL's `s_client` utility allows us to establish and interact with such connections directly from the terminal.
