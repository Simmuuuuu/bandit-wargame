# Bandit Level 2 → 3

## Objective
Find and read a file whose name contains spaces.

## Solution

List the files in the current directory:

```bash
ls
```

Use quotes around the filename to read it:

```bash
cat "spaces in this filename"
```

Alternatively, escape the spaces using backslashes:

```bash
cat spaces\ in\ this\ filename
```

## Concepts Learned
- Handling filenames containing spaces.
- Using quotation marks to group arguments.
- Escaping whitespace with `\`.

## Key Takeaway
Filenames containing spaces must be quoted or have their spaces escaped when used in shell commands.
