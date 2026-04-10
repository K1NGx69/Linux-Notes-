Mastering basic Linux commands is the first step toward becoming proficient in Kali Linux. These commands form the "alphabet" of the terminal, allowing you to navigate, manage files, and automate tasks.

---

## 1. System Identity & Location

Before you act, you must know **who** you are and **where** you are in the filesystem tree.

### `whoami` (The Identity Check)

Displays the username of the current session.

Bash

```
┌──(kali㉿kali)-[~]
└─$ whoami
kali
```

### `pwd` (Print Working Directory)

Shows the full absolute path from the root (`/`) to your current folder.

Bash

```
┌──(kali㉿kali)-[~/Downloads]
└─$ pwd
/home/kali/Downloads
```

---

## 2. Navigating the Tree: The `cd` Command

The `cd` (Change Directory) command is how you move between folders.

### Absolute vs. Relative Paths

- **Absolute Path:** Starts from the root (`/`). It is like a GPS coordinate: `/home/kali/Desktop`.
    
- **Relative Path:** Starts from your current folder. If you are in `/home/kali`, just typing `cd Desktop` works.
    

### Navigation Shortcuts

- **`cd ..`**: Move up one level (to the parent folder).
    
- **`cd ~`**: Instantly jump back to your home directory.
    
- **`cd -`**: Jump back to the previous directory you were in.
    

Bash

```
┌──(kali㉿kali)-[~/Downloads]
└─$ cd ..
┌──(kali㉿kali)-[~]
└─$ 
```

---

## 3. Creating and Viewing Files

Linux offers multiple ways to handle files, ranging from quick terminal tricks to full text editors.

### `echo` and Redirection

The `echo` command prints text. By using the **redirection operator (`>`)**, you can save that text into a file.

- `>`: Overwrites the file.
    
- `>>`: Appends (adds) to the end of the file.
    

Bash

```
┌──(kali㉿kali)-[~]
└─$ echo "Learning Linux" > note.txt
```

### `cat` (Concatenate)

Used to read the contents of a file directly in the terminal window.

Bash

```
┌──(kali㉿kali)-[~]
└─$ cat note.txt
Learning Linux
```

### `touch` vs `nano`

- **`touch filename`**: Creates a completely empty file instantly.
    
- **`nano filename`**: Opens a beginner-friendly text editor to write and save content.
    

---

## 4. Listing and Finding Information

As you saw in the Linux structure, files can be hidden or stored in deep binary folders.

### `ls` (List)

Lists the files in your current directory.

- **`ls -a`**: Shows **hidden files** (those starting with a dot, like `.bashrc`).
    
- **`ls -l`**: Shows "long" format with permissions, sizes, and dates.
    

Bash

```
┌──(kali㉿kali)-[~]
└─$ ls -la
total 20
drwxr-xr-x  2 kali kali 4096 Apr 10 12:00 .
drwxr-xr-x 15 kali kali 4096 Apr 10 11:30 ..
-rw-r--r--  1 kali kali   15 Apr 10 12:10 .hidden_config
```

### `find` vs `locate`

- **`find [path] -name [name]`**: Searches the actual disk. It is slower but very accurate.
    
- **`locate [name]`**: Searches a pre-built database. It is nearly instant but might miss files created very recently.
    

---

## 5. File Manipulation (Move, Copy, Delete)

Linux handles these operations with three main commands. Note that there is no "Rename" command; you use "Move" to rename.

### `cp` (Copy)

- **`cp file1 file2`**: Duplicates a file.
    
- **`cp -r folder1 folder2`**: The `-r` (recursive) flag is **required** to copy folders.
    

### `mv` (Move / Rename)

- **`mv oldname newname`**: This effectively renames the file.
    
- **`mv file.txt ~/Desktop/`**: This moves the file to the Desktop.
    

### `rm` (Remove)

**Warning:** Linux does not have a "Recycle Bin" in the terminal. Once you `rm` a file, it is gone.

- **`rm file.txt`**: Deletes a file.
    
- **`rm -r foldername`**: Deletes a folder and everything inside it.
    

Bash

```
┌──(kali㉿kali)-[~]
└─$ rm -r old_project_folder
```

---

## 6. Binary Tracking: `which` and `whereis`

In cybersecurity, you often need to know exactly which version of a tool (like Python or Nmap) you are running.

- **`which [command]`**: Tells you the exact path of the binary being executed.
    
- **`whereis [command]`**: Provides the binary path, the source code location, and the manual page location.
    

Bash

```
┌──(kali㉿kali)-[~]
└─$ which python3
/usr/bin/python3
```

---

## 7. Getting Help: `man` and `--help`

You don't need to memorize every switch.

- **`man [command]`**: Opens the full "Manual" page. Use `q` to quit.
    
- **`[command] --help`**: Provides a quick summary of the flags available.
    

|**Summary Table**|**Command**|**Key Flag**|
|---|---|---|
|**List Files**|`ls`|`-la` (all + long)|
|**Move/Rename**|`mv`|N/A|
|**Copy**|`cp`|`-r` (for folders)|
|**Delete**|`rm`|`-rf` (force recursive)|
|**Search Content**|`grep`|`-i` (ignore case)|