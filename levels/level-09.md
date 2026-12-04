# Bandit Level 8 → 9

## Objective
Find the only line in `data.txt` that occurs exactly once.

## Solution

Sort the file and pipe the output to `uniq`:

```bash
sort data.txt | uniq -u
```

## Concepts Learned
- `sort` arranges lines alphabetically.
- `uniq` identifies adjacent duplicate lines.
- `uniq -u` displays only lines that occur once.
- Pipes (`|`) pass the output of one command as input to another.

## Key Takeaway
Combine `sort` and `uniq -u` to identify lines that appear only once in a file.
