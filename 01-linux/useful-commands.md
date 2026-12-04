# Useful Commands

* `sudo !!` — Repeats the last command with `sudo` privileges (useful when a command like `rmdir` fails due to permissions).
* `!!` can also be used to repeat last command with whatever you append or prepend.
* `which <command>` — Shows the exact binary path for a command.
* `-r` & `-R` — Recursive, used for directories (both work for `rm` and `cp`; `-R` is required for `chmod` and `chown`, while `mkdir -p` creates nested directories).
* `sudo adduser "newuser"` — Creates newuser. (`useradd` creates a barebones account without a home dir.)
* `sudo passwd "newuser"` — Create password for newuser.
* `sudo usermod -aG sudo "newuser"` — Adds user to sudoers list (Must have sudo privilages to run.)
* `sudo deluser "user" sudo` — Deletes "user" from sudoers list.


## Key Concepts

### Linux File System Structure
```text
/                       <-- Root: the top of the entire filesystem
├── bin/                <-- Holds binary files for executing user programs (ls, cp, cat)  *System programs*
├── etc/                <-- System-wide configuration files                               *System Settings*
├── var/                <-- Variable data: system logs (/var/log) & web files
├── tmp/                <-- Temporary files (cleared on reboot; common attacker drop spot)
├── root/               <-- Home directory for the root (admin) user (NOT the same as /)
└── home/               <-- Directory holding all regular user accounts
    └── kamil/          <-- Your personal home directory (~)
        └── my-devops-journey/
        