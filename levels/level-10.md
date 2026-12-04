# Bandit Level 9 → 10

## Objective
Find the password stored in `data.txt`, preceded by several `=` characters and surrounded by non-human-readable data.

## Solution

Use `strings` to extract readable text, then filter the output using `grep`:

```bash
strings data.txt | grep "=="
```

## Concepts Learned
- `strings` extracts printable text from binary files.
- `grep` filters output based on a matching pattern.
- Pipes (`|`) connect commands together.

## Key Takeaway
Use `strings` to extract readable content from binary data before searching it with tools like `grep`.
