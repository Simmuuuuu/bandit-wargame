# Bandit Level 21 → Level 22

## Objective

Retrieve the password for Bandit Level 22 by investigating automatically scheduled tasks managed by the cron daemon.

The level description directs the investigation towards `/etc/cron.d/`.

## Solution Approach

### Step 1: Enumerate cron jobs

```bash
cd /etc/cron.d
ls -la
```

Several scheduled tasks were identified, including:

- `clean_tmp`
- `e2scrub_all`
- `cronjob_bandit22`
- `cronjob_bandit23`
- `cronjob_bandit24`

Initially, I investigated the system maintenance jobs to understand their purpose and execution schedules.

### Step 2: Inspect the relevant cron configuration

```bash
cat cronjob_bandit22
```

The configuration schedules a Bash script to execute every minute with the privileges of the `bandit22` user.

The terminal output is redirected to `/dev/null`.

### Step 3: Inspect the Bash script

```bash
cat /usr/bin/cronjob_bandit22.sh
```

The script performs two important operations:

```bash
chmod 644 /tmp/<target_filename>
cat /etc/bandit_pass/bandit22 > /tmp/<target_filename>
```

The first command grants read permission to all users while retaining write permission for the owner.

The second command copies the Bandit Level 22 password into the temporary file.

Since cron executes the script as `bandit22`, it can access the original password file even though the current user cannot.

### Step 4: Retrieve the password

```bash
cat /tmp/<target_filename>
```

The temporary file is readable by the current user, allowing the password to be retrieved without modifying or manually executing the scheduled task.

## Commands Used

| Command | Purpose |
|---|---|
| `ls -la` | Enumerate files and inspect permissions |
| `cat` | Read configuration files, scripts and temporary files |
| `chmod` | Modify file permissions |
| `find` | Search files using specified conditions |
| `crontab` | Investigate scheduled tasks |

## Concepts Learned

- Cron daemon and scheduled tasks
- Cron expression syntax
- System-wide and personal crontabs
- Execution under different user privileges
- Standard output and standard error redirection
- Purpose of `/dev/null`
- Linux file permissions
- Temporary file security
- Information disclosure through privileged processes
- File access, modification and status-change timestamps

## Challenges Faced

Initially, I assumed that modifying or manually executing a cron job was necessary to solve the challenge.

I also misunderstood output redirection and spent time investigating unrelated system maintenance tasks.

With guidance, I understood the distinction between a cron configuration and the actual script being executed.

## Security Implications

A privileged process should not copy sensitive information into a publicly readable file.

Although the original password file is protected by Linux permissions, the cron script exposes its contents through an insecure temporary file.

## Key Takeaway

Privilege escalation is not always necessary to access sensitive information. Understanding the behaviour of privileged processes can reveal information disclosure vulnerabilities.

## Result

Successfully retrieved the password for Bandit Level 22.

**Status:** Completed with assistance.

*Actual passwords and challenge-specific temporary filenames are intentionally excluded.*
