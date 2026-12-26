# Bandit Levels 0–5

## Overview

These levels introduced me to basic Linux terminal operations, SSH connections, file navigation and handling unusual filenames.

### Level 0 → Level 1: Basic SSH and File Reading

**Objective:** Connect to the Bandit server and retrieve the password stored in the `readme` file.

**Commands learned:**

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls
cat readme
```

**Concepts learned:**
- SSH (Secure Shell) for remote login.
- `ls` to list directory contents.
- `cat` to display file contents.

### Level 1 → Level 2: Handling Special Filenames

**Objective:** Read a file literally named `-`.

A filename beginning with a hyphen can be interpreted as a command-line option.

**Solution:**

```bash
cat ./-
```

Alternative:

```bash
cat < -
```

**Concept learned:** Using `./` to explicitly identify a file in the current directory.

### Level 2 → Level 3: Filenames Containing Spaces

**Objective:** Read a file whose filename contains spaces.

**Methods learned:**

Using backslashes:

```bash
cat spaces\ in\ this\ filename
```

Using quotation marks:

```bash
cat "spaces in this filename"
```

**Concept learned:** Escaping special characters and handling filenames containing spaces.

### Level 3 → Level 4: Hidden Files

**Objective:** Find a hidden file inside the `inhere` directory.

**Commands:**

```bash
cd inhere
ls -a
```

**Concepts learned:**
- `cd` to change directories.
- `ls -a` to display hidden files.
- Linux hidden filenames generally begin with a dot (`.`).

### Level 4 → Level 5: Identifying File Types

**Objective:** Find the only human-readable file among several files.

**Command:**

```bash
file ./*
```

After identifying the ASCII text file:

```bash
cat ./-file07
```

The exact file may vary.

**Concept learned:** Using the `file` command to identify file formats and determine whether files contain readable text.

### Level 5 → Level 6: Searching Using File Properties

**Objective:** Find a human-readable, 1033-byte, non-executable file inside `inhere`.

**Command:**

```bash
find . -type f -size 1033c ! -executable
```

Alternative approach:

```bash
find . -type f -size 1033c ! -executable -exec cat {} \;
```

**Concepts learned:**
- Searching with `find`.
- Filtering by file type.
- Searching by exact size.
- Excluding executable files.
- Executing commands on search results using `-exec`.

## Key Takeaways

By completing these levels, I became familiar with:
- Remote Linux access through SSH.
- Basic terminal navigation.
- Reading files.
- Hidden files.
- Special filenames.
- Identifying file types.
- Searching using multiple file conditions.

**Commands covered:** `ssh`, `ls`, `cat`, `cd`, `file`, `find`.
