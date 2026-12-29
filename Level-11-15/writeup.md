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

## Level 13–14: File Transfer, SSH Keys and Permissions

### 1. `scp` — Secure Copy Protocol

Used to securely transfer files between local and remote computers through SSH.

**Syntax:**
```bash
scp [options] source destination
```

**Example:**
```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private .
```

- `scp` — Starts secure file transfer.
- `-P 2220` — Specifies the SSH port.
- `user@host` — Remote username and hostname.
- `:` — Separates the remote host from its file path.
- `.` — Copies the file into the current local directory.

### 2. `ifconfig` — Network Interface Configuration

Displays network interface information, including IP addresses.

```bash
ifconfig
```

- `eth0` — Common name for a network interface.
- `inet` — Shows its IPv4 address.

### 3. `pwd` — Print Working Directory

Displays the full path of the directory you are currently in.

```bash
pwd
```

### 4. `chmod` — Change File Permissions

Used to modify permissions of files and directories.

**Permission values:**

| Number | Permission | Meaning |
|---|---|---|
| 0 | `---` | No permission |
| 1 | `--x` | Execute |
| 2 | `-w-` | Write |
| 3 | `-wx` | Write + Execute |
| 4 | `r--` | Read |
| 5 | `r-x` | Read + Execute |
| 6 | `rw-` | Read + Write |
| 7 | `rwx` | All permissions |

**Permission categories:**

- `u` — User/owner
- `g` — Group
- `o` — Others
- `a` — All users

**Examples:**

```bash
chmod g-r file.txt
```
Removes read permission from the group.

```bash
chmod a+rwx file.txt
```
Gives everyone read, write and execute permissions.

### 5. `ssh -i` — SSH Authentication Using a Private Key

The `-i` option specifies the private key file used for authentication.

**Syntax:**
```bash
ssh -i private_key username@hostname -p PORT
```

**Example:**
```bash
ssh -i /home/user/sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

- `-i` — Specifies the identity/private key file.
- `-p` — Specifies the SSH port (lowercase).

---

## Level 14–15: Netcat

### 6. `nc` — Netcat

Netcat is a command-line networking utility used to establish connections and send or receive data over a network.

**Syntax:**
```bash
nc [options] hostname port
```

**Example:**
```bash
nc localhost 30000
```

- `nc` — Runs Netcat.
- `localhost` — Connects to the same machine.
- `30000` — Specifies the destination port.

**Important terms:**

- `localhost` — Refers to the local machine; commonly resolves to `127.0.0.1` for IPv4.
- `port` — A logical endpoint used by network applications to communicate.
- `30000` — The destination port in this example.

### 7. `umask` — User File Creation Mode Mask

Controls which permissions are removed from the default permissions when new files and directories are created.

**Syntax:**
```bash
umask
```

Displays the current mask.

```bash
umask -S
```

Displays the mask in symbolic form.

**Permission categories:**

- `u` — User/owner
- `g` — Group
- `o` — Others

**Example:**
```bash
umask u+rw,g+w,o+wx
```

Changes the current mask using symbolic permissions.
