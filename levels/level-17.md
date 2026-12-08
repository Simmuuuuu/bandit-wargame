# Bandit Level 17 → 18

## Objective

Find the password for the next level by identifying the only changed line between two files named `passwords.old` and `passwords.new`.

## Solution

Compare the contents of both files using the `diff` command:

```bash
diff passwords.old passwords.new
```

The command displays the differences between the two files.

The changed line belonging to `passwords.new`, indicated by `>`, contains the password for the next level.

## Concepts Learned

- `diff` — compares the contents of two files line by line.
- `<` indicates content from the first file.
- `>` indicates content from the second file.
- Identifying changes between different versions of a file.

## Key Takeaway

The `diff` command efficiently identifies differences between files without requiring manual comparison. It is particularly useful in version control, configuration management, and security investigations.
