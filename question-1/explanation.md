# Question 1: Linux Environment Verification - Explanation

### 1. `whoami`
* **What was done:** Executed the `whoami` command to find the active username of the current session.
* **Observation:** The terminal returned `ayushi`, confirming the current user identity.

### 2. `groups`
* **What was done:** Ran the `groups` command to verify the secondary group memberships associated with the active account.
* **Observation:** The output listed groups including `ayushi`, `sudo`, and `users`, which guarantees administrative privileges on this system.

### 3. `echo $SHELL`
* **What was done:** Used `echo $SHELL` to print the environment variable holding the absolute path of the command-line interpreter.
* **Observation:** The output returned `/usr/bin/zsh`, showing that the Z-Shell is configured as the default shell environment.

### 4. `pwd`
* **What was done:** Executed `pwd` to print the absolute path of the current working directory.
* **Observation:** The system returned `/home/ayushi`, identifying it as the user's home workspace.

### 5. `ls -la`
* **What was done:** Used `ls -la` to display a detailed list of all contents inside the home folder, including hidden files.
* **Observation:** The output displayed directory permissions, owner metadata (`ayushi`), sizes, and system configuration files like `.zshrc` and `.cache`.

### 6. `ping -c 4 google.com`
* **What was done:** Transmitted 4 ICMP echo request packets to `google.com` to test external network reachability.
* **Observation:** Received 4 successful replies with 0% packet loss and an average latency round-trip time of 70.821 ms, validating full network connectivity.