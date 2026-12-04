# Bandit Level 6 → 7

## Objective
Find a file somewhere on the server that meets these criteria:
- Owned by user `bandit7`
- Owned by group `bandit6`
- Exactly 33 bytes in size

## Solution

Search the filesystem using `find`:

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

Read the identified file:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

## Concepts Learned
- Searching the filesystem from the root directory using `find /`.
- `-user` and `-group` for ownership-based searches.
- `-size 33c` for matching an exact file size in bytes.
- `2>/dev/null` to suppress permission-denied errors.

## Key Takeaway
The `find` command can combine ownership, size, and file-type conditions to locate a specific file across the filesystem.
