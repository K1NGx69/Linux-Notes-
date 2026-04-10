Environment variables are the "global settings" of your Linux session. They allow the system to store information that every program can reference, ensuring that your experience remains consistent whether you are moving files, compiling code, or running security tools.

---

## 1. Core Environment Variables
While there are dozens of variables, these three are the pillars of your user environment:

* **`$PATH`**: Perhaps the most important. It is a colon-separated list of directories. When you type `ls`, the system looks in the first directory of the `PATH` for an executable named "ls," then the second, and so on.
* **`$HOME`**: The path to your personal folder (e.g., `/home/kali`). Many programs use this to know where to save your personal configuration files.
* **`$USER`**: Your current login name. Useful for scripts that need to perform actions specific to the person running them.
* `printenv`: Display's all environment Variables
* `export` : sets an temporary environment
* `unset`: used to remove environment in linux



---

## 2. Shell vs. Environment Variables
It is important to distinguish between **Local Shell Variables** and **Environment Variables**:

1.  **Local Variables**: These only exist in the current terminal window. If you open a new tab or run a script, they disappear.
    * *Example:* `MY_VAR="Secret"`
2.  **Environment Variables**: These are "exported" so that any child process (like a script or a program you launch) can see them.
    * *Command:* `export MY_VAR="Secret"`

---

## 3. Managing Your Environment
You can think of your environment as a dynamic list that you can view, filter, and edit on the fly.

### Common Management Commands
| Command | Purpose |
| :--- | :--- |
| **`env`** | Lists all exported environment variables. |
| **`set`** | Lists *all* variables (including local shell variables and functions). |
| **`printenv PATH`** | Displays the value of a specific variable without the `$` sign. |
| **`unset`** | Deletes a variable from the current session. |

---

## 4. The "Permanent" Environment
Changes made using `export` or `PATH=$PATH:/new/path` are **temporary**. Once you close the terminal, they are gone. To make a variable stick, you must add it to your shell's configuration file:

* **For Bash users**: Edit the `~/.bashrc` file.
* **For Zsh users (default in modern Kali)**: Edit the `~/.zshrc` file.

Simply add the export line to the bottom of the file:
```bash
# Add this to the end of ~/.zshrc
export PATH=$PATH:/home/kali/my_custom_tools
```



---

## 5. Security Context
As you explore cybersecurity and privilege escalation, environment variables become a major point of interest. A common technique involves **PATH Hijacking**. If a high-privilege script runs a command like `ls` without using the full path (`/bin/ls`), a user can modify their `PATH` to point to a malicious version of `ls` in a writable directory, tricking the system into running their code instead.

**Pro-Tip**: Since you've been working with **Wheatstone bridges** and **Kirchhoff's Laws** in your studies, you can think of the `PATH` variable like a series of parallel resistors. The system takes the path of "least resistance" by executing the first matching file it finds in the sequence!

Would you like to see how to create a simple script that uses these variables to automate your network troubleshooting tasks?