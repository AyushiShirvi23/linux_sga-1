# Question 2: Secure Project Workspace Setup - Explanation

### 1. `umask`
* **What was done:** Executed `umask` to check the default file creation permission mask for the operating environment.
* **Observation:** The shell returned `0002`, establishing that new directories default to permissions of `775` and new text files to `664`.

### 2. `mkdir -p project_workspace/docs project_workspace/code`
* **What was done:** Created the structured directory layout for the project team, utilizing the `-p` switch to map the parent folder simultaneously.
* **Observation:** Both the `docs` and `code` subdirectories were created without errors inside the new workspace root folder.

### 3. `touch project_workspace/docs/design.txt`
* **What was done:** Initialized an empty baseline text document named `design.txt` inside the documentation folder.
* **Observation:** The file was instantiated matching the base properties set up by the active umask configuration.

### 4. `ls -l project_workspace/docs/design.txt`
* **What was done:** Performed a long-listing search on the newly generated text document to track its initial baseline properties.
* **Observation:** The file showed `-rw-rw-r--` permissions owned by `ayushi`, indicating read-write permissions for user and group.

### 5. `chmod 700 project_workspace/code`
* **What was done:** Modified the operational file system privileges of the development directory to restriction level `700`.
* **Observation:** This change ensures that only user `ayushi` can read, write, or enter the code folder, keeping it safe from other system accounts.

### 6. `chown $USER:$USER project_workspace/docs/design.txt`
* **What was done:** Used administrative variables to declare explicit user and group ownership permissions over the file resource.
* **Observation:** The file path security boundaries were locked specifically to user `ayushi` and group `ayushi`.