Text manipulation is a core skill in Linux, particularly in Kali where analyzing logs and parsing system files like `/etc/passwd` or `/etc/shadow` is a daily task. Because Linux treats "everything as a file," the ability to slice, dice, and filter text allows you to find exactly what you need in seconds.

---

## 1. Viewing and Paging through Files

When a file is hundreds of lines long, `cat` is no longer your friend because the text scrolls past too fast to read.

### `more` vs. `less` (The Pagers)

- **`more`**: An older tool. It lets you scroll down using `Space` (page) or `Enter` (line), but **you cannot scroll back up**.
    
- **`less`**: The modern standard. It is faster because it doesn't load the whole file at once.
    
    - **Navigate**: Use `k` (up) and `j` (down) or arrow keys.
        
    - **Search**: Type `/` followed by your keyword (e.g., `/root`) and press `n` to find the next match.
        

---

## 2. Targeted Viewing: `head` and `tail`

Sometimes you only care about the beginning or the end of a file.

- **`head -n 5 file.txt`**: Shows only the first 5 lines.
    
- **`tail -n 10 file.txt`**: Shows the last 10 lines.
    
    - **Pro Tip**: Use `tail -f [logfile]` to watch a file update in real-time. This is how hackers watch incoming connections or error logs as they happen.
        

---

## 3. Parsing Data: `cut` and `wc`

Structured files like `/etc/passwd` use colons (`:`) to separate information. You can use `cut` to extract specific "fields."

- **`cut -d':' -f1 /etc/passwd`**:
    
    - `-d':'`: Defines the delimiter (the separator).
        
    - `-f1`: Tells Linux to grab the **first field** (the username).
        
- **`wc -l`**: Counts the number of lines in a file. Great for seeing how many users are on a system or how many results a scan returned.
    

---

## 4. File Descriptors & Redirection

The Linux kernel uses three standard "channels" for data. Understanding these allows you to hide errors or save outputs for later.

|**ID**|**Name**|**Description**|
|---|---|---|
|**0**|**stdin**|Standard Input (Keyboard)|
|**1**|**stdout**|Standard Output (The screen)|
|**2**|**stderr**|Standard Error (Error messages)|

- **`>`**: Overwrites a file with stdout.
    
- **`2>`**: Redirects **only errors** to a file. (Used to hide "Permission Denied" messages).
    
- **`&>`**: Redirects **both** regular output and errors to a single file.
    

---

## 5. The Power of Pipes (`|`)

Piping is the "Unix Philosophy" in action: taking the output of one command and feeding it directly into another.

**Example Case:** Finding the Kali user's encrypted password hash in `/etc/shadow`.

Bash

```
┌──(kali㉿kali)-[~]
└─$ sudo cat /etc/shadow | grep 'kali'
```

1. `cat` reads the file.
    
2. The pipe `|` catches that text.
    
3. `grep` filters it for the word 'kali'.
    

---

## 6. Regular Expressions (RegEx)

RegEx is a symbolic language used to find patterns rather than specific words. It turns `grep` into a surgical tool.

- **`[0-9]`**: Matches any single digit.
    
- **`{4,}`**: Matches the previous item 4 or more times.
    
- **`^`**: Matches the start of a line.
    
- **`$`**: Matches the end of a line.
    

**Search for all users with a UID of 4 digits or more:**

Bash

```
┌──(kali㉿kali)-[~]
└─$ grep -E ':[0-9]{4,}:' /etc/passwd
```

---

### Text Manipulation Summary Table

|**Task**|**Command**|**Example**|
|---|---|---|
|**Read Large File**|`less`|`less /var/log/syslog`|
|**Find Keyword**|`grep`|`grep "error" /var/log/syslog`|
|**Count Lines**|`wc -l`|`ls -l|
|**Extract Column**|`cut`|`cut -d':' -f1 /etc/passwd`|
|**Save Output**|`>`|`ls > files.txt`|