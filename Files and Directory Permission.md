***It is mainly associated with privilege Escalation***
- chown command changes ownership of a file or directory
- chgrp command changes group ownership
- - **Owner (rwx)**: 4 + 2 + 1 = **7**
    
- **Group (r-x)**: 4 + 0 + 1 = **5**
    
- **Others (r--)**: 4 + 0 + 0 = **4**
- ***> represents symbolic link***: pointing towards specific file or directory
- ***s in file permission SGID*** > Set Group ID
- ***t in file permission > sticky Bit***
- 

User management and file permissions are the "locks and keys" of the Linux operating system. In a multi-user environment like Linux, these mechanisms ensure that users don't accidentally (or intentionally) delete system files or access each other's private data.

---

## 1. User Roles & Groups

Linux operates on a hierarchy of power.

- **Root User (Superuser):** The "God mode" of Linux. This user can read, write, or delete any file on the system.
    
- **Regular Users:** Users like `kali` or `john` who have limited access, restricted mostly to their own home directory (`/home/user`).
    
- **Groups:** A way to bundle users together. If you have 10 developers, you don't want to set permissions 10 times; you just put them in a `developers` group and set the permissions once.
    

---

## 2. Understanding Permission Strings

When you run `ls -l`, the first column (e.g., `-rwxr-xr--`) tells you exactly who can do what. It is divided into four sections:

1. **Type:** `-` for file, `d` for directory.
    
2. **Owner (u):** First set of `rwx`.
    
3. **Group (g):** Second set of `rwx`.
    
4. **Others (o):** Third set of `rwx`.
    

| **Symbol** | **Permission** | **On a File**    | **On a Directory**         |
| ---------- | -------------- | ---------------- | -------------------------- |
| **`r`**    | Read           | View contents    | List files inside (`ls`)   |
| **`w`**    | Write          | Modify contents  | Add/Delete files inside    |
| **`x`**    | Execute        | Run as a program | Enter the directory (`cd`) |

---

## 3. Changing Permissions: `chmod`

There are two ways to tell Linux to change a "lock":

### Numeric (Octal) Notation

This is the fastest method. You assign a number to each permission: **Read=4, Write=2, Execute=1**.

- **7 (4+2+1)**: Full access (`rwx`)
    
- **6 (4+2)**: Read & Write (`rw-`)
    
- **5 (4+1)**: Read & Execute (`r-x`)
    
- **4**: Read only (`r--`)
    

_Example:_ `chmod 755 script.sh` (Owner can do everything, everyone else can only read and run it).

### Symbolic (UGO) Notation

More intuitive for quick changes.

- `chmod u+x`: Add e**x**ecute for **u**ser.
    
- `chmod g-w`: Remove **w**rite for **g**roup.
    
- `chmod o=r`: Set **o**thers to **r**ead-only.
    

---

## 4. Special Permissions (The "Hacker" Bits)

These are critical for system functionality but are also common targets for **Privilege Escalation**.

- **SUID (Set User ID) - Value 4000**: When a file has SUID, it runs with the permissions of the **owner** (usually root), not the person who started it.
    
    - _Visual indicator:_ `-rws------` (The `s` in the owner column).
        
- **SGID (Set Group ID) - Value 2000**: Files run with the permissions of the **group**. On directories, new files inherit the parent's group.
    
- **Sticky Bit - Value 1000**: Prevents users from deleting files they don't own in a shared folder (like `/tmp`).
    
    - _Visual indicator:_ `drwxrwxrwt` (The `t` at the end).
        

---

## 5. Security & Masking: `umask`

When you create a file, Linux doesn't just give it random permissions. It uses the `umask` to "filter" out permissions from the default set.

- Default for files: `666`
    
- If `umask` is `022`, the file becomes `644` (`666 - 022 = 644`).
    
- A higher umask (like `077`) makes your system much more secure by blocking group and other access automatically.
    

---

### Summary of Permission Commands

| **Command**       | **Usage**                                       |
| ----------------- | ----------------------------------------------- |
| **`adduser`**     | Creates a new user account and home directory.  |
| **`usermod -aG`** | Adds an existing user to a secondary group.     |
| **`chown`**       | Changes the **owner** of a file.                |
| **`chgrp`**       | Changes the **group** of a file.                |
| **`chmod`**       | Changes the **read/write/execute** permissions. |
