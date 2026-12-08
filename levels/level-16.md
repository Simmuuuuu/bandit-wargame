# Bandit Level 15 → 16

## Objective

Retrieve the password for the next level by submitting the current password to a service listening on localhost port `30001` using SSL/TLS encryption.

## Solution

Establish an encrypted connection using OpenSSL:

```bash
openssl s_client -connect localhost:30001
```

Alternatively, suppress unnecessary connection diagnostics:

```bash
openssl s_client -connect localhost:30001 -quiet
```

Enter the current level's password and press Enter.

The server responds with the password for Bandit Level 16.

## Concepts Learned

- `openssl` — toolkit for cryptographic operations and secure communication.
- `s_client` — establishes SSL/TLS connections.
- `-connect` — specifies the destination hostname and port.
- `-quiet` — suppresses most connection diagnostics.
- Difference between plain TCP and encrypted TLS communication.

## Key Takeaway

OpenSSL enables communication with services that require SSL/TLS encryption. Unlike plain TCP connections established using Netcat or Telnet, TLS protects data transmitted between the client and server.
