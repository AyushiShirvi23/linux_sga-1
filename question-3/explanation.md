# Question 3: File System and Link Analysis - Explanation

### 1. `touch original_file.txt && echo "Hello Linux" > original_file.txt`
* **What was done:** Created a file and wrote the string `"Hello Linux"` into it using output redirection.
* **Observation:** A regular file container was initialized containing exactly 12 bytes of character string data.

### 2. `ln original_file.txt hard_link.txt`
* **What was done:** Created a hard link pointing directly to the structural storage source blocks of the original file.
* **Observation:** The storage device linked the new name index, incrementing the inode reference link counter to 2.

### 3. `ln -s original_file.txt sym_link.txt`
* **What was done:** Ran a symbolic command link structure (`-s`) to link to the target filename path string.
* **Observation:** A new soft reference file pointing to the filename `original_file.txt` was added to the directory.

### 4. `ls -li original_file.txt hard_link.txt sym_link.txt`
* **What was done:** Inspected the link group structure using the `-i` flag to expose the raw file system inode numbers.
* **Observation:** The hard link shared the identical inode with the source file, while the symbolic link entry sat on an entirely separate inode registry entry.

### 5. `rm original_file.txt`
* **What was done:** Removed the source file path mapping string from the current operating directory framework.
* **Observation:** The main name pointer was deleted, dropping the shared inode reference link counter back down to 1.

### 6. `cat hard_link.txt` & `cat sym_link.txt`
* **What was done:** Attempted to print the contents of both link variants to compare their behavioral retention.
* **Observation:** `hard_link.txt` successfully printed the contents because its direct connection to the underlying data block remained intact. Meanwhile, `sym_link.txt` failed because its path pointer was broken.