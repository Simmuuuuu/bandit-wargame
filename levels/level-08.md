# Bandit Level 7 → 8

## Objective
Find the password stored next to the word `millionth` in a file named `data.txt`.

## Solution

Search for the keyword using `grep`:

```bash
grep "millionth" data.txt
```

The command displays the matching line containing the password.

## Concepts Learned
- Using `grep` to search for specific text.
- Searching within files using keywords.
- Understanding pattern matching in Linux.

## Key Takeaway
`grep` makes it easy to locate specific text within large files without reading them entirely.
