# Linux Learning Notes — Bandit Journey

A chronological collection of Linux commands, options and techniques learned while solving the [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) challenges.

These notes follow the order in which I encountered and learned each concept, rather than grouping commands alphabetically.

---

# Level 0 — Getting Started with SSH

## 1. `ssh` — Secure Shell

**Definition:** Connects to another computer remotely through an encrypted connection.

**Syntax:**
```bash
ssh username@hostname
```

**Useful options:**

| Option | Meaning |
|---|---|
| `-p` | Specify the SSH port. |
| `-l` | Specify the remote username. |
| `-i` | Specify a private key for authentication. |
| `-v` | Enable verbose output for troubleshooting. |

**Examples:**
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ssh -l bandit0 -p 2220 bandit.labs.overthewire.org
```

---

# Level 0 → 1 — Basic File Operations

## 2. `ls` — List Directory Contents

**Definition:** Displays files and directories present in the current or specified directory.

**Syntax:**
```bash
ls [options] [path]
```

**Options:**

| Option | Meaning |
|---|---|
| `-a` | Show all files, including hidden files. |
| `-l` | Display detailed file information. |
| `-h` | Show file sizes in human-readable format. |
| `-R` | List directories recursively. |

**Examples:**
```bash
ls
ls -a
ls -la
ls -lh
```

## 3. `cat` — Display File Contents

**Definition:** Reads and displays the contents of a file directly in the terminal.

**Syntax:**
```bash
cat [options] filename
```

**Options:**

| Option | Meaning |
|---|---|
| `-n` | Number all output lines. |
| `-b` | Number non-empty lines. |
| `-A` | Display non-printing characters. |

**Examples:**
```bash
cat readme
cat -n file.txt
```

---

# Level 1 → 2 — Handling Special Filenames

## 4. `./` — Current Directory Path

**Definition:** `./` represents the current working directory. It helps explicitly identify files, especially those whose names could be interpreted as command options.

**Example:**

```bash
cat ./-
```

Here, `./-` tells Linux that `-` is a filename, not an option.

## 5. Input Redirection — `<`

**Definition:** Redirects input from a file to a command instead of reading from standard input.

**Example:**
```bash
cat < -
```

## 6. `Tab` — Autocomplete

**Definition:** Automatically completes filenames, directory names and commands in the terminal.

**Method:**
- Type the first few characters.
- Press `Tab`.
- If multiple matches exist, press `Tab` again to see suggestions.

---

# Level 2 → 3 — Filenames Containing Spaces

## 7. Backslash `\` — Escape Characters

**Definition:** An escape character prevents the shell from interpreting certain characters in their usual special way.

**Example:**
```bash
cat spaces\ in\ this\ filename
```

Each space is escaped so the shell treats the entire name as one argument.

## 8. Quotation Marks `" "` — Group Text

**Definition:** Double quotes group multiple words into a single argument, preserving spaces in filenames.

**Example:**
```bash
cat "spaces in this filename"
```

**Two methods to remember:**

```bash
cat file\ name
cat "file name"
```

---

# Level 3 → 4 — Directories and Hidden Files

## 9. `cd` — Change Directory

**Definition:** Changes the current working directory in the terminal.

**Syntax:**
```bash
cd directory
```

**Useful methods:**

| Command | Meaning |
|---|---|
| `cd ..` | Move to the parent directory. |
| `cd ~` | Move to the home directory. |
| `cd /` | Move to the root directory. |
| `cd -` | Return to the previous directory. |

**Example:**
```bash
cd inhere
```

## 10. Hidden Files — `ls -a`

**Definition:** Linux files beginning with a dot (`.`) are hidden from normal directory listings.

**Command:**
```bash
ls -a
```

For detailed information:
```bash
ls -la
```

---

# Level 4 → 5 — Identifying File Types

## 11. `file` — Identify File Types

**Definition:** Determines the type of a file by examining its contents rather than relying only on its filename or extension.

**Syntax:**
```bash
file filename
```

**Example:**
```bash
file ./*
```

This checks the file types of all entries in the current directory.

## 12. Wildcards — `*`

**Definition:** The asterisk represents any sequence of characters and is used to match multiple filenames.

**Examples:**

```bash
ls *.txt
cat file*
file ./*
```

`*` is expanded by the shell before the command receives its arguments.

---

# Level 5 → 6 — Searching Files with `find`

## 13. `find` — Search Files and Directories

**Definition:** Searches for files and directories using conditions such as name, size, type, ownership and permissions.

**Syntax:**
```bash
find [path] [conditions]
```

### Searching by name

```bash
find /path/ -name "filename"
```

`-name` performs case-sensitive filename matching.

### Searching without case sensitivity

```bash
find /path/ -iname "filename"
```

`-iname` ignores uppercase and lowercase differences.

### Searching by size

```bash
find /path/ -size 50M
```

**Size units:**

| Unit | Meaning |
|---|---|
| `c` | Bytes |
| `k` | Kilobytes |
| `M` | Megabytes |
| `G` | Gigabytes |

**Size comparison:**

| Symbol | Meaning |
|---|---|
| `+` | Greater than |
| `-` | Less than |
| No symbol | Exact size |

Examples:
```bash
find /path/ -size 50M
find /path/ -size +1M
find /path/ -size -50M
find /path/ -size +1M -size -50M
```

### Searching by file type

```bash
find /path/ -type f
```

| Type | Meaning |
|---|---|
| `f` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `b` | Block device |
| `s` | Socket |

### Searching by owner

```bash
find /path/ -user root
```

`-user` searches for files belonging to a specified user.

### Searching by group

```bash
find /path/ -group root
```

`-group` searches for files belonging to a specified group.

### Searching by inode number

```bash
find /path/ -inum 12345
```

`-inum` searches for a file using its inode number.

### Searching by number of links

```bash
find /path/ -links 2
```

`-links` searches for files having a specified number of hard links.

### Searching by permissions

```bash
find /path/ -perm /u=x
```

`-perm` searches based on file permissions. `/u=x` matches files where the owner's execute permission is set.

### Searching filenames beginning with a letter

```bash
find /path/ -iname "a*"
```

Here, `a*` matches names beginning with the letter A or a.

### Searching files newer than another file

```bash
find /path/ -newer reference.txt
```

`-newer` finds files whose modification time is more recent than the reference file.

### Searching empty files and directories

```bash
find /path/ -empty
```

`-empty` identifies files and directories containing nothing.

### Searching and deleting empty files

```bash
find /path/ -type f -empty -exec rm {} \;
```

`-exec` executes a command on each matching result.

**Important:** `rm` permanently removes matching files. Always inspect search results before using deletion commands.

### Searching by modification time

```bash
find /path/ -mtime 15
```

`-mtime` searches according to modification age in days.

### Searching files within a size range

```bash
find /path/ -size +1M -size -50M
```

This searches for files larger than 1 MB and smaller than 50 MB.

### Other useful syntax encountered

| Expression | Meaning |
|---|---|
| `!` | Negates a condition. |
| `-executable` | Matches executable files. |
| `-exec` | Runs a command on matching files. |
| `{}` | Represents the current matching result in `-exec`. |
| `\;` | Marks the end of an `-exec` command. |

**Bandit example:**
```bash
find . -type f -size 1033c ! -executable
```

This searches for regular files of exactly 1033 bytes that are not executable.

---

# Level 6 → 7 — Searching Across the Filesystem

## 14. Root Directory — `/`

**Definition:** The root directory is the top-level directory of a Linux filesystem. Searching from `/` can cover the entire filesystem.

**Example:**
```bash
find /
```

## 15. Error Redirection — `2>/dev/null`

**Definition:** Redirects standard error (file descriptor 2) to `/dev/null`, suppressing error messages.

**Example:**
```bash
find / -user root 2>/dev/null
```

**Remember:**

| Symbol | Meaning |
|---|---|
| `>` | Redirect output. |
| `2>` | Redirect error output. |
| `/dev/null` | Discards redirected data. |

## 16. Combining `find` Conditions

Multiple conditions can be combined to narrow down search results.

**Example:**
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

This searches for a 33-byte file belonging to the specified user and group while hiding permission errors.

---

# Level 7 → 8 — Searching Text with `grep`

## 17. `grep` — Search Text Patterns

**Definition:** Searches files for lines containing a particular word, string or pattern.

**Syntax:**
```bash
grep [options] "pattern" filename
```

### Common options

| Option | Meaning |
|---|---|
| `-i` | Ignore case sensitivity. |
| `-v` | Display lines that do not match. |
| `-c` | Count matching lines. |
| `-w` | Match complete words only. |
| `-n` | Display matching line numbers. |
| `-r` | Search recursively in directories. |
| `-l` | Display filenames containing matches. |

### Examples

Search for a keyword:
```bash
grep "password" file.txt
```

Ignore case sensitivity:
```bash
grep -i "password" file.txt
```

Search everything except a particular keyword:
```bash
grep -v "password" file.txt
```

Count matching lines:
```bash
grep -c "password" file.txt
```

Match a complete word:
```bash
grep -w "root" file.txt
```

Display line numbers:
```bash
grep -n "root" file.txt
```

Search inside multiple files:
```bash
grep "keyword" directory/*
```

---

# Level 8 → 9 — Pipes, Sorting and Filtering

## 18. Pipe Operator — `|`

**Definition:** A pipe sends the standard output of one command directly as the standard input of another command.

**Syntax:**
```bash
command1 | command2
```

**Example:**
```bash
cat file.txt | grep -v "a"
```

Here, `cat` displays the file and `grep` filters out matching lines.

## 19. `sort` — Sort Lines

**Definition:** Arranges lines of text in alphabetical, numerical or reverse order.

**Syntax:**
```bash
sort [options] filename
```

### Common options

| Option | Meaning |
|---|---|
| `-r` | Reverse sorting order. |
| `-n` | Numerical sorting. |
| `-f` | Ignore case distinctions while sorting. |
| `-u` | Remove duplicate lines while sorting. |
| `-k` | Sort using a specified field. |

**Examples:**
```bash
sort file.txt
sort -r file.txt
sort -n numbers.txt
sort -f names.txt
sort -u file.txt
```

## 20. `uniq` — Identify Repeated Lines

**Definition:** Filters repeated adjacent lines and identifies unique or duplicated entries.

**Syntax:**
```bash
uniq [options] filename
```

### Common options

| Option | Meaning |
|---|---|
| `-c` | Count occurrences of each adjacent group. |
| `-d` | Display repeated lines. |
| `-u` | Display lines occurring only once among adjacent groups. |

**Examples:**
```bash
uniq file.txt
uniq -c file.txt
uniq -d file.txt
uniq -u file.txt
```

### Important: Why combine `sort` and `uniq`?

`uniq` only compares adjacent lines. If duplicates are scattered throughout a file, it cannot identify all of them.

**Better approach:**
```bash
sort data.txt | uniq -u
```

`sort` groups identical lines together, allowing `uniq -u` to identify lines that occur exactly once in the entire file.

---

# Level 9 → 10 — Extracting Readable Information

## 21. `strings` — Extract Human-Readable Text

**Definition:** Extracts printable character sequences from binary files. Useful when searching for readable information inside files that otherwise look unreadable.

**Syntax:**
```bash
strings filename
```

**Example:**
```bash
strings data.bin
```

---

# Level 10 → 11 — Base64 Encoding and Decoding

## 22. `echo` — Display Text

**Definition:** Displays a string or variable value in the terminal. It can also pass text to another command through a pipe.

**Syntax:**
```bash
echo "text"
```

**Example:**
```bash
echo "naman"
```

## 23. `base64` — Encoding and Decoding

**Definition:** Converts data into Base64 representation and decodes Base64 data back into its original form. Base64 is encoding, not encryption.

**Syntax:**
```bash
base64 [options] [filename]
```

### Important option

| Option | Meaning |
|---|---|
| `-d` | Decode Base64 data. |

### Examples

Encode:
```bash
echo "naman" | base64
```

Decode:
```bash
echo "bmFtYW4K" | base64 -d
```

Encode a file:
```bash
base64 file.txt
```

Decode a file:
```bash
base64 -d encoded.txt
```

---

# Level 11 → 12 — Character Translation and ROT13

## 24. `tr` — Translate or Delete Characters

**Definition:** Translates, deletes or squeezes characters from standard input. Useful for character substitution and simple cipher transformations.

**Syntax:**
```bash
tr [options] SET1 [SET2]
```

### Common options

| Option | Meaning |
|---|---|
| `-d` | Delete specified characters. |
| `-s` | Squeeze repeated characters into one. |
| `-c` | Complement the specified character set. |

### Examples

Convert lowercase into uppercase:
```bash
cat file.txt | tr '[a-z]' '[A-Z]'
```

Convert uppercase into lowercase:
```bash
cat file.txt | tr '[A-Z]' '[a-z]'
```

Delete digits:
```bash
echo "abc123" | tr -d '0-9'
```

### ROT13 Transformation

ROT13 shifts each alphabetic character by 13 positions.

```bash
cat decode.txt | tr '[a-zA-Z]' '[b-za-aB-ZA-A]'
```

**Concept learned:** A simple substitution cipher can be decoded using character translation.

---

# Level 12 → 13 — Hexadecimal Conversion and Compression

## 25. `xxd` — Hexadecimal Dump

**Definition:** Converts file contents into a hexadecimal representation and can reverse a hexadecimal dump back into its original binary form.

**Syntax:**
```bash
xxd [options] filename
```

### Common options

| Option | Meaning |
|---|---|
| `-r` | Reverse a hexadecimal dump. |
| `-p` | Display plain hexadecimal output. |
| `-l` | Limit the number of bytes displayed. |
| `-s` | Start at a specified offset. |

**Examples:**

Convert file into hexadecimal:
```bash
xxd data
```

Reverse hexadecimal representation:
```bash
xxd -r hexfile
```

Display plain hexadecimal:
```bash
xxd -p data
```

## 26. `mv` — Move or Rename Files

**Definition:** Moves files or directories between locations and renames existing files.

**Syntax:**
```bash
mv [options] source destination
```

**Common options:**

| Option | Meaning |
|---|---|
| `-i` | Ask before overwriting. |
| `-f` | Force the operation. |
| `-n` | Do not overwrite existing files. |
| `-v` | Display the operation performed. |

**Examples:**
```bash
mv old.txt new.txt
mv data data.gz
mv file.txt /home/user/
```

## 27. `gzip` — Gzip Compression

**Definition:** Compresses files using the Gzip compression format, generally producing files with the `.gz` extension.

**Syntax:**
```bash
gzip [options] filename
```

**Common options:**

| Option | Meaning |
|---|---|
| `-d` | Decompress a file. |
| `-k` | Keep the original file. |
| `-v` | Display compression details. |

**Examples:**
```bash
gzip file.txt
gzip -d file.txt.gz
gzip -k file.txt
```

## 28. `bzip2` — Bzip2 Compression

**Definition:** Compresses files using the Bzip2 compression format, generally producing files with the `.bz2` extension.

**Syntax:**
```bash
bzip2 [options] filename
```

**Common options:**

| Option | Meaning |
|---|---|
| `-d` | Decompress a file. |
| `-k` | Keep the original file. |
| `-v` | Display compression details. |

**Examples:**
```bash
bzip2 file.txt
bzip2 -d file.txt.bz2
bzip2 -k file.txt
```

## 29. `tar` — Tape Archive

**Definition:** Combines multiple files and directories into a single archive. It can also extract files from an existing archive.

**Syntax:**
```bash
tar [options] archive_name files
```

### Common options

| Option | Meaning |
|---|---|
| `-c` | Create a new archive. |
| `-x` | Extract an archive. |
| `-v` | Display files being processed. |
| `-f` | Specify the archive filename. |
| `-t` | List archive contents. |
| `-z` | Use Gzip compression. |
| `-j` | Use Bzip2 compression. |

### Examples

Create an archive:
```bash
tar -cf archive.tar directory/
```

Create an archive with verbose output:
```bash
tar -cvf backup.tar Documents/
```

Extract an archive:
```bash
tar -xf archive.tar
```

List archive contents:
```bash
tar -tf archive.tar
```

Create a Gzip-compressed archive:
```bash
tar -czf archive.tar.gz directory/
```

Create a Bzip2-compressed archive:
```bash
tar -cjf archive.tar.bz2 directory/
```

**Command used during Bandit:**
```bash
tar xf data6
```
## Level 13–14: File Transfer, SSH Keys and Permissions

### 1. `scp` — Secure Copy
Transfers files securely between local and remote computers using SSH.

**Syntax:**
```bash
scp [options] source destination
```

**Example:**
```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private .
```

- `-P` — Specifies the SSH port.
- `user@host` — Remote username and hostname.
- `:` — Separates the remote host from the file path.
- `.` — Current local directory (destination).

### 2. `ifconfig` — Network Interface Configuration
Displays network interfaces and their IP addresses.

```bash
ifconfig
```

- `eth0` — A common network interface name.
- `inet` — Displays the IPv4 address.

### 3. `pwd` — Print Working Directory
Displays the full path of the current directory.

```bash
pwd
```

### 4. `chmod` — Change File Permissions
Changes permissions of files and directories.

**Permission values:**

| Number | Permission |
|---|---|
| 0 | `---` No permission |
| 1 | `--x` Execute |
| 2 | `-w-` Write |
| 3 | `-wx` Write + Execute |
| 4 | `r--` Read |
| 5 | `r-x` Read + Execute |
| 6 | `rw-` Read + Write |
| 7 | `rwx` All permissions |

**Permission categories:**
- `u` — User/owner
- `g` — Group
- `o` — Others
- `a` — All

**Examples:**
```bash
chmod g-r file.txt
```
Removes read permission from the group.

```bash
chmod a+rwx file.txt
```
Gives everyone read, write and execute permissions.

### 5. `ssh -i` — SSH Using a Private Key
Connects to a remote system using a specified private key.

**Syntax:**
```bash
ssh -i private_key username@hostname -p PORT
```

**Example:**
```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

- `-i` — Specifies the private key.
- `-p` — Specifies the SSH port (lowercase).

---

## Level 14–15: Netcat

### 6. `nc` — Netcat
A networking utility used to establish connections and send or receive data.

**Syntax:**
```bash
nc hostname port
```

**Example:**
```bash
nc localhost 30000
```

- `localhost` — Refers to the same machine (commonly `127.0.0.1` for IPv4).
- `30000` — Destination port.
- `nc` — Starts Netcat.

### 7. `umask` — User File Creation Mode Mask
Controls which permissions are removed from the default permissions of newly created files and directories.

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

**Note:** `umask` affects newly created files and directories; it does not change permissions of existing files.


# Current Progress

| Level | Concepts encountered | Status |
|---|---|---|
| 0 | SSH | ✅ |
| 0–1 | `ls`, `cat` | ✅ |
| 1–2 | `./`, input redirection | ✅ |
| 2–3 | Escaping spaces, quotation marks, Tab | ✅ |
| 3–4 | `cd`, hidden files, `ls -a` | ✅ |
| 4–5 | `file`, wildcards | ✅ |
| 5–6 | `find` and file properties | ✅ |
| 6–7 | Root search, error redirection | ✅ |
| 7–8 | `grep` | ✅ |
| 8–9 | Pipes, `sort`, `uniq` | ✅ |
| 9–10 | `strings` | ✅ |
| 10–11 | `echo`, `base64` | ✅ |
| 11–12 | `tr`, ROT13 | ✅ |
| 12–13 | `xxd`, `mv`, `gzip`, `bzip2`, `tar` | ✅ |
| 13–14 | Upcoming | ✅ |
| 14–15 | Upcoming | ✅ |

---

## References

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [GNU Coreutils Documentation](https://www.gnu.org/software/coreutils/manual/)
- [GNU Findutils Documentation](https://www.gnu.org/software/findutils/manual/)

---

*These notes document my learning process while solving Bandit. I'll continue adding commands and techniques in the order I encounter them.*
