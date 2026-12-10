# Bandit Level 20 → Level 21

## Objective

The goal of this level is to retrieve the password for Bandit Level 21 using a SUID executable named `suconnect`, located in the home directory.

The executable connects to a specified port on localhost, reads a line of text, and compares it with the password of Level 20. If the password matches, it sends back the password for Level 21.

## Solution Approach

Initially, I used Nmap to scan localhost for open ports, assuming that an existing service was required to communicate with `suconnect`.

However, this approach was unsuccessful because the challenge requires creating a custom listener rather than discovering an existing service.

I used Netcat (`nc`) to establish a TCP listener and tmux to run two terminal panes simultaneously within the same SSH session.

### Step 1: Inspect the executable

```bash
ls -l
./suconnect
```

The executable requires a port number as its command-line argument.

### Step 2: Start a tmux session

```bash
TERM=xterm-256color tmux
```

The `TERM` variable was adjusted to avoid terminal compatibility issues.

Split the terminal into two panes using:

```text
Ctrl+b followed by %
```

### Step 3: Create a Netcat listener

In the first pane, start a listener on an available, unprivileged port:

```bash
nc -l 54321
```

Netcat waits for an incoming TCP connection.

### Step 4: Execute suconnect

In the second pane, execute:

```bash
./suconnect 54321
```

The executable establishes a connection with the Netcat listener.

### Step 5: Send the current password

Switch back to the Netcat pane, enter the password for Bandit Level 20, and press Enter.

The `suconnect` executable reads and verifies the supplied password. Upon successful verification, the password for Level 21 is returned through the TCP connection and displayed in the Netcat pane.

## Commands Used

| Command | Purpose |
|---|---|
| `ls -l` | Inspect file permissions and SUID permissions |
| `nmap` | Scan for existing open ports during initial investigation |
| `nc -l` | Create a TCP listener |
| `tmux` | Manage simultaneous terminal sessions |
| `./suconnect <port>` | Connect to a specified localhost port |
| `echo $TERM` | Inspect the current terminal type |

## Concepts Learned

- TCP client-server communication
- Creating custom network listeners using Netcat
- Bidirectional communication through TCP sockets
- Standard input and standard output streams
- Privileged and unprivileged port numbers
- SUID executables and privilege delegation
- Terminal multiplexing using tmux
- Terminal compatibility and the `TERM` environment variable

## Challenges Faced

- Initially assumed that an existing open port was required.
- Encountered difficulties establishing a Netcat listener.
- Faced terminal compatibility issues while launching tmux.
- Initially misunderstood Netcat as a file transfer utility rather than a general-purpose byte-stream communication tool.
- Needed to understand the direction of data transmission between the listener and the client.

## Key Takeaway

Netcat is not limited to transferring files. It provides a bidirectional communication channel that can transmit arbitrary streams of bytes, including text and binary data.

This level also demonstrates that network communication does not always involve discovering an existing service. Sometimes, creating and controlling the listening service is the actual solution.

## Result

Successfully retrieved the password for Bandit Level 21.

**Status:** Completed

*Note: Port 54321 is used as a representative example. Any suitable available port can be used. Actual passwords are intentionally excluded from this documentation.*
