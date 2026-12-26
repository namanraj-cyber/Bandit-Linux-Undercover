# Bandit Levels 11–15

## Overview

These levels introduced me to character substitution, hexadecimal conversion, file compression and archive extraction.

**Current progress:** Completed Level 12 → 13. Levels 13 → 15 are pending.

### Level 11 → Level 12: ROT13 and Character Translation

**tr command**

The `tr` command translates, deletes or squeezes characters.

**Syntax:**

```bash
tr [options] "set1" "set2"
```

Useful options:

| Option | Purpose |
|---|---|
| `-d` | Delete specified characters |
| `-s` | Squeeze repeated characters |

**Example 1: ROT13**

```bash
cat decode.txt | tr '[a-zA-Z]' '[b-za-aB-ZA-A]'
```

This shifts each alphabetic character by 13 positions.

**Example 2: Convert lowercase to uppercase**

```bash
cat decode.txt | tr '[a-z]' '[A-Z]'
```

**Concept learned:** Character substitution and ROT13 decoding using the Linux terminal.

### Level 12 → Level 13: Hexadecimal Conversion and Compression

This level introduced me to working with hexadecimal data and different compression formats.

#### 1. xxd command

The `xxd` command creates hexadecimal dumps of files.

**Syntax:**

```bash
xxd filename
```

To reverse a hexadecimal dump:

```bash
xxd -r hexfile
```

**Concept learned:** Converting between binary file contents and their hexadecimal representation.

#### 2. mv command

Used to move or rename files.

**Syntax:**

```bash
mv old_name new_name
```

Example:

```bash
mv data data.gz
```

#### 3. gzip

Used for Gzip compression and decompression.

| Command | Purpose |
|---|---|
| `gzip file.txt` | Compress a file |
| `gzip -d file.txt.gz` | Decompress a file |
| `gzip -k file.txt` | Compress while keeping the original |

#### 4. bzip2

Another compression utility.

| Command | Purpose |
|---|---|
| `bzip2 file.txt` | Compress a file |
| `bzip2 -d file.txt.bz2` | Decompress a file |
| `bzip2 -k file.txt` | Keep the original file |

#### 5. tar command

`tar` stands for Tape Archive.

It is used to collect multiple files and directories into a single archive.

Example directory:

```text
CTF/
├── password.txt
├── notes.txt
└── image.png
```

Creating an archive:

```bash
tar -cf archive.tar CTF/
```

Another example:

```bash
tar -cvf backup.tar Documents/
```

**Command breakdown:**

| Option | Meaning |
|---|---|
| `-c` | Create an archive |
| `-v` | Display files being processed |
| `-f` | Specify archive filename |
| `-x` | Extract an archive |

Extracting an archive:

```bash
tar xf data6
```

## Key Takeaways

- Character translation using `tr`.
- ROT13 decoding.
- Hexadecimal conversion using `xxd`.
- File renaming using `mv`.
- Compression using `gzip` and `bzip2`.
- Archive creation and extraction using `tar`.

## Upcoming Levels

- [ ] Level 13 → 14
- [ ] Level 14 → 15

I'll update this section as I solve the remaining challenges.

**Commands covered:** `tr`, `xxd`, `mv`, `gzip`, `bzip2`, `tar`.
