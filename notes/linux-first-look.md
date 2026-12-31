# Where I'd look first on a compromised Linux machine

**Date:** 2026-12-31
**Source:** TryHackMe, Linux Fundamentals Part 2

## Where I'd look

- `/var/log`: logins, failed logins and use of `sudo`
- `/tmp`: any user can write here, so attackers may drop files in it
- `/etc/passwd` and `/etc/sudoers`: new accounts or extra admin rights
- Home folders: hidden files, using `ls -la`

## Reading permissions

`-rwxr-x---` splits into three groups after the first character:

- Owner: read, write, execute
- Group: read, execute
- Everyone else: no access

On a folder, `r` lists the names, `w` adds or deletes items, and `x` lets you
enter it. `/tmp` ends in `t` (the sticky bit), so users can't delete each other's
files.

## What tripped me up

With `ls -a` I couldn't tell hidden files from hidden folders. I went by colour
and capital letters, but neither is reliable. `ls -la` is: the first character is
`d` for a folder and `-` for a file.

I also misread the group permissions at first and missed that `r-x` includes
read.
