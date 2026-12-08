# Bandit Level 19 → 20

## Objective

Retrieve the password for Bandit 20 using the SUID executable provided in the home directory of Bandit 19.

## Solution

List the files and inspect their permissions:

```bash
ls -la
```

Execute the SUID binary without arguments to understand its usage:

```bash
./bandit20-do
```

Use the executable to read the password file with the privileges of Bandit 20:

```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```

The command returns the password for the next level.

## Concepts Learned

- SUID (Set User ID) — a special Linux file permission.
- Difference between real and effective user IDs.
- Executing commands with another user's privileges through a SUID-enabled program.
- Identifying SUID permissions through the `s` character in `ls -l` output.
- Privilege escalation through SUID executables.

## Key Takeaway

SUID allows an executable to run with the effective privileges of its owner rather than those of the user executing it. Improperly configured SUID binaries can introduce serious security vulnerabilities and provide opportunities for privilege escalation.
