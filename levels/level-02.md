# Bandit Level 1 → 2

## Objective
Find the password for `bandit2`, stored in a file named `-` in the home directory.

## Solution

Use `ls` to locate the file:

```bash
ls
```

Read the file by explicitly specifying its path:

```bash
cat ./-
```

The `./` prefix tells Linux to look for a file named `-` in the current directory, rather than interpreting `-` as a special command-line argument.

## Concepts Learned

- `cat` — Displays file contents.
- `./` — Refers to the current directory.
- Special filenames — Filenames beginning with `-` can be interpreted as command-line options.

## Key Takeaway

Use `./filename` when accessing files whose names might otherwise be interpreted as command-line options.

---

**Status:** Completed  
**Next:** Level 2 → 3
