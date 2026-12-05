# Bandit Level 12 → 13

## Objective
Find the password stored in `data.txt`, which contains a hexadecimal dump of a file that has been repeatedly compressed and archived.

## Solution

### 1. Create a working directory

```bash
mkdir /tmp/bandit12
cp data.txt /tmp/bandit12/
cd /tmp/bandit12
```

### 2. Reverse the hexadecimal dump

Use `xxd -r` to reconstruct the original binary file:

```bash
xxd -r data.txt > data
```

Identify its format:

```bash
file data
```

### 3. Extract the nested files

The reconstructed file contains multiple layers of compression and archiving.

Use `file` after every extraction to identify the next format.

The general commands used are:

**For Gzip files:**
```bash
gzip -d filename.gz
```

**For Bzip2 files:**
```bash
bzip2 -d filename.bz2
```

**For XZ files:**
```bash
xz -d filename.xz
```

**For TAR archives:**
```bash
tar -xf filename.tar
```

Rename files with the appropriate extensions when necessary, since some compression tools expect them.

Repeat the identification and extraction process until the final file contains readable text.

### 4. Retrieve the password

Display the final text file:

```bash
cat final_file
```

The output contains the password for the next level.

## Concepts Learned

- `xxd -r` reverses a hexadecimal dump into binary data.
- `file` identifies file formats based on their contents.
- `gzip` decompresses Gzip files.
- `bzip2` decompresses Bzip2 files.
- `xz` decompresses XZ files.
- `tar` extracts archived files.
- `mv` renames files and changes their extensions.
- `/tmp` provides temporary storage for working files.

## Key Takeaway

File extensions alone cannot reliably identify a file's format. The `file` command is useful for identifying unknown data, while compression and archive utilities help extract nested layers.

This level demonstrates how frustrating this stuff can get, man oh man was i annoyed on this one (T_T)
