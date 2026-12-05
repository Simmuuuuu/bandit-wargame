# Bandit Level 14 → 15

## Objective
Submit the current level's password to a service listening on localhost port `30000` to retrieve the password for the next level.

## Solution

### 1. Retrieve the current level's password

The password is stored in:

```bash
cat /etc/bandit_pass/bandit14
```

### 2. Connect to the local service

Use `nc` (Netcat) or telnet to connect to port `30000` on localhost:

```bash
nc localhost 30000
```

Paste the Bandit 14 password into the connection and press Enter.

The service responds with the password for Bandit Level 15.

## Concepts Learned

- `nc` (Netcat) — establishes network connections and reads/writes data.
- `localhost` — refers to the local machine (`127.0.0.1`).
- Port numbers — identify specific services running on a machine.
- `/etc/bandit_pass/` — stores passwords for Bandit levels.

## Key Takeaway
Netcat can communicate with services over TCP connections. Knowing the hostname and port allows us to interact with services directly from the terminal.
