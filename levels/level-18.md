# Bandit Level 18 → 19

## Objective

Retrieve the password stored in the `readme` file in the home directory of Bandit 18. The `.bashrc` file has been modified to terminate interactive SSH sessions immediately after login.

## Solution

Instead of establishing an interactive SSH session, execute the required command directly on the remote server:

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 'cat readme'
```

Enter the current level's password when prompted.

SSH executes the specified command remotely and returns the contents of `readme` without starting the usual interactive session, bypassing the automatic logout.

## Concepts Learned

- Remote command execution using SSH.
- Difference between interactive and non-interactive shell sessions.
- Role of `.bashrc` in shell initialization.
- Executing commands remotely without opening an interactive terminal.
- Independent shell configurations for different Linux users.

## Key Takeaway

SSH is not limited to interactive remote login sessions. Commands can be executed directly on a remote machine, making SSH useful for automation, remote system administration, and situations where interactive shell access is restricted.
