# OverTheWire: Bandit Wargame

A personal documentation repository for my journey through the **[OverTheWire Bandit](https://overthewire.org/wargames/bandit/)** wargame.

The goal is to develop practical skills in Linux, networking, cryptography, and cybersecurity through hands-on challenges.

## About Bandit

Bandit is a beginner-friendly wargame designed to teach Linux fundamentals and command-line problem-solving. Each level presents a challenge that requires finding credentials to access the next level.

## Current Progress

- **Challenges completed:** 25
- **Current level:** Bandit 25
- **Status:** In Progress

## Repository Structure

```text
bandit-wargame/
├── README.md
├── levels/
│   ├── level-00.md
│   ├── level-01.md
│   ├── ...
│   └── level-24.md
└── notes/
    └── linux-commands.md
```

## Level Write-ups

| Level | Challenge | Status |
|---|---|---|
| [0 → 1](levels/level-00.md) | SSH and basic file reading | Completed |
| [1 → 2](levels/level-01.md) | Reading a file named `-` | Completed |
| [2 → 3](levels/level-02.md) | Filenames containing spaces | Completed |
| [3 → 4](levels/level-03.md) | Hidden files | Completed |
| [4 → 5](levels/level-04.md) | Identifying human-readable files | Completed |
| [5 → 6](levels/level-05.md) | Finding files by attributes | Completed |
| [6 → 7](levels/level-06.md) | Finding files by ownership and size | Completed |
| [7 → 8](levels/level-07.md) | Searching text with grep | Completed |
| [8 → 9](levels/level-08.md) | Finding unique lines | Completed |
| [9 → 10](levels/level-09.md) | Extracting readable strings | Completed |
| [10 → 11](levels/level-10.md) | Base64 decoding | Completed |
| [11 → 12](levels/level-11.md) | ROT13 decoding | Completed |
| [12 → 13](levels/level-12.md) | Hex dumps, compression and archiving | Completed |
| [13 → 14](levels/level-13.md) | SSH private-key authentication | Completed |
| [14 → 15](levels/level-14.md) | TCP communication using Netcat and Telnet | Completed |
| [15 → 16](levels/level-15.md) | Encrypted communication using OpenSSL | Completed |
| [16 → 17](levels/level-16.md) | Port scanning and TLS service enumeration | Completed |
| [17 → 18](levels/level-17.md) | File comparison using diff | Completed |
| [18 → 19](levels/level-18.md) | Remote command execution through SSH | Completed |
| [19 → 20](levels/level-19.md) | SUID-based privilege escalation | Completed |
| [20 → 21](levels/level-20.md) | TCP listeners and bidirectional communication | Completed |
| [21 → 22](levels/level-21.md) | Cron jobs and privileged script analysis | Completed |
| [22 → 23](levels/level-22.md) | Script execution context and predictable MD5 hashes | Completed |
| [23 → 24](levels/level-23.md) | Scheduled script execution and file permissions | Completed |
| [24 → 25](levels/level-24.md) | Bash scripting and network authentication | Completed |

## Skills Acquired

### Linux Fundamentals

- Filesystem navigation
- File permissions and ownership
- File identification and manipulation
- Searching and filtering data
- Pipes and output redirection
- File comparison
- Shell initialization and configuration
- Interactive and non-interactive shells
- Terminal multiplexing using tmux
- Cron jobs and scheduled tasks
- Bash variables and command substitution
- Script execution context
- File timestamps
- Bash loops and conditional statements
- String length and numeric comparisons
- Command output validation

### Data Manipulation

- Base64 encoding and decoding
- ROT13 substitution
- Hexadecimal dump reconstruction
- File compression and decompression
- Archive extraction
- Field extraction using cut
- String processing

### Networking

- SSH remote access
- Secure file transfers using SCP
- TCP communication using Netcat and Telnet
- Port scanning using Nmap
- Network service enumeration
- Remote command execution
- TCP listeners and bidirectional communication
- Network service response analysis

### Cryptography and Security

- SSH private-key authentication
- SSL/TLS communication using OpenSSL
- TLS service identification
- Secure credential handling
- SUID permissions
- Real and effective user IDs
- Linux privilege escalation fundamentals
- MD5 hashing and its limitations
- Privileged script analysis
- Predictable temporary filenames
- Scheduled task security
- Authentication rate limiting
- Limitations of short authentication PINs

## Personal Notes

A growing reference of commands, utilities, and technical concepts encountered throughout the challenges.

- [Linux Commands & Concepts](notes/linux-commands.md)

## Documentation Approach

Each level write-up includes:

- Challenge objective
- Solution approach and relevant commands where recorded
- Concepts learned
- Key takeaway

The focus is on understanding the underlying concepts, experimenting with commands, troubleshooting errors, and developing independent problem-solving skills.

Actual passwords, private keys, and sensitive credentials are intentionally excluded from this repository.

All security experiments are conducted within the authorized OverTheWire wargame environment.

## Resources

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [OpenSSL Documentation](https://docs.openssl.org/)
- [Nmap Documentation](https://nmap.org/book/man.html)
- [GNU Coreutils Documentation](https://www.gnu.org/software/coreutils/manual/)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [tmux Documentation](https://github.com/tmux/tmux/wiki)

---

