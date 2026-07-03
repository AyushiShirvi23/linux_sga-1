# Question 5: Storage Health Assessment and Documentation - Explanation

### 1. `echo "=== STORAGE DEVICES ===" && lsblk`
* **What was done:** Printed a section header and executed the `lsblk` block device utility to list information about all available storage devices.
* **Observation:** The system identified a single primary storage drive disk named `sda` (40.8G) split across root, loop, and swap operational partitions.

### 2. `echo -e "\n=== DISK USAGE & MOUNTS ===" && df -h`
* **What was done:** Generated human-readable memory statistics using the disk free (`df -h`) space query module tool.
* **Observation:** The root mount path (`/dev/sda1`) showed 15G of storage used, leaving 22G available, which corresponds to 41% space usage.

### 3. `echo -e "\n=== INODE UTILIZATION ===" && df -i`
* **What was done:** Checked system file tracking health by listing the total volume of index node structures available via `df -i`.
* **Observation:** The primary disk showed low file count utilization, using only 19% of its available inodes, which means there is no risk of running out of file slots.

### 4. `vi Storage_Assessment_Report.txt`
* **What was done:** Opened the text document using the vi text editor to write the storage health findings and recommendations.
* **Observation:** Using vi commands allowed for formatting and editing of the final report directly inside the terminal interface.