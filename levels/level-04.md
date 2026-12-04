# Bandit Level 3 → 4

## Objective
Find and read a hidden file inside the `inhere` directory.

## Solution

Navigate into the directory:

```bash
cd inhere
```

List all files, including hidden ones:

```bash
ls -la
```

Read the hidden file:

```bash
cat ...Hiding-From-You
```

## Concepts Learned
- Hidden files in Linux begin with a dot (`.`).
- `ls -a` displays hidden files.
- `ls -l` displays detailed file information.
- `cat` reads file contents.

## Key Takeaway
Use `ls -la` to reveal hidden files that a normal `ls` command does not display.
