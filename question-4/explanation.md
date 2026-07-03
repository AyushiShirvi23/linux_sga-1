# Question 4: File Access and I/O Investigation - Explanation

### 1. `lsof -u $(whoami) | head -n 15`
* **What was done:** Listed the active open files and network descriptors owned by user `ayushi`, trimming the output to the first 15 lines.
* **Observation:** Identified critical working system background mappings like `systemd` alongside runtime tracking paths, though some files returned `Permission denied` without root access.

### 2. `ls -la /proc/$$/fd`
* **What was done:** Inspected the file descriptor tracking folder inside the `/proc` virtual directory for the active shell process ID (`$$`).
* **Observation:** Showed standard descriptors `0`, `1`, and `2` mapped directly to the current pseudo-terminal screen session (`/dev/pts/1`).

### 3. `ls /fake_directory > standard_out.txt 2> error_out.txt`
* **What was done:** Ran a command targeting a non-existent directory, redirecting regular output to one file and diagnostic error data to another.
* **Observation:** Since the directory was missing, `standard_out.txt` remained empty, while the error stream was cleanly captured inside `error_out.txt`.

### 4. `cat error_out.txt`
* **What was done:** Displayed the contents of the generated error logging file to confirm it captured the stream correctly.
* **Observation:** The text confirmed `ls: cannot access '/fake_directory': No such file or directory`, proving the error redirection worked perfectly.

### 5. `ulimit -a`
* **What was done:** Ran the `ulimit` query with the comprehensive status flag (`-a`) to check the shell's process resource restrictions.
* **Observation:** Displayed the maximum constraints for the system environment, showing a standard cap of `1024` open files and `23075` user processes.