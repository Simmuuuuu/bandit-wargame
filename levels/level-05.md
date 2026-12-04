# Bandit Level 4 → 5

## Objective
Find the human-readable file among several files in the `inhere` directory.

## Solution

Navigate into the directory:

```bash
cd inhere
```

List the available files:

```bash
ls
```

Use the `file` command to identify the file types:

```bash
file ./*
```

Read the human-readable file:

```bash
cat ./-file07
```

## Concepts Learned
- Using `file` to identify file types.
- Using wildcards (`*`) to match multiple filenames.
- Identifying human-readable text files among binary files.

## Key Takeaway
The `file` command helps identify a file's type without needing to open it.
