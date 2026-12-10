# Bandit Level 22 → Level 23

## Objective

Retrieve the password for Bandit Level 23 by analysing a Bash script executed automatically through cron.

Unlike the previous level, the destination filename is generated dynamically using an MD5 checksum.

## Solution Approach

### Step 1: Inspect the cron configuration

```bash
cat /etc/cron.d/cronjob_bandit23
```

The configuration executes a Bash script every minute under the privileges of the `bandit23` user.

### Step 2: Analyse the Bash script

```bash
cat /usr/bin/cronjob_bandit23.sh
```

The important section of the script is:

```bash
myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)
```

The script uses the generated value to determine the destination file in `/tmp/` where the password is copied.

### Step 3: Understand the execution context

The command:

```bash
whoami
```

returns the username of the user executing the script.

When executed manually as `bandit22`, it returns `bandit22`.

However, when executed by cron, the script runs as `bandit23`. Therefore, the input used to generate the target filename is:

```text
I am user bandit23
```

This distinction is essential because different inputs produce different MD5 checksums.

### Step 4: Reproduce the filename generation

```bash
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
```

The pipeline performs three operations:

1. `echo` generates the input string followed by a newline.
2. `md5sum` calculates its MD5 checksum.
3. `cut -d ' ' -f 1` extracts only the checksum from the output.

The resulting checksum represents the filename used by the scheduled script.

### Step 5: Retrieve the password

```bash
cat /tmp/<generated_checksum>
```

Reading the generated temporary file reveals the password for Bandit Level 23.

## Commands Used

| Command | Purpose |
|---|---|
| `cat` | Read cron configurations, scripts and files |
| `whoami` | Identify the executing user |
| `echo` | Generate the required input string |
| `md5sum` | Calculate an MD5 checksum |
| `cut` | Extract selected fields from text |
| `\|` | Pass output between commands |

## Concepts Learned

- Bash variables
- Command substitution using `$()`
- Execution context and user privileges
- MD5 hashing
- Deterministic hash generation
- Linux command pipelines
- Text processing using `cut`
- Delimiters and field extraction
- Predictable temporary filenames
- Sensitive information disclosure

## Challenges Faced

Initially, executing the script as the current user produced a different target filename.

By analysing the execution context, I determined that the scheduled script would generate its checksum using the `bandit23` username.

Although I was unfamiliar with the `cut` command, I understood the overall purpose of the pipeline and successfully reproduced its behaviour.

## Security Implications

Generating a filename using a hash does not necessarily make it secure.

When the input is predictable and the hashing algorithm is known, another user can reproduce the generated filename.

Sensitive files must be protected through appropriate access controls rather than relying on obscurity.

## Key Takeaway

Understanding a script's execution context is just as important as understanding its individual commands.

A deterministic hash of predictable input cannot provide meaningful confidentiality.

## Result

Successfully retrieved the password for Bandit Level 23.

**Status:** Completed independently.

*Actual passwords and generated checksums are intentionally excluded.*
