# Bandit Level 32 → 33

## Objective

Understand shell input transformation, variable expansion
and special shell parameters.

## Solution Approach

- Connected to Bandit32 and encountered the uppercase shell.
- Observed that ordinary commands were converted to uppercase,
  causing execution failures.
- Investigated shell variables and their expansion behavior.
- Discovered that variable expansion occurred after the
  uppercase transformation.
- Explored special shell parameters that do not contain
  alphabetic characters.
- Successfully obtained a working shell and retrieved the
  final level's credential.

## Concepts Learned

- Shell input transformation
- Case sensitivity in Linux
- Shell variable expansion
- Environment variables
- Special shell parameters
- Restricted shell environments
- Shell invocation behavior

## Key Takeaway

Input transformation alone is not a reliable security
boundary. Understanding how a shell interprets and expands
input is essential when evaluating restricted environments.

## Status

Completed.

---

**OverTheWire Bandit: 33/33 challenges completed.**
