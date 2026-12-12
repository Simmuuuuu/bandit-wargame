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
| `-name "filename"` | Match filename |
| `-iname "filename"` | Case-insensitive filename matching |
| `-size 1033c` | Match an exact size in bytes |
| `-user username` | Match file owner |
| `-group groupname` | Match group ownership |
| `-executable` | Match executable files |
| `! -executable` | Exclude executable files |

Example:

```bash
find / -type f -user username -size 33c 2>/dev/null
```

### Suppressing Errors

```bash
2>/dev/null
```

Redirects standard error to `/dev/null`, discarding error messages such as permission-denied errors.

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
| `\|` | Pass output from one command to another |

Examples:

```bash
echo "Hello" > file.txt
echo "World" >> file.txt
sort data.txt | uniq -u
```

### Here Documents

Write multiline content directly into a file:

```bash
cat > notes.md <<'EOF'
# My Notes

Learning Linux commands.
EOF
```

Quoting the delimiter prevents shell variable and command expansion within the supplied content.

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
| `-quiet` | Suppress most diagnostics and disable interactive commands |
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

### Interactive Command Handling

OpenSSL may interpret certain input characters as interactive commands.

For example, an uppercase `K` can trigger a TLS KeyUpdate operation instead of transmitting the intended application data.

The `-quiet` option disables this interactive command handling.

### Hashing

```bash
openssl dgst -sha256 file.txt
openssl dgst -sha512 file.txt
```

Hashing produces a one-way digest and is not encryption.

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
| Open | A service is accepting connections |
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

### Real and Effective User IDs

- Real UID identifies the user who initiated the process.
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
- `~` represents the home directory.
- `.` represents the current directory.
- `..` represents the parent directory.

### Networking

- `localhost` refers to the local machine.
- `127.0.0.1` is the IPv4 loopback address.
- `::1` is the IPv6 loopback address.
- Ports identify network communication endpoints.
- TCP provides reliable, connection-oriented communication.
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
```

Reading documentation, experimenting with commands, and investigating errors are essential parts of independent technical learning.

---

*Updated through Bandit Level 19 → 20. This reference will continue to grow alongside my Linux and cybersecurity journey.*

---

## Cron and Scheduled Tasks

Cron is a Linux daemon that executes commands
and scripts at scheduled intervals.

### Important Locations

| Path | Purpose |
|---|---|
| `/etc/crontab` | System-wide cron configuration |
| `/etc/cron.d/` | Individual system cron configurations |
| `/etc/cron.daily/` | Daily maintenance scripts |
| `/etc/cron.hourly/` | Hourly maintenance scripts |
| `/etc/cron.weekly/` | Weekly maintenance scripts |
| `/etc/cron.monthly/` | Monthly maintenance scripts |

### Commands

| Command | Description |
|---|---|
| `crontab -l` | List personal cron jobs |
| `crontab -e` | Edit personal cron jobs |
| `crontab -r` | Remove all personal cron jobs |
| `man 5 crontab` | Display cron syntax documentation |

### Cron Syntax

System cron jobs follow this format:

minute hour day month weekday user command

| Expression | Frequency |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every five minutes |
| `*/30 * * * *` | Every thirty minutes |
| `0 * * * *` | Every hour |
| `0 0 * * *` | Every midnight |
| `@reboot` | When the cron daemon starts |

System cron jobs specify the executing user.
Personal cron jobs execute as the crontab owner.

## Output Redirection

| Operator | Description |
|---|---|
| `>` | Redirect stdout, overwriting the destination |
| `>>` | Append stdout to the destination |
| `2>` | Redirect stderr |
| `&>` | Redirect stdout and stderr in Bash |
| `2>&1` | Redirect stderr to the current stdout destination |
| `/dev/null` | Discard data written to this device |
| `&&` | Execute the next command only after success |

Redirecting output to /dev/null does not prevent
a command from executing or modifying files.

## Find: Advanced Options

| Option | Description |
|---|---|
| `-amin +60` | Access age exceeds 60 whole minutes |
| `-mmin +60` | Modification age exceeds 60 whole minutes |
| `-cmin +60` | Status-change age exceeds 60 whole minutes |
| `-atime` | Access age in days |
| `-mtime` | Modification age in days |
| `-ctime` | Inode status-change age in days |
| `-type f` | Match regular files |
| `-type d` | Match directories |
| `-type l` | Match symbolic links |
| `-empty` | Match empty files or directories |
| `-delete` | Delete matching entries |

Note: ctime represents inode status-change time,
not file creation time.

## Terminal Multiplexing: tmux

tmux allows multiple terminal windows and panes
within a single terminal session.

| Command | Description |
|---|---|
| `tmux` | Start a session |
| `tmux ls` | List existing sessions |
| `tmux attach` | Attach to an existing session |
| `tmux new -s lab` | Create a named session |
| `TERM=xterm-256color tmux` | Start with an alternative terminal definition |

### Keyboard Shortcuts

The default prefix is Ctrl+b.

| Shortcut after prefix | Description |
|---|---|
| `c` | Create a window |
| `%` | Split into side-by-side panes |
| `"` | Split into top-and-bottom panes |
| Arrow keys | Switch between panes |
| `n` | Next window |
| `p` | Previous window |
| `z` | Toggle pane zoom |
| `d` | Detach from the session |

## Netcat: Bidirectional Communication

Netcat transfers streams of bytes over network
connections. It is not limited to file transfers.

By default, Netcat reads from stdin and writes
received data to stdout.

Example listener:

    nc -l 54321

Example client:

    nc localhost 54321

Once connected, both endpoints can exchange text.

Input can be supplied through keyboard input,
pipes or file redirection.

## User Identification

### whoami

Displays the effective username of the executing
process.

    whoami

A script executed by another user may produce
different results depending on its execution context.

## Bash Variables and Command Substitution

Assign a variable:

    username="alice"

Access its value:

    echo "$username"

Store the output of a command:

    current_user=$(whoami)

Command substitution allows command output to be
captured and reused within a script.

## MD5 Hashing

The md5sum command generates a 128-bit MD5 digest,
represented using 32 hexadecimal characters.

    md5sum example.txt

Hash a string:

    echo hello | md5sum

Identical input produces identical output.
The newline added by echo also affects the hash.

MD5 is cryptographically broken and should not
be used for secure password storage or modern
cryptographic integrity verification.

## Text Processing: cut

The cut command extracts selected portions of text.

| Option | Description |
|---|---|
| `-d` | Specify a delimiter |
| `-f` | Select fields |
| `-c` | Select character positions |
| `-b` | Select byte positions |

Examples:

    echo "alice:1000:linux" | cut -d ':' -f 1

Output:

    alice

Extract only an MD5 checksum:

    echo hello | md5sum | cut -d ' ' -f 1

The first field contains the checksum, while the
remaining output identifies the input source.

## Linux Permissions: Numeric Mode

| Value | Permission |
|---|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |
| 0 | No permissions |

Example:

    chmod 644 example.txt

Permissions:

- Owner: read and write
- Group: read
- Others: read

Reading, writing and executing are independent
permissions.

## Security Lessons: Levels 20-23

- A network listener can be created rather than discovered.
- TCP connections support bidirectional communication.
- Privileged processes may expose sensitive information.
- Reading a script does not require executing it.
- Execution context affects script behaviour.
- Predictable hashes do not provide confidentiality.
- Sensitive temporary files require proper access controls.
- Discarding terminal output does not prevent side effects.
- Understanding a program is often more useful than
  attempting to exploit it immediately.

