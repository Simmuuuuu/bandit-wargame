# Linux Commands & Concepts

A collection of Linux commands, options, and concepts learned while working through OverTheWire Bandit.

## 1. Navigation & Directory Listing

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists directory contents |
| `ls -a` | Shows hidden files |
| `ls -l` | Displays detailed file information |
| `ls -la` | Shows all files, including hidden ones, in detailed format |
| `cd directory` | Changes the current directory |
| `cd ..` | Moves to the parent directory |

## 2. Reading & Handling Files

| Command | Description |
|---|---|
| `cat file` | Displays file contents |
| `file filename` | Identifies the type of a file |
| `strings file` | Extracts printable strings from a file |
| `base64 -d file` | Decodes Base64-encoded content |

### Special Filename Handling

Filenames containing spaces or special characters need careful handling.

```bash
cat "file name"
cat file\ name
cat ./-
```

- Quotes treat the enclosed text as a single argument.
- Backslashes escape special characters.
- `./` specifies a file in the current directory, preventing names such as `-` from being interpreted as command options.

## 3. Searching Files

### `find`

Searches for files and directories.

```bash
find /path -type f
```

Useful options:

| Option | Description |
|---|---|
| `-type f` | Regular files |
| `-type d` | Directories |
| `-name "filename"` | Search by filename |
| `-size 1033c` | Match an exact size of 1033 bytes |
| `-user username` | Match file owner |
| `-group groupname` | Match group ownership |
| `-executable` | Match executable files |
| `! -executable` | Exclude executable files |

Example:

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

### Handling Permission Errors

```bash
2>/dev/null
```

Redirects standard error (`stderr`) to `/dev/null`, suppressing error messages such as `Permission denied`.

## 4. Searching Text

### `grep`

Searches for matching text or patterns.

```bash
grep "keyword" file.txt
```

Example:

```bash
strings data.txt | grep "=="
```

## 5. Sorting & Filtering

| Command | Description |
|---|---|
| `sort file` | Sorts lines alphabetically |
| `uniq file` | Removes adjacent duplicate lines |
| `uniq -u` | Displays lines that occur only once |

Example:

```bash
sort data.txt | uniq -u
```

**Important:** `uniq` only detects adjacent duplicates, which is why `sort` is commonly used before it.

## 6. Pipes & Redirection

### Pipes (`|`)

Passes the output of one command as input to another.

```bash
command1 | command2
```

Example:

```bash
strings data.txt | grep "keyword"
```

### Output Redirection

| Operator | Description |
|---|---|
| `>` | Writes output to a file, overwriting existing content |
| `>>` | Appends output to a file |
| `2>` | Redirects standard error |
| `2>/dev/null` | Discards standard error |

### Here Documents

Useful for writing multiline content into files.

```bash
cat > notes.md <<'EOF'
# My Notes

Learning Linux commands.
EOF
```

The closing `EOF` marks the end of the input.

## 7. Encoding

### Base64

Base64 is an encoding format, not encryption.

```bash
base64 file.txt
```

Encodes file contents.

```bash
base64 -d file.txt
```

Decodes Base64 content.

## 8. Important Concepts

- **Hidden files:** Linux files beginning with `.` are hidden by default.
- **File ownership:** Every file has an owner and an associated group.
- **File permissions:** Control who can read, write, or execute a file.
- **Wildcards:** `*` matches multiple characters and can represent multiple filenames.
- **Standard streams:** `stdin` (0), `stdout` (1), and `stderr` (2).
- **Absolute paths:** Begin from the root directory `/`.
- **Relative paths:** Are interpreted from the current working directory.

---

*This reference will grow as I progress through Bandit and explore more Linux commands.*
