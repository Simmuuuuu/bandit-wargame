# Linux Commands & Concepts

A growing reference of Linux commands, networking utilities, security concepts, and practical techniques learned through OverTheWire Bandit.

## 1. Navigation and Directory Listing

| Command | Description |
|---|---|
| `pwd` | Display the current working directory |
| `ls` | List directory contents |
| `ls -a` | Include hidden files |
| `ls -l` | Display detailed file information |
| `ls -la` | Display all files with detailed information |
| `cd directory` | Change the working directory |
| `cd ..` | Move to the parent directory |
| `cd ~` | Navigate to the home directory |
| `realpath file` | Display the absolute path of a file |

## 2. File Management

| Command | Description |
|---|---|
| `cat file` | Display file contents |
| `touch file` | Create an empty file or update timestamps |
| `mkdir directory` | Create a directory |
| `mktemp -d` | Create a uniquely named temporary directory |
| `cp source destination` | Copy a file |
| `mv source destination` | Move or rename a file |
| `rm file` | Remove a file |
| `file filename` | Identify a file's format |
| `strings file` | Extract printable strings |
| `nano file` | Edit a file using Nano |

### Special Filenames

```bash
cat "file name"
cat file\ name
cat ./-
```

- Quotes group characters into a single argument.
- Backslashes escape special characters.
- `./` explicitly references the current directory.
- Filenames in Linux are case-sensitive.

## 3. Searching Files

### find

Search recursively for files and directories.

```bash
find /path -type f
```

| Option | Description |
|---|---|
| `-type f` | Regular files |
| `-type d` | Directories |
| `-type l` | Symbolic links |
| `-name "filename"` | Match filename |
| `-iname "filename"` | Case-insensitive filename matching |
| `-size 1033c` | Match an exact size in bytes |
| `-user username` | Match file owner |
| `-group groupname` | Match group ownership |
| `-executable` | Match executable files |
| `! -executable` | Exclude executable files |
| `-amin +60` | Access age exceeds 60 whole minutes |
| `-mmin +60` | Modification age exceeds 60 whole minutes |
| `-cmin +60` | Status-change age exceeds 60 whole minutes |
| `-atime` | Access age in 24-hour periods |
| `-mtime` | Modification age in 24-hour periods |
| `-ctime` | Inode status-change age in 24-hour periods |
| `-empty` | Match empty files or directories |
| `-delete` | Delete matching entries |

Example:

```bash
find / -type f -user username -size 33c 2>/dev/null
```

### Suppressing Errors

```bash
2>/dev/null
```

Redirects standard error to `/dev/null`, discarding error messages such as permission-denied errors.

### File Timestamps

| Timestamp | Description |
|---|---|
| atime | Last file access time |
| mtime | Last content modification time |
| ctime | Last inode status-change time |

The ctime timestamp does not represent file creation time.

Access timestamps may not be updated after every access, depending on filesystem mount options.

### Finding Old Files

```bash
find /tmp -type f -amin +60
```

Find regular files whose access age exceeds 60 whole minutes.

### Finding Empty Directories

```bash
find /tmp -type d -empty
```

### Deleting Matching Entries

The `-delete` option removes matching filesystem entries.

```bash
find ./test-directory -type f -name "*.tmp" -delete
```

Always inspect the matching results before adding `-delete` to a command.

## 4. Text Processing

| Command | Description |
|---|---|
| `grep "pattern" file` | Search for matching text |
| `grep -i "pattern" file` | Case-insensitive search |
| `grep -n "pattern" file` | Include matching line numbers |
| `sort file` | Sort lines |
| `uniq file` | Remove adjacent duplicate lines |
| `uniq -u` | Display lines occurring only once |
| `strings file` | Extract printable strings |
| `tr` | Translate or delete characters |
| `diff file1 file2` | Compare two files line by line |
| `cut` | Extract selected portions of text |

### Finding Unique Lines

```bash
sort data.txt | uniq -u
```

`uniq` only identifies adjacent duplicates, which is why sorting is commonly performed first.

### Searching Binary Data

```bash
strings data.bin | grep "keyword"
```

### Comparing Files

```bash
diff old.txt new.txt
```

In the default output format:

- `<` indicates content from the first file.
- `>` indicates content from the second file.

Useful for identifying changes in configuration files, source code, and security investigations.

### Extracting Text with cut

The `cut` command extracts selected fields, characters, or bytes from input.

| Option | Description |
|---|---|
| `-d` | Specify a delimiter |
| `-f` | Select fields |
| `-c` | Select character positions |
| `-b` | Select byte positions |

Extract the first field:

```bash
echo "alice:1000:linux" | cut -d ':' -f 1
```

Output:

```text
alice
```

Extract multiple fields:

```bash
echo "alice:1000:linux" | cut -d ':' -f 1,3
```

Output:

```text
alice:linux
```

Extract the first five characters:

```bash
echo "hello world" | cut -c 1-5
```

Output:

```text
hello
```

Extract only an MD5 checksum:

```bash
echo hello | md5sum | cut -d ' ' -f 1
```

Field numbering begins at 1.

## 5. Pipes and Redirection

### Standard Streams

| Stream | File Descriptor | Purpose |
|---|---|---|
| stdin | 0 | Standard input |
| stdout | 1 | Standard output |
| stderr | 2 | Standard error |

### Redirection Operators

| Operator | Description |
|---|---|
| `>` | Write output, overwriting existing content |
| `>>` | Append output to a file |
| `<` | Read input from a file |
| `2>` | Redirect standard error |
| `2>/dev/null` | Discard standard error |
| `>/dev/null` | Discard standard output |
| `&>` | Redirect stdout and stderr in Bash |
| `2>&1` | Redirect stderr to the current stdout destination |
| `\|` | Pass output from one command to another |

Examples:

```bash
echo "Hello" > file.txt
echo "World" >> file.txt
sort data.txt | uniq -u
```

### Discarding Command Output

```bash
command > /dev/null 2>&1
```

Equivalent Bash syntax:

```bash
command &> /dev/null
```

Redirecting output to `/dev/null` does not prevent a command from executing or modifying files.

The order of redirections matters because file descriptors are processed from left to right.

### Conditional Command Execution

```bash
command1 && command2
```

The second command executes only if the first command succeeds.

```bash
command1 || command2
```

The second command executes only if the first command fails.

### Here Documents

Write multiline content directly into a file:

```bash
cat > notes.md <<'EOF'
# My Notes

Learning Linux commands.
EOF
```

Append multiline content:

```bash
cat >> notes.md <<'EOF'
Additional notes.
EOF
```

Quoting the delimiter prevents shell variable and command expansion within the supplied content.

The closing delimiter must appear on its own line.

When writing documentation containing nested here-documents, use a distinct outer delimiter to prevent premature termination.

## 6. Encoding and Decoding

Encoding changes the representation of data. It does not provide confidentiality.

### Base64

Encode:

```bash
base64 file.txt
```

Decode:

```bash
base64 -d file.txt
```

### ROT13

ROT13 replaces each alphabetical character with the character thirteen positions ahead.

```bash
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt
```

Applying ROT13 twice restores the original text.

### Hexadecimal Dumps

Create a hexadecimal dump:

```bash
xxd file.bin
```

Reverse a hexadecimal dump:

```bash
xxd -r dump.txt > restored.bin
```

Plain hexadecimal representation:

```bash
xxd -p file.bin
```

Reverse plain hexadecimal:

```bash
xxd -r -p dump.txt
```

## 7. Compression and Archiving

### Fundamental Differences

| Concept | Purpose |
|---|---|
| Compression | Reduce data size |
| Archiving | Combine multiple files into one |
| Encoding | Change data representation |
| Encryption | Protect data confidentiality |

### Gzip

```bash
gzip file.txt
gzip -d file.txt.gz
```

Decompress a file with an unusual suffix:

```bash
gzip -d -S .txt compressed.txt
```

Decompress to standard output:

```bash
gzip -dc compressed.gz > output
```

The `-S` option specifies a custom suffix. Gzip may refuse to decompress files with unrecognized suffixes.

### Bzip2

```bash
bzip2 file.txt
bzip2 -d file.txt.bz2
```

### XZ

```bash
xz file.txt
xz -d file.txt.xz
```

### TAR Archives

Create an archive:

```bash
tar -cf archive.tar directory/
```

Extract an archive:

```bash
tar -xf archive.tar
```

List archive contents:

```bash
tar -tf archive.tar
```

| Option | Description |
|---|---|
| `-c` | Create archive |
| `-x` | Extract archive |
| `-t` | List archive contents |
| `-f` | Specify archive filename |
| `-v` | Verbose output |
| `-z` | Use Gzip compression |
| `-j` | Use Bzip2 compression |
| `-J` | Use XZ compression |

### Identifying Unknown Files

```bash
file unknown.bin
```

File extensions do not necessarily represent the actual file format.

When dealing with nested compressed files, identify the format after each extraction and select the appropriate utility.

## 8. Linux Permissions

Linux permissions are divided into three categories:

- User or owner (`u`)
- Group (`g`)
- Others (`o`)

### Permission Values

| Permission | Symbol | Numeric Value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| No permissions | - | 0 |

Numeric permissions are calculated by adding the required permission values.

### chmod

```bash
chmod 600 private.key
chmod 644 document.txt
chmod 755 script.sh
chmod +x script.sh
chmod o= private.key
chmod go-rwx private.key
```

| Mode | Owner | Group | Others |
|---|---|---|---|
| 600 | rw- | --- | --- |
| 644 | rw- | r-- | r-- |
| 700 | rwx | --- | --- |
| 755 | rwx | r-x | r-x |

`chmod o=` removes permissions from others but does not modify group permissions.

For SSH private keys, `chmod 600` is generally appropriate.

### Reading and Executing Files

Read, write, and execute permissions are independent.

Reading a script does not require permission to execute it directly.

```bash
cat script.sh
```

Direct execution generally requires execute permission:

```bash
./script.sh
```

A readable shell script can also be passed directly to its interpreter:

```bash
bash script.sh
```

This does not require the script itself to have execute permission.

## 9. SSH

SSH (Secure Shell) provides encrypted remote access and command execution.

### Remote Login

```bash
ssh username@hostname
```

Specify a custom port:

```bash
ssh -p 2222 username@hostname
```

### Private-Key Authentication

```bash
chmod 600 private.key
ssh -i private.key username@hostname
```

| Option | Description |
|---|---|
| `-p` | Specify port |
| `-i` | Specify private identity file |
| `-v` | Display debugging information |
| `-t` | Request terminal allocation |
| `-T` | Disable terminal allocation |

### Remote Command Execution

```bash
ssh username@hostname 'ls -la'
```

```bash
ssh username@hostname 'cat file.txt'
```

SSH can execute commands remotely without opening an interactive terminal session.

### Shell Initialization

- `.bashrc` contains Bash configuration commonly used by interactive non-login shells.
- Each Linux user normally has an independent home directory and shell configuration.
- Interactive shells accept commands directly from users.
- Non-interactive shells execute commands or scripts without an interactive prompt.
- Bash may also read `.bashrc` in certain non-interactive remote SSH sessions.

## 10. SCP

SCP provides secure file transfers over SSH.

### Download a Remote File

```bash
scp username@hostname:/remote/file ~/destination/
```

### Upload a Local File

```bash
scp local.txt username@hostname:/remote/directory/
```

### Specify a Custom Port

```bash
scp -P 2222 username@hostname:/remote/file .
```

### Copy a Directory

```bash
scp -r directory/ username@hostname:/remote/path/
```

**Important:** SSH uses lowercase `-p` for port selection, whereas SCP uses uppercase `-P`.

## 11. Netcat

Netcat (`nc`) is a utility for establishing network connections and exchanging data.

### Establish a TCP Connection

```bash
nc localhost 8080
```

### Check Whether a Port Accepts Connections

```bash
nc -zv localhost 8080
```

| Option | Description |
|---|---|
| `-v` | Verbose output |
| `-z` | Scan without sending application data |
| `-u` | Use UDP |
| `-l` | Listen for incoming connections |

Option behavior can vary between Netcat implementations.

### Creating a TCP Listener

Start a listener:

```bash
nc -l 54321
```

Connect from another terminal:

```bash
nc localhost 54321
```

A listener waits for incoming connections, whereas a client initiates a connection.

A listening port can be created rather than discovered.

### Bidirectional Communication

TCP connections support communication in both directions.

Netcat reads from standard input and writes received data to standard output.

Input can be supplied through:

- Interactive keyboard input
- Pipes
- File redirection

Send text through a pipe:

```bash
echo "hello" | nc localhost 54321
```

Send the contents of a file:

```bash
nc localhost 54321 < message.txt
```

Save received data:

```bash
nc -l 54321 > received.txt
```

Netcat transfers streams of bytes and is not limited to file transfers.

Connection termination behavior may vary between implementations.

## 12. Telnet

Telnet can establish connections to TCP services.

```bash
telnet localhost 8080
```

Telnet does not provide encryption and should not be used for transmitting sensitive information over untrusted networks.

Netcat and Telnet can both interact with plain TCP services.

## 13. OpenSSL

OpenSSL is a toolkit for cryptography and encrypted network communication.

### Basic Commands

```bash
openssl version
openssl help
```

### Establish a TLS Connection

```bash
openssl s_client -connect localhost:8443
```

Suppress most connection diagnostics:

```bash
openssl s_client -connect localhost:8443 -quiet
```

| Option | Description |
|---|---|
| `s_client` | TLS client utility |
| `-connect` | Specify destination host and port |
| `-quiet` | Suppress most diagnostics and disable basic interactive commands |
| `-showcerts` | Display certificates sent by the server |
| `-servername` | Specify the SNI hostname |

### Identifying TLS Support

A successful TLS handshake typically displays:

- Negotiated TLS version
- Negotiated cipher suite
- Certificate information, when applicable

Common failure indicators include:

- Wrong version number
- No negotiated cipher
- Unexpected connection termination

A successful TCP connection alone does not confirm TLS support.

A successful TLS handshake also does not necessarily establish that the server's identity has been properly verified.

### Interactive Command Handling

OpenSSL may interpret certain input characters as interactive commands.

For example, an uppercase `K` at the beginning of an input line can trigger a TLS KeyUpdate operation in supported versions instead of transmitting the intended application data.

The `-quiet` option disables basic interactive command handling.

### Hashing

```bash
openssl dgst -sha256 file.txt
openssl dgst -sha512 file.txt
```

Hashing produces a one-way digest and is not encryption.

### MD5 Hashing

The `md5sum` utility generates a 128-bit MD5 digest represented using 32 hexadecimal characters.

Hash a file:

```bash
md5sum example.txt
```

Hash a string:

```bash
echo hello | md5sum
```

Hash a string without a trailing newline:

```bash
printf '%s' hello | md5sum
```

Extract only the digest:

```bash
echo hello | md5sum | cut -d ' ' -f 1
```

The first field contains the checksum, while the remaining output identifies the input source.

Identical input produces identical output.

Even a trailing newline affects the resulting digest.

MD5 is cryptographically broken and should not be used for secure password storage or security-sensitive integrity verification.

A predictable hash does not provide confidentiality.

### Random Data Generation

```bash
openssl rand -hex 16
openssl rand -base64 32
```

### Certificate Inspection

```bash
openssl x509 -in certificate.pem -text -noout
```

## 14. Nmap

Nmap is a network discovery and security auditing utility.

### Scan a Host

```bash
nmap localhost
```

### Scan Specific Ports

```bash
nmap -p 22,80,443 localhost
```

### Scan a Port Range

```bash
nmap -p 8000-8100 localhost
```

### Scan All TCP Ports

```bash
nmap -p- localhost
```

### Display Open Ports

```bash
nmap --open -p 8000-8100 localhost
```

### Service Version Detection

```bash
nmap -sV -p 8000-8100 localhost
```

### Useful Options

| Option | Description |
|---|---|
| `-p` | Specify ports or port ranges |
| `-p-` | Scan all 65535 nonzero ports |
| `-sT` | TCP connect scan |
| `-sS` | TCP SYN scan |
| `-sU` | UDP scan |
| `-sV` | Service and version detection |
| `--open` | Display open or potentially open ports |
| `-v` | Verbose output |

### Port States

| State | Meaning |
|---|---|
| Open | A service is accepting connections or traffic |
| Closed | No service is listening |
| Filtered | Packet filtering prevents reliable determination |
| Open/filtered | Cannot distinguish between open and filtered |

An open port is not a free port. It indicates that a network service is available.

Only scan systems for which authorization has been granted.

## 15. Socket Inspection

The `ss` utility displays network socket information.

```bash
ss -ltn
```

| Option | Description |
|---|---|
| `-l` | Listening sockets |
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-n` | Numerical addresses and ports |
| `-p` | Associated process information, when permitted |

## 16. SSH Private Keys

Private keys authenticate users by proving possession of the corresponding private cryptographic material.

Common private-key formats include:

- OpenSSH private key format
- PEM-encoded private key formats

An OpenSSH private key has the following structure:

```text
-----BEGIN OPENSSH PRIVATE KEY-----
[PRIVATE KEY CONTENTS]
-----END OPENSSH PRIVATE KEY-----
```

When saving a key manually:

- Preserve the complete header and footer.
- Preserve line breaks.
- Include a trailing newline.
- Restrict file permissions.
- Never commit private keys to public repositories.

```bash
chmod 600 private.key
```

## 17. SUID and Privilege Escalation

### User Identity

| Command | Description |
|---|---|
| `whoami` | Display effective username |
| `id` | Display user and group identity information |
| `id -u` | Display effective user ID |
| `id -ru` | Display real user ID |
| `groups` | Display group memberships |

The `whoami` command identifies the effective user of the executing process.

A script executed by another user may produce different results depending on its execution context.

### Real and Effective User IDs

- Real UID identifies the process's real user identity, normally inherited from the invoking process.
- Effective UID determines the privileges used for many permission checks.

### SUID

SUID stands for Set User ID.

When an eligible SUID executable runs, its effective user ID normally becomes the user ID of the executable's owner.

Example permissions:

```text
-rwsr-xr-x
```

The `s` in the owner's execute position indicates SUID with execute permission enabled.

### Special Permission Values

| Value | Special Permission |
|---|---|
| 4000 | SUID |
| 2000 | SGID |
| 1000 | Sticky bit |

SUID is useful for programs requiring controlled access to elevated privileges. Improperly configured SUID executables may introduce privilege escalation vulnerabilities.

## 18. Important Linux Concepts

### Filesystem

- Hidden files begin with a dot.
- Absolute paths begin from `/`.
- Relative paths are interpreted from the current working directory.
- `/tmp` provides temporary storage.
- `/dev/null` discards data written to it.
- `~` represents the home directory when expanded by the shell.
- `.` represents the current directory.
- `..` represents the parent directory.

### Networking

- `localhost` refers to the local machine.
- `127.0.0.1` is the IPv4 loopback address.
- `::1` is the IPv6 loopback address.
- Ports identify network communication endpoints.
- TCP provides reliable, connection-oriented communication.
- TCP communication is bidirectional.
- A client initiates a connection to a listening service.
- TLS provides encrypted communication over a transport connection.
- Port scanning discovers accessible network services.
- Service enumeration identifies the services and protocols behind open ports.

### Security

- Encoding is not encryption.
- Hashing is not encryption.
- File permissions control access to resources.
- Private keys must be protected from unauthorized access.
- Authentication verifies identity.
- Authorization determines permitted actions.
- Privilege escalation involves gaining privileges beyond those initially available.
- Privileged processes may expose sensitive information through improperly configured files.
- Sensitive temporary files require appropriate access controls.
- Predictable hashes and filenames do not provide confidentiality.
- Script execution context affects program behavior.
- Suppressing terminal output does not prevent side effects.
- Understanding program behavior is essential before attempting exploitation.

## 19. Getting Help

```bash
man command
command --help
apropos keyword
```

Examples:

```bash
man find
man tar
man ssh
man nmap
man openssl-s_client
man cut
man tmux
man 5 crontab
```

Reading documentation, experimenting with commands, and investigating errors are essential parts of independent technical learning.

## 20. Terminal Multiplexing

Terminal multiplexers allow multiple terminal windows and panes within a single terminal session.

### tmux

tmux is a terminal multiplexer that allows users to create, manage, detach from, and reconnect to terminal sessions.

| Command | Description |
|---|---|
| `tmux` | Start a session |
| `tmux ls` | List existing sessions |
| `tmux attach` | Attach to an existing session |
| `tmux new -s lab` | Create a named session |
| `tmux attach -t lab` | Attach to a named session |
| `tmux kill-session -t lab` | Terminate a named session |

### Keyboard Shortcuts

The default tmux prefix is `Ctrl+b`.

| Shortcut after prefix | Description |
|---|---|
| `c` | Create a window |
| `%` | Split into side-by-side panes |
| `"` | Split into top-and-bottom panes |
| Arrow keys | Switch between panes |
| `n` | Switch to the next window |
| `p` | Switch to the previous window |
| `z` | Toggle pane zoom |
| `d` | Detach from the session |

### Sessions, Windows and Panes

- A session contains one or more windows.
- A window contains one or more panes.
- A pane provides an individual terminal environment.
- Detaching from a session does not terminate its running processes.

### Terminal Compatibility

The `TERM` environment variable identifies the terminal type.

Some remote systems may not have the terminal definitions required by modern terminal emulators such as Kitty.

A compatible terminal definition can be specified temporarily:

```bash
TERM=xterm-256color tmux
```

This changes the environment variable for the invoked command rather than permanently modifying the shell configuration.

## 21. Cron and Scheduled Tasks

Cron is a Linux scheduling daemon that executes commands and scripts at predefined intervals.

### Important Locations

| Path | Purpose |
|---|---|
| `/etc/crontab` | System-wide crontab |
| `/etc/cron.d/` | Individual system cron configurations |
| `/etc/cron.hourly/` | Hourly maintenance scripts |
| `/etc/cron.daily/` | Daily maintenance scripts |
| `/etc/cron.weekly/` | Weekly maintenance scripts |
| `/etc/cron.monthly/` | Monthly maintenance scripts |

The availability and scheduling of these directories depend on the system configuration.

### Commands

| Command | Description |
|---|---|
| `crontab -l` | List personal cron jobs |
| `crontab -e` | Edit personal cron jobs |
| `crontab -r` | Remove all personal cron jobs |
| `man 5 crontab` | Display crontab syntax documentation |

### Cron Syntax

System crontab format:

```text
minute hour day-of-month month day-of-week user command
```

Personal crontab format:

```text
minute hour day-of-month month day-of-week command
```

| Field | Accepted Range |
|---|---|
| Minute | 0-59 |
| Hour | 0-23 |
| Day of month | 1-31 |
| Month | 1-12 |
| Day of week | 0-7 |

Both 0 and 7 commonly represent Sunday.

### Scheduling Expressions

| Expression | Frequency |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every five minutes |
| `*/30 * * * *` | Every thirty minutes |
| `0 * * * *` | Every hour |
| `0 0 * * *` | Every midnight |
| `@reboot` | When the cron daemon starts |

### Scheduling Operators

| Operator | Description |
|---|---|
| `*` | Match all valid values |
| `/` | Specify step intervals |
| `,` | Separate multiple values |
| `-` | Specify a range of values |

### Example Cron Job

```text
*/5 * * * * username /usr/local/bin/example.sh
```

This system cron entry executes the specified script as `username` every five minutes.

### Execution Context

System cron jobs specify the user responsible for executing the command.

Personal cron jobs execute as the owner of the crontab.

The permissions and environment of a scheduled process may differ from those of the currently logged-in user.

### Output Redirection

Cron jobs frequently redirect their output to avoid unnecessary messages.

```text
*/5 * * * * username /usr/local/bin/example.sh > /dev/null 2>&1
```

Discarding output does not prevent the scheduled script from executing or modifying files.

### Script Analysis

When examining a scheduled script, identify:

- The user executing the script
- The execution frequency
- Files being read or modified
- Variables and command substitutions
- File permissions
- Output redirection
- Temporary files and their locations

A script can often be understood by reading its contents without executing it.

## 22. Bash Scripting Fundamentals

### Variables

Assign a value to a variable:

```bash
username="alice"
```

Access its value:

```bash
echo "$username"
```

Variable assignments must not contain spaces around the assignment operator.

Double quotes preserve spaces within expanded variable values.

### Command Substitution

Command substitution captures the standard output of a command.

```bash
current_user=$(whoami)
echo "$current_user"
```

The resulting value can be stored in a variable and reused within a script.

Command substitution removes trailing newline characters from the captured output.

### Combining Commands

Commands can be combined using pipes and command substitution.

```bash
checksum=$(echo hello | md5sum | cut -d ' ' -f 1)
echo "$checksum"
```

The pipeline performs three operations:

1. Generates the input string.
2. Calculates its MD5 digest.
3. Extracts the checksum from the resulting output.

The resulting checksum is stored in the variable.

### Execution Context

The same script may produce different results when executed by different users.

```bash
current_user=$(whoami)
echo "Executing as $current_user"
```

Understanding which user executes a script is important when analyzing scheduled tasks and privileged processes.

### Predictable Values

A script may generate filenames or other values from deterministic inputs.

```bash
username="alice"
checksum=$(echo "$username" | md5sum | cut -d ' ' -f 1)
```

The same input produces the same checksum.

Hashing predictable information does not make that information secret.

Sensitive temporary files should be protected through appropriate permissions and securely generated filenames.

---


## 23. Bash Loops

Loops allow a block of commands to be executed repeatedly.

### For Loop

```bash
for item in apple banana orange
do
    echo "$item"
done
```

### While Loop

```bash
count=1

while [ "$count" -le 5 ]
do
    echo "$count"
    count=$((count + 1))
done
```

### Loop Control Statements

| Statement | Description |
|---|---|
| `break` | Terminates the current loop |
| `continue` | Skips to the next iteration |

## 24. Bash Conditional Expressions

Conditional statements allow scripts to make decisions.

### If-Else Statement

```bash
number=10

if [ "$number" -gt 5 ]; then
    echo "Greater than five"
else
    echo "Five or less"
fi
```

### Numeric Comparison Operators

| Operator | Description |
|---|---|
| `-eq` | Equal to |
| `-ne` | Not equal to |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal to |
| `-le` | Less than or equal to |

### String Test Operators

| Operator | Description |
|---|---|
| `-n` | String is not empty |
| `-z` | String is empty |
| `=` | Strings are equal |
| `!=` | Strings are not equal |

### String Length

The `${#variable}` expression returns the length of a string.

```bash
message="Hello"

echo "${#message}"
```

Output:

```text
5
```

Spaces and embedded newline characters contribute to
the length of a string.

### Command Substitution

Command substitution captures standard output and
stores it in a variable.

```bash
output=$(echo "Hello World")

echo "$output"
```

### Important Distinctions

- A non-empty string does not necessarily indicate success.
- Standard output and standard error are separate streams.
- A program may report an unsuccessful operation through stdout.
- Redirecting stderr does not suppress stdout.
- Command output and command exit status are different concepts.

## 25. Scheduled Task and Authentication Security

### Scheduled Task Security

- Automated scripts should validate their inputs.
- File ownership and permissions must be properly enforced.
- Privileged processes should follow the principle of least privilege.
- Temporary files should not expose sensitive information.

### Authentication Security

- Short PINs have a limited number of possible combinations.
- Rate limiting helps prevent repeated authentication attempts.
- Authentication failures should be monitored.
- Credentials should never be committed to public repositories.

### SSH Key File Identification

The file command can identify recognizable SSH key formats.

```bash
file mykey
```

Possible output:

```text
mykey: OpenSSH private key
```

An ASCII text classification does not necessarily mean
that a key is invalid.

File identification is not cryptographic validation.

Changing a filename, extension or permissions does
not convert ordinary text into an SSH private key.

## 26. Git and Version Control

Git is a distributed version control system used to track changes to files and manage project history.

### Basic Git Commands

| Command | Description |
|---|---|
| `git init` | Initialize a repository |
| `git clone` | Clone an existing repository |
| `git status` | Display working directory status |
| `git log` | Display commit history |
| `git diff` | Display differences between versions |
| `git branch` | Manage branches |
| `git tag` | Manage tags |
| `git add` | Stage changes |
| `git commit` | Record staged changes |
| `git push` | Transfer local commits to a remote |
| `git pull` | Fetch and integrate remote changes |
| `git fetch` | Download remote objects and references |
| `git remote -v` | Display configured remotes |
| `git show` | Display information about a Git object |

### Cloning over SSH

```bash
git clone ssh://user@example.com:2222/project.git
```

The SSH URL specifies the username, hostname, port and repository path.

### Repository Structure

The `.git` directory contains internal repository data, including:

- Git objects
- References
- Repository configuration
- Commit history
- Staging area information

The working directory contains the checked-out files.

### Git Diff

Git diff displays changes between file versions.

```diff
-Old content
+New content
 Unchanged content
```

| Prefix | Meaning |
|---|---|
| `-` | Removed line |
| `+` | Added line |
| Space | Unchanged context line |

### Diff Hunk Headers

```diff
@@ -5,3 +5,4 @@
```

General syntax:

```text
@@ -old_start,old_count +new_start,new_count @@
```

The old version contains three lines starting at line five. The new version contains four lines starting at line five.

When the count is one, Git may omit it.

Example:

```diff
@@ -0,0 +1 @@
```

This indicates that one line was added where no previous lines existed.

Another example:

```diff
@@ -5,3 +5,4 @@
 Apple
 Banana
+Mango
 Orange
```

The old version contains three lines, while the new version contains four lines because Mango was added.

### Diff Index Headers

```diff
index 0000000..029ba42
```

| Component | Meaning |
|---|---|
| `0000000` | No previous blob |
| `..` | Separates old and new object hashes |
| `029ba42` | Abbreviated new blob hash |

A blob stores file contents independently of the filename.

### Git Objects

| Object | Purpose |
|---|---|
| Blob | Stores file contents |
| Tree | Stores directory structure and references |
| Commit | Records a snapshot and its metadata |
| Tag | Stores an annotated tag and its target reference |

A commit hash identifies a commit, whereas a blob hash identifies a file's stored contents.

### Git Branches

A branch is a movable reference to a commit.

Local branches exist within the local repository.

Remote-tracking branches represent the last known state of branches on a remote repository.

Remote-tracking references are updated through operations such as fetching.

### Git Tags

Tags provide named references to particular repository objects.

Two common types are:

- Lightweight tags: simple object references.
- Annotated tags: tag objects containing metadata, such as a message and tagger information.

Unlike branches, tags are generally intended to remain fixed.

Tags are commonly used to identify software releases.

### Git Workflow

```text
Working directory
        |
        | git add
        v
Staging area
        |
        | git commit
        v
Local repository
        |
        | git push
        v
Remote repository
```

Example:

```bash
git add README.md
git commit -m "Update documentation"
git push
```

### Git Ignore Rules

The `.gitignore` file specifies patterns for files that Git should normally leave untracked.

Example:

```gitignore
*.log
.env
.venv/
__pycache__/
```

Ignore rules do not automatically remove files that are already tracked.

### Version Control Security

- Never commit passwords, tokens or private keys.
- Removing a secret from a current file does not necessarily remove it from repository history.
- Rotate credentials that have been exposed.
- Review changes before committing and pushing.
- Restrict access to sensitive repositories.
- Git authentication and operating system account authentication are separate mechanisms.

## 27. Shell Internals and Parameter Expansion

### Shell Implementations

A shell is a command interpreter that provides an
interface between the user and the operating system.

| Shell | Description |
|---|---|
| `sh` | Bourne-style shell interface |
| `bash` | Bourne Again Shell |
| `dash` | Lightweight POSIX-compatible shell |
| `ash` | Almquist shell |
| `ksh` | Korn shell |
| `zsh` | Z shell |
| `fish` | Friendly Interactive Shell |

The name `sh` does not necessarily identify a specific
shell implementation.

On modern Linux systems, `/bin/sh` commonly points
to another compatible shell implementation.

### Identifying Shells

```bash
echo "$SHELL"
ls -l /bin/sh
ps -p $$
```

| Command | Purpose |
|---|---|
| `echo "$SHELL"` | Display the configured shell environment variable |
| `ls -l /bin/sh` | Inspect the system's sh executable or symbolic link |
| `ps -p $$` | Inspect the current shell process |

The configured login shell and the currently running
shell are not necessarily the same.

### Shell Variables

Shell variables store values that can be referenced
during shell execution.

```bash
NAME="Linux"
echo "$NAME"
```

Output:

```text
Linux
```

Variable assignments must not contain spaces around
the assignment operator.

Variable names are case-sensitive.

```bash
NAME="Linux"
name="Fedora"

echo "$NAME"
echo "$name"
```

Output:

```text
Linux
Fedora
```

### Environment Variables

Environment variables are passed to child processes
when those processes are launched.

```bash
export PROJECT="example"
```

| Variable | Description |
|---|---|
| `$HOME` | User's home directory |
| `$USER` | Username |
| `$SHELL` | Configured shell |
| `$PATH` | Executable search directories |
| `$PWD` | Current working directory |
| `$OLDPWD` | Previous working directory |
| `$TERM` | Terminal type |
| `$LANG` | Language and locale settings |

Useful commands:

```bash
env
printenv
printenv HOME
```

Remove a variable:

```bash
unset PROJECT
```

Shell variables are not automatically inherited by
child processes unless they are exported.

### Variable Expansion

Variable expansion replaces a variable reference
with its stored value.

```bash
FILE="report"
echo "${FILE}.txt"
```

Output:

```text
report.txt
```

Braces distinguish the variable name from adjacent
characters.

### Quoting and Expansion

```bash
NAME="Linux"

echo "$NAME"
echo '$NAME'
```

Output:

```text
Linux
$NAME
```

| Quoting | Behavior |
|---|---|
| Double quotes | Allow parameter expansion while preserving spaces |
| Single quotes | Preserve literal characters |
| Unquoted | May allow word splitting and pathname expansion |

Quoting is important when working with filenames
and variable values containing spaces.

### Special Shell Parameters

Shells provide predefined parameters that represent
information about their execution environment.

| Parameter | Description |
|---|---|
| `$0` | Shell or script invocation name |
| `$1`, `$2`, etc. | Positional arguments |
| `$#` | Number of positional arguments |
| `$@` | All positional arguments |
| `$*` | All positional arguments |
| `$$` | Shell process ID |
| `$?` | Exit status of the previous command |
| `$!` | PID of the most recent background job |
| `$-` | Current shell option flags |

Example:

```bash
echo "Hello"
echo "$?"
```

Output:

```text
Hello
0
```

An exit status of zero generally indicates successful
execution, while a nonzero status indicates failure
or another command-specific condition.

### Positional Arguments

A shell script can receive arguments when executed.

Example script:

```bash
#!/bin/bash

echo "Script: $0"
echo "First argument: $1"
echo "Argument count: $#"
```

Arguments allow scripts to process different inputs
without modifying their source code.

### Character Case Conversion

Linux command names and variable names are generally
case-sensitive.

The `tr` command can translate characters between
different character sets.

Convert lowercase characters to uppercase:

```bash
echo "Hello Linux" | tr '[:lower:]' '[:upper:]'
```

Output:

```text
HELLO LINUX
```

Convert uppercase characters to lowercase:

```bash
echo "HELLO LINUX" | tr '[:upper:]' '[:lower:]'
```

Output:

```text
hello linux
```

### Shell Input Processing

Shell input can undergo several forms of processing,
including:

- Parameter expansion
- Command substitution
- Arithmetic expansion
- Word splitting
- Pathname expansion
- Quote removal

The exact processing rules depend on the shell,
its operating mode and the quoting used.

The original input and the final arguments received
by a program are not necessarily identical.

### Restricted Shell Environments

Restricted environments attempt to limit the actions
available to a user.

Restrictions may involve:

- Custom login shells
- Limited command availability
- Input filtering
- Filesystem permissions
- Process privileges
- Environment restrictions

A custom prompt does not necessarily identify the
underlying shell implementation.

An execution error does not always indicate a lack
of filesystem permissions. Input processing and
command resolution can also affect execution.

### Security Considerations

- Input filtering alone is not a reliable security boundary.
- Shell expansion must be considered when processing input.
- Avoid passing untrusted input directly to shell interpreters.
- Apply the principle of least privilege.
- Enforce restrictions through operating system permissions.
- Keep authentication credentials out of source repositories.
- Perform security experiments only in authorized environments.

## Completion of OverTheWire Bandit

All 33 challenges have been completed.

Throughout the wargame, this reference has grown
to cover:

- Linux filesystem navigation
- File management and text processing
- Pipes and redirection
- Encoding and compression
- Linux permissions and process privileges
- SSH and secure file transfers
- Networking and TLS
- Service enumeration
- Terminal multiplexing
- Cron and scheduled tasks
- Bash scripting
- Git and version control
- Shell internals and parameter expansion

These notes form a foundation for continued learning
in Linux, systems programming and cybersecurity.

---

*OverTheWire Bandit completed: Level 0 → 33. 33/33 challenges completed. The cybersecurity journey continues.*
