# Bandit Levels 6–10

## Overview

These levels helped me understand how to search across Linux directories, filter text, identify unique lines and extract useful information from files.

### Level 6 → Level 7: Searching Across the Filesystem

**Objective:** Find a file somewhere on the server based on ownership, group and size.

**Command:**

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

**Command breakdown:**

| Option | Purpose |
|---|---|
| `find /` | Search from the root directory |
| `-user` | Match file owner |
| `-group` | Match file group |
| `-size 33c` | Match an exact size of 33 bytes |
| `2>/dev/null` | Suppress permission error messages |

**Concept learned:** Searching across the filesystem using multiple conditions.

### Level 7 → Level 8: Searching Text with grep

Learned to use `grep` to search for specific text inside files.

**Basic syntax:**

```bash
grep "keyword" filename
```

Other useful options:

```bash
grep -i "keyword" file.txt
grep -v "keyword" file.txt
grep -c "keyword" file.txt
grep -w "keyword" file.txt
grep -n "keyword" file.txt
```

| Option | Purpose |
|---|---|
| `-i` | Ignore case sensitivity |
| `-v` | Display lines that don't match |
| `-c` | Count matching lines |
| `-w` | Match whole words |
| `-n` | Display line numbers |

Searching multiple files:

```bash
grep "keyword" directory/*
```

### Level 8 → Level 9: Pipes, Sorting and Unique Lines

**Pipes (`|`)**

A pipe passes the output of one command as input to another command.

Example:

```bash
cat file.txt | grep -v "a"
```

**sort command**

```bash
sort filename
sort -r filename
sort -n filename
sort -f filename
```

| Option | Purpose |
|---|---|
| `-r` | Reverse sorting order |
| `-n` | Numeric sorting |
| `-f` | Ignore case distinctions while sorting |

**uniq command**

Used to identify repeated and unique adjacent lines.

Syntax:

```bash
uniq [options] [input_file] [output_file]
```

Useful options:

| Option | Purpose |
|---|---|
| `-c` | Count occurrences |
| `-d` | Display repeated lines |
| `-u` | Display lines that occur only once among adjacent groups |

**Important observation:**

Running:

```bash
uniq -u data.txt
```

doesn't identify duplicates scattered throughout the file because `uniq` only compares adjacent lines.

A better approach:

```bash
sort data.txt | uniq -u
```

Sorting groups identical lines together, allowing `uniq -u` to identify lines occurring exactly once.

### Level 9 → Level 10: Extracting Human-Readable Strings

**strings command**

Used to extract human-readable text from files that may contain binary data.

**Syntax:**

```bash
strings filename
```

**Concept learned:** Binary files may contain readable text that can be extracted without displaying the entire binary content.

### Level 10 → Level 11: Base64 Encoding and Decoding

**Base64** is an encoding method that represents binary data using printable characters.

Encoding:

```bash
echo "naman" | base64
```

Decoding:

```bash
echo "bmFtYW4K" | base64 -d
```

Useful commands:

| Command | Purpose |
|---|---|
| `base64` | Encode data |
| `base64 -d` | Decode Base64 data |

**Concept learned:** Recognising and decoding Base64-encoded information.

## Key Takeaways

- Searching files using ownership and size.
- Using `grep` for text searching.
- Understanding pipes and command chaining.
- Sorting and filtering duplicate lines.
- Extracting readable strings from binary files.
- Encoding and decoding Base64.

**Commands covered:** `find`, `grep`, `sort`, `uniq`, `strings`, `base64`.
