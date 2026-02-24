
# Password Cracking with John the Ripper & Hashcat

## The /etc/shadow File Format
The `/etc/shadow` file stores hashed passwords for local user accounts. Each line represents one account and contains nine fields separated by colons.
```
username:$id$salt$hash:lastchanged:min:max:warn:inactive:expire:reserved
```

- `username` - The login name
- `$id$salt$hash` - The password field (broken down below)
- `lastchanged` - Days since epoch when password was last changed
- `min / max` - Min/max days between password changes
- `warn` - Days before expiry to warn the user
- `inactive / expire` - Account inactivity/expiration
- `reserved` - Unused


The salt and rounds (where present, e.g. `$6$rounds=65536$...`) directly affect cracking speed. Higher `round` counts slow down both legitimate logins and offline cracking attempts.

### The Password Field in Detail

The password field uses the format: `$algorithm_id$salt$hash`

```
$6$rounds=5000$s4lt3xample$<hash_string>
```

| Component | Example | Meaning |
|---|---|---|
| Algorithm ID | `$6$` | Hash algorithm in use (see [Hash Algorithms](|
| Salt | `s4lt3xample` | Random value mixed in before hashing |
| Hash | `<long string>` | The actual password hash |

#### Special cases in the password field:

| Value | Meaning |
|---|---|
| `$id$salt$hash` | Normal hashed password |
| `*` or `!` | Account locked / no password login |
| *(empty)* | No password set |

<br>

## Extracting Password Hashes

### Viewing the shadow file
While `/etc/shadow` can be seen using cat, it does require root access to see, adding a layer of protection to passwords in Linux. 

If you ran:

- `sudo cat /etc/shadow`

You would get something similar to this:
```bash
root:$6$rounds=5000$xyz$<hash>:19000:0:99999:7:::
daemon:*:18375:0:99999:7:::
nobody:!:18375:0:99999:7:::
alice:$6$saltvalue$<hash>:19500:0:99999:7:::
bob:$y$j9T$saltvalue$<hash>:19600:0:99999:7:::
```

Notice that some lines (like `daemon` and `nobody`) don't have a hash but rather an `*` or `!` instead.

### Grabbing only accounts that have a hash

To extract only lines where a real hash exists, we want lines whose password field starts with `$`. We can use `grep` to filter it. 

- `sudo cat /etc/shadow | grep -F "\$"`

we can also output this to a file by appending `> <filename>.txt` to the end of the `grep` command.

from there you can sort this file more such that you are left only with the hashes of files using something like `awk` or `sed`. Or just do it manually, but thats not reccomended for large files.

<br>

## Using `unshadow`

Modern Linux systems split user info across `/etc/passwd` (usernames, UIDs, etc.) and `/etc/shadow` (the hashes). John the Ripper's `unshadow` utility merges these two files into a single format that John can parse. To do this all you have to do is run:

```bash
sudo unshadow /etc/passwd /etc/shadow > unshadowed.txt
```

Which will give you something that looks like this:

```
alice:$6$saltvalue$<hash>:1001:1001:Alice:/home/alice:/bin/bash
bob:$y$j9T$saltvalue$<hash>:1002:1002:Bob:/home/bob:/bin/bash
```

> You can also run `unshadow` on just the accounts with hashes by using a filtered file in place of `/etc/shadow`.

<br>

## Cracking with John the Ripper

### Basic wordlist attack

```bash
john --wordlist=/path/to/rockyou.txt unshadowed.txt
```
The output of this command will be in the terminal

but you can also show your cracked passwords by running:

```bash
john --show unshadowed.txt
```

From what I understand I don't belive that the filename needs to be unshadowed.txt but it does need to stay consistant.

### Specifying the format manually

John usually auto-detects the format, but if it doesn't, or you want to be explicit, you can use `--format`. The format flag maps to the algorithm in the shadow file. The way to identify the flags are as follows:

| Shadow ID | John `--format` |
|---|---|
| `$1$` | `md5crypt` |
| `$5$` | `sha256crypt` |
| `$6$` | `sha512crypt` |
| `$y$` | `yescrypt` |
| `$2b$` | `bcrypt` |

This will always be the first `$` value with your hash. 

```bash
# Example: explicitly cracking SHA-512 hashes
john --format=sha512crypt --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
```

### Incremental (brute-force) mode
This is the simplest cracking mode supported by John. All you need to do is specify a wordlist (a text file containing one word per line) and some password files. You can enable word mangling rules (which are used to modify or "mangle" words producing other likely passwords). If enabled, all of the rules will be applied to every line in the wordlist file producing multiple candidate passwords from each source word.
> Taken from openwall's documentation: https://www.openwall.com/john/doc/MODES.shtml

```bash
john --incremental unshadowed.txt
```

### Restore a session
John saves a session every 10 minutes by default, so if you quit out of john (Ctrl-C) or it crashes for some reason you can restore from the last savepoint and keep going. Additionally if you have multiple sessions and you named them with `--session=NAME` you can do `--restore=NAME` to reopen that specific session

```bash
john --restore
```

<br>

## Cracking with Hashcat

Hashcat works directly on `hash files`, not combined passwd+shadow files which means you have to extract the hashes from `/etc/shadow` first with something like `awk` or `sed`:

```bash
sudo awk -F: '($2 ~ /^\$/) {print $2}' /etc/shadow > hashes_only.txt
```

### Wordlist attack
From there you can use your hashfile and a wordlist like 

```bash
hashcat -m <mode> hashes_only.txt /usr/share/wordlists/rockyou.txt
```

### Hashcat mode numbers by algorithm

The `-m` flag tells hashcat which algorithm to use. It must match the `$id$` in your shadow file:

| Shadow ID | Algorithm | Hashcat `-m` flag |
|---|---|---|
| `$1$` | MD5crypt | `500` |
| `$5$` | SHA-256crypt | `7400` |
| `$6$` | SHA-512crypt | `1800` |
| `$y$` | yescrypt | `1560` |
| `$2b$` / `$2y$` | bcrypt | `3200` |

### Lab command 
For this lab we used the command:

- `hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /path/to/rockyou.txt

#### breakdown
- `hashcat`  
  Runs the Hashcat program.

- `-m 1800`  
  Hash type specification

- `-a 0`  
  Attack mode.  
  0 = Straight / Dictionary attack  
  Tries each word in a wordlist as a password.

- `-o cracked.txt`  
  Output file.  

- `unshadowed.txt`  
  File containing password hashes to crack. Its the same file we made with the `unshadow` tool.

- `/path/to/rockyou.txt`  
  The wordlist being used.

### Show cracked passwords
Since we specificed a file to output the cracked passwords, to see the results you can just `cat` the file.

<br>

## Algorithm Reference

When you look at a hash in `/etc/shadow`, the `$id$` prefix tells you exactly which algorithm was used. This is critical. Passing the wrong format or mode to John or Hashcat will produce no results.

> **Full reference:** [https://www.man7.org/linux/man-pages/man3/crypt.3.html](https://www.man7.org/linux/man-pages/man3/crypt.3.html)  Look for the **"Glibc notes"** section for a complete table of `$id$` values and their corresponding algorithms.

Quick-reference summary:

| `$id$` prefix | Algorithm | Notes |
|---|---|---|
| `$1$` | MD5crypt | Old, fast, weak  easy to crack |
| `$2b$`, `$2y$` | bcrypt | Adaptive, common on BSD/macOS |
| `$5$` | SHA-256crypt | Reasonable, configurable rounds |
| `$6$` | SHA-512crypt | Default on most modern Linux distros |
| `$y$` | yescrypt | Memory-hard, newest default on Debian/Ubuntu |

The `salt` and `rounds` (where present, e.g. `$6$rounds=65536$...`) directly affect cracking speed. Higher round counts slow down both legitimate logins and offline cracking attempts.
