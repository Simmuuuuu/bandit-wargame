# Bandit Level 5 → 6

## Objective
Find a file somewhere under the `inhere` directory that meets these criteria:
- Human-readable
- 1033 bytes in size
- Not executable

## Solution

Search for files matching the given criteria:

```bash
find inhere -type f -size 1033c ! -executable
```

Read the identified file:

```bash
cat ./inhere/maybehere07/.file2
```

## Concepts Learned
- `find` for searching files recursively.
- `-type f` to search for regular files.
- `-size 1033c` to match an exact size in bytes.
- `! -executable` to exclude executable files.

## Key Takeaway
Combining `find` options makes it possible to locate files based on multiple attributes.
