# Bandit Level 10 → 11

## Objective
Decode the password stored in `data.txt`, which is encoded in Base64.

## Solution

Decode the file using the `base64` command:

```bash
base64 -d data.txt
```

## Concepts Learned
- Understanding Base64 encoding.
- Using `base64` to encode and decode data.
- `-d` flag for decoding.

## Key Takeaway
Base64 is an encoding scheme, not encryption. The `base64 -d` command converts Base64-encoded data back into its original form.
