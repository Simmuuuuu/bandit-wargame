# Bandit Level 26 → 27

## Objective

Understand how executable permissions and SUID affect
the privileges of a running program.

## Solution Approach

- Inspected the available files and executable permissions.
- Identified the significance of the SUID permission.
- Completed the challenge within the authorized Bandit environment.

## Commands Used

- `ls -la` — inspect files, ownership and permissions.
- `file` — identify executable file types.
- `id` — inspect user and group identities.

## Concepts Learned

- SUID permissions
- Real and effective user IDs
- Executable ownership
- Process privileges

## Key Takeaway

A program's effective privileges can differ from those
of the user who launches it.

## Status

Completed.
