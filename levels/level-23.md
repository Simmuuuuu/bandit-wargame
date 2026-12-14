# Bandit Level 23 → Level 24

## Objective

Understand insecure cron jobs, Bash scripting,
execution privileges, and Linux file permissions.

## Solution Approach

- Inspected the scheduled cron job and its Bash script.
- Analysed wildcard expansion and ownership checks.
- Understood that cron runs independently of SSH sessions.
- Investigated the permissions of the monitored directory.
- Observed automatic deletion of files by the cron job.
- Used a harmless echo statement to investigate output redirection.
- Identified file and directory permissions as the
  underlying cause of unsuccessful execution.
- Resolved the runtime issues and completed the challenge.

## Commands and Concepts Learned

| Command / Concept | Purpose |
|---|---|
| `whoami` | Displays the execution identity |
| `shopt -s nullglob` | Removes unmatched wildcard patterns |
| `for i in * .*` | Iterates over visible and hidden entries |
| `stat --format "%U"` | Retrieves file ownership |
| `ls -ld .` | Displays current directory permissions |
| `chmod` | Modifies file and directory permissions |
| `[ -f "$i" ]` | Checks for a regular file |
| `[ -e "$i" ]` | Checks whether an entry exists |
| `[ -x "$i" ]` | Checks execute permission |
| `timeout` | Limits command execution duration |
| `>` | Redirects standard output to a file |
| `mktemp -d` | Creates a private temporary directory |

## Key Takeaway

Cron jobs operate independently of interactive login
sessions and execute under their configured user identities.

File ownership, execution privileges, directory access,
and output redirection are separate concepts.

A privileged process executing untrusted scripts creates
a significant security vulnerability.

Valid Bash syntax does not guarantee successful execution.
Runtime permissions must also be considered.

## Status

Completed.
