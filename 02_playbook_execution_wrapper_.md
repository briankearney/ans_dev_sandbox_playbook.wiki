# Chapter 2: Playbook Execution Wrapper

In [Chapter 1: Development Environment Setup](01_development_environment_setup_.md), we learned how to prepare our Ansible "workbench" using `ACTIVATE_SANDBOX_ENV.bash`. Your environment is now ready with all the right tools. But how do we actually *start* building something with these tools? How do we run our Ansible code?

Imagine you have all the parts for a model airplane neatly laid out, and your workbench is perfectly organized. Before you can "fly" it (or even test it), there are still many steps: you might need to assemble certain sections, connect wires, and then finally push a "test flight" button.

Running an Ansible playbook is similar. It involves several distinct steps:

1.  **Setting up secure connections:** Generating SSH keys so your Ansible controller can talk to other machines.
2.  **Preparing the target machine:** Building and starting a temporary server (in our case, a container) for Ansible to connect to and manage.
3.  **Gathering components:** Ensuring all required Ansible roles and collections (reusable pieces of Ansible code) are installed.
4.  **Executing the playbook:** Finally, running the main Ansible playbook command.

Doing all these steps manually every time you want to test your playbook can be time-consuming and prone to human error. It's like having to manually perform a pre-flight checklist for your model airplane every time, instead of just pushing a "start" button.

This is where the **Playbook Execution Wrapper** comes in! It's a single, powerful script that acts as your "start button" for the entire automation process. It takes care of all the necessary preparation, sets up a consistent testing environment, and then runs your Ansible playbook. In our project, this wrapper script is `RUN_PLAYBOOK.bash`, and its main job is to reliably execute `playbooks/sample_playbook.yml`.

By the end of this chapter, you'll understand how to use `RUN_PLAYBOOK.bash` to effortlessly run your Ansible project.

## Key Concept: The Wrapper Script

A "wrapper script" is a simple program (often written in Bash, like ours) that "wraps around" other, more complex commands or processes. It adds automation, simplifies usage, and ensures that a series of steps are always performed correctly and in the right order.

*   **Analogy:** Think of a washing machine. You don't manually fill it with water, add detergent, agitate, rinse, and spin. You just press a "Start" button, and the machine (the wrapper) handles all those steps in the correct sequence.
*   **Why it's important:** For our `ans_dev_sandbox_playbook` project, `RUN_PLAYBOOK.bash` is that "Start" button. It automates the entire setup and execution of our Ansible playbook, making testing much easier and more consistent.

## How to Use the Playbook Execution Wrapper

Using the `RUN_PLAYBOOK.bash` script is designed to be very simple. It's a single command that gets your entire Ansible test environment up, runs your playbook, and then cleans up.

**Prerequisite:** Make sure you've already sourced your development environment by running `source ACTIVATE_SANDBOX_ENV.bash` as explained in [Chapter 1: Development Environment Setup](01_development_environment_setup_.md).

1.  **Open your terminal.**
2.  **Navigate to the project's root directory.** This is the main folder where you downloaded or cloned the `ans_dev_sandbox_playbook` project.

    ```bash
    cd ans_dev_sandbox_playbook
    ```

3.  **Make the script executable (if you haven't already):**

    ```bash
    chmod +x RUN_PLAYBOOK.bash
    ```
    *   **Explanation:** This command gives your computer permission to run the script. You usually only need to do this once after cloning the repository.

4.  **Run the wrapper script:**

    ```bash
    ./RUN_PLAYBOOK.bash
    ```

### What Happens When You Run It?

When you execute `./RUN_PLAYBOOK.bash`, you'll see a stream of output in your terminal. This output shows the script performing all the setup steps, running your Ansible playbook, and then cleaning up.

Here's a simplified look at what you might see:

```
INFO: 'podman' was found in PATH  (or 'docker' if you use Docker)
Cleaning up...
Creating SSH key pair...
Generating public/private rsa key pair.
Your identification has been saved in ssh_keys/ansible_target.
...
Building container 'ansible_target'...
Step 1/8 : FROM fedora:latest
...
Successfully built <some_id>
Running container 'ansible_target'...
<container_id>
Created vault password file
No roles found in roles/ — installing from roles/requirements.yml
...
- downloading role 'ans_dev_sandbox_role', revision 'main'
- extracting ans_dev_sandbox_role to .../roles/ans_dev_sandbox_role
Installing ansible.posix collection...
...
Running playbook...

PLAY [Apply ans_dev_sandbox_role to localhost] *********************************

TASK [ans_dev_sandbox_role : Debug sample_message] *****************************
ok: [localhost] => {
    "msg": "Hello from sample playbook"
}
ok: [ansible_target] => {
    "msg": "Hello from sample playbook"
}

TASK [Clean up temporary directory created by ans_dev_sandbox_role] ************
ok: [localhost]
ok: [ansible_target]

PLAY RECAP *********************************************************************
ansible_target             : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
localhost                  : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

Cleaning up...
Stopping container 'ansible_target'...
```

*   **Explanation:** The script efficiently performs all the setup required (like generating SSH keys, building and starting the target container, installing Ansible components). Then, it executes your `playbooks/sample_playbook.yml` playbook, which connects to `localhost` (your computer) and `ansible_target` (the container) to run tasks. Finally, it cleans up by stopping the temporary container.

## Under the Hood: How `RUN_PLAYBOOK.bash` Works

Let's take a peek at the internal workings of `RUN_PLAYBOOK.bash` to understand how it orchestrates the entire process.

### Step-by-Step Walkthrough

Here's a simplified sequence of events when you run `RUN_PLAYBOOK.bash`:

```mermaid
sequenceDiagram
    participant User
    participant Wrapper as RUN_PLAYBOOK.bash
    participant System as Your Computer
    participant ContainerRuntime as Podman/Docker
    participant Ansible as Ansible Engine

    User->>Wrapper: ./RUN_PLAYBOOK.bash
    Note over Wrapper: Finds 'ansible' and container tool
    Wrapper->>System: Checks for 'ansible'
    Wrapper->>System: Checks for 'podman' or 'docker'
    Wrapper->>System: Creates SSH keys (ssh_keys/ansible_target)
    Note over Wrapper: Prepares target container
    Wrapper->>ContainerRuntime: Builds 'ansible_target' container image
    Wrapper->>ContainerRuntime: Starts 'ansible_target' container (port 2222)
    Wrapper->>System: Creates 'vault-pw.txt' (if missing)
    Note over Wrapper: Installs required Ansible components
    Wrapper->>Ansible: `ansible-galaxy install` roles (from requirements.yml)
    Wrapper->>Ansible: `ansible-galaxy collection install` (e.g., ansible.posix)
    Note over Wrapper: Time to run the playbook!
    Wrapper->>Ansible: Executes `ansible-playbook` command
    Ansible-->>User: Shows playbook output
    Note over Wrapper: Ensures cleanup when done
    Wrapper->>ContainerRuntime: Stops 'ansible_target' container
    Wrapper-->>User: Process finished
```

### Diving into the Code

Let's examine key parts of the `RUN_PLAYBOOK.bash` script. We'll simplify the code for clarity, focusing on the main ideas.

#### 1. Configuration and Tool Detection

The script starts by defining important paths and determining which container tool (Podman or Docker) is installed.

```bash
# File: RUN_PLAYBOOK.bash
#!/usr/bin/bash

set -euo pipefail # Safety: exit on error, undefined vars, pipeline failure

# Configuration variables
readonly SSH_DIR="ssh_keys"
readonly CONTAINER_NAME="ansible_target"
# ... more configuration ...

# Check if 'ansible' command is available
if command -v ansible >/dev/null 2>&1; then
    echo "INFO: 'ansible' was found in PATH" 
else
    echo "Error: 'ansible' was not found in PATH" >&2
    exit 1
fi

# Check for 'podman' or 'docker'
if command -v podman >/dev/null 2>&1; then
    readonly CONTAINER_RUNTIME="podman"
    # ... more ...
elif command -v docker >/dev/null 2>&1; then
    readonly CONTAINER_RUNTIME="docker"
    # ... more ...
else
    echo "Error: neither 'podman' nor 'docker' was found in PATH" >&2
    exit 1
fi
```
*   **Explanation:**
    *   `set -euo pipefail`: These are shell options that make the script safer and more reliable. For example, if any command fails, the script will immediately stop, preventing unexpected behavior.
    *   `readonly`: Variables marked `readonly` cannot be changed after they are set.
    *   `command -v ...`: This command checks if a program like `ansible`, `podman`, or `docker` is installed and available in your system's `PATH`. The script needs these tools to work.

#### 2. Guaranteed Cleanup

A crucial part of the script is ensuring that the temporary container is *always* stopped, even if something goes wrong during the playbook run.

```bash
# File: RUN_PLAYBOOK.bash
cleanup() {
    local exit_code=$? # Store the exit code of the script
    echo "Cleaning up..."
    # Try to stop the container; '2>/dev/null || true' hides errors if it's not running
    "$CONTAINER_RUNTIME" container stop "$CONTAINER_NAME" 2>/dev/null || true
    exit "$exit_code" # Exit with the original script's exit code
}

trap cleanup EXIT # Run 'cleanup' function whenever the script exits
```
*   **Explanation:** The `trap cleanup EXIT` command sets up a "hook." It tells your shell: "No matter how this script finishes (whether it succeeds or encounters an error), always run the `cleanup` function before truly exiting." This is vital for making sure our temporary `ansible_target` container is always shut down and removed.

#### 3. Setting Up SSH Keys (`setup_ssh_keys` function)

Ansible uses SSH to securely connect to target machines. This function creates the necessary SSH key pair for our sandbox.

```bash
# File: RUN_PLAYBOOK.bash
setup_ssh_keys() {
    mkdir -p "$SSH_DIR" # Create 'ssh_keys' directory
    chmod 700 "$SSH_DIR" # Set secure permissions for the directory
    # Generate a new SSH key pair without a password (-N '')
    echo 'y' | ssh-keygen -N '' -f "$SSH_KEY_FILE" -C "ansible@target"
    cp "$SSH_KEY_FILE.pub" "$SSH_AUTHORIZED_KEYS" # Copy public key
    # Tell Ansible where to find the private key for connecting to targets
    export ANSIBLE_PRIVATE_KEY_FILE="$PWD/$SSH_KEY_FILE"
}
```
*   **Explanation:**
    *   It creates a hidden `ssh_keys` directory (which is safely ignored by Git).
    *   `ssh-keygen` generates a private key (`ansible_target`) and a public key (`ansible_target.pub`). The `-N ''` option means no password, which is convenient for a temporary sandbox.
    *   The public key is copied to `authorized_keys`. This file will be placed inside our target container, allowing Ansible to connect without needing a password.
    *   `export ANSIBLE_PRIVATE_KEY_FILE`: This environment variable is critical. It tells Ansible *which* private key to use for authentication when connecting to hosts defined in our [Ansible Inventory](04_ansible_inventory_.md).

#### 4. Building and Running the Target Container (`setup_container` function)

This part of the script is responsible for creating and launching our temporary target machine (a container) for Ansible to interact with. You'll learn more about this container in the next chapter, [Ansible Target Container](03_ansible_target_container_.md).

```bash
# File: RUN_PLAYBOOK.bash
setup_container() {
    # Build the container image using 'containerfile'
    "$CONTAINER_RUNTIME" build --file containerfile --tag ansible_target .
    
    # Ensure any old container is stopped before starting a new one
    "$CONTAINER_RUNTIME" container stop "$CONTAINER_NAME" 2>/dev/null || true
    
    # Run the container
    "$CONTAINER_RUNTIME" run \
        --detach \
        --hostname "$CONTAINER_NAME" \
        --name "$CONTAINER_NAME" \
        --publish "$CONTAINER_HOST_PORT:$CONTAINER_SSH_PORT" \
        --rm \
        --volume "$PWD/$SSH_DIR:/root/.ssh${VOLUME_OPT}" \
        "ansible_target:latest"
}
```
*   **Explanation:**
    *   `"$CONTAINER_RUNTIME" build ...`: This command reads the `containerfile` (which contains instructions for building our target environment) and creates a container image named `ansible_target`.
    *   `"$CONTAINER_RUNTIME" run ...`: This starts a new container based on the `ansible_target` image.
        *   `--detach`: Runs the container in the background so it doesn't block your terminal.
        *   `--publish 2222:22`: This is important! It maps port 2222 on your local computer to port 22 (the standard SSH port) *inside* the container. This allows Ansible to connect to `localhost:2222` to reach the container.
        *   `--volume ...`: This mounts your local `ssh_keys` directory into the container's `/root/.ssh` directory. This is how the `authorized_keys` file (which contains our public key) gets inside the container, enabling password-less SSH access for Ansible.

#### 5. Setting Up Vault Password (`setup_vault` function)

Ansible has a feature called "Vault" to encrypt sensitive data. If your project uses vaulted variables, Ansible needs a password to decrypt them. This function creates a simple password file if it's missing.

```bash
# File: RUN_PLAYBOOK.bash
setup_vault() {
    if [[ ! -f "$VAULT_PASSWORD_FILE" ]]; then
        echo 'password' > "$VAULT_PASSWORD_FILE"
        echo "Created vault password file"
    fi
}
```
*   **Explanation:** It checks if `vault-pw.txt` exists. If not, it creates the file and puts a generic "password" string inside. In a real-world scenario, you would handle vault passwords much more securely. The `ANSIBLE_VAULT_PASSWORD_FILE` environment variable, set in [Chapter 1: Development Environment Setup](01_development_environment_setup_.md), tells Ansible to look for this file.

#### 6. Installing Ansible Roles (`setup_roles` function)

Ansible [Ansible Role](06_ansible_role_.md) are reusable units of automation. This function ensures that any roles required by our playbook are installed.

```bash
# File: RUN_PLAYBOOK.bash
setup_roles() {
    # (Simplified: The full script checks if roles are already present)
    
    if [[ -f roles/requirements.yml ]]; then
        echo "No roles found in roles/ — installing from roles/requirements.yml"
        # Uses ansible-galaxy to download roles listed in roles/requirements.yml
        ansible-galaxy install --role-file roles/requirements.yml
    else
        echo "No roles found and roles/requirements.yml missing — skipping role install"
    fi
}
```
*   **Explanation:** The script first checks if the `roles/` directory already contains any roles. If it's empty, and a `roles/requirements.yml` file is present, it uses the `ansible-galaxy install` command to download the roles specified in that file. Our `roles/requirements.yml` file, for example, tells Ansible to download `briankearney/ans_dev_sandbox_role`.

#### 7. Installing Ansible Collections (`setup_collections` function)

Ansible Collections are packages that bundle modules, plugins, roles, and more. This function ensures that any necessary collections are available.

```bash
# File: RUN_PLAYBOOK.bash
setup_collections() {
    # Check if 'ansible.posix' collection is already installed
    if ! ansible-galaxy collection list 2>/dev/null | grep -q ansible.posix; then
        echo "Installing ansible.posix collection..."
        ansible-galaxy collection install ansible.posix
    fi
}
```
*   **Explanation:** This part checks if the `ansible.posix` collection is installed. If not, it uses `ansible-galaxy collection install` to fetch it. This collection provides many useful modules for working with POSIX-like operating systems.

#### 8. Running the Playbook (`main` function)

After all the preparation, the `main` function is called. It orchestrates the setup steps and then finally executes the Ansible playbook.

```bash
# File: RUN_PLAYBOOK.bash
main() {
    setup_ssh_keys
    setup_container
    setup_vault
    setup_roles
    setup_collections

    # Clear the previous Ansible log file
    > "$ANSIBLE_LOG_FILE"

    echo "Running playbook..."
    # Execute the Ansible playbook command
    ANSIBLE_HOST_KEY_CHECKING=False \
        ansible-playbook \
            --inventory inventory/main.yml \
            playbooks/sample_playbook.yml
}

main "$@" # Call the main function with any arguments passed to the script
```
*   **Explanation:**
    *   The first lines call all the `setup_` functions, ensuring everything is perfectly prepared.
    *   `> "$ANSIBLE_LOG_FILE"`: This command clears the `ansible.log` file, so you get fresh logs for each run.
    *   `ANSIBLE_HOST_KEY_CHECKING=False`: This is an important setting passed directly to `ansible-playbook`. It tells Ansible *not* to verify the SSH host key of the target machine. While this simplifies testing in a sandbox, in a production environment, you would typically *enable* host key checking for security.
    *   `ansible-playbook ...`: This is the command that actually runs your [Ansible Playbook](05_ansible_playbook_.md).
        *   `--inventory inventory/main.yml`: Tells Ansible to use our project's [Ansible Inventory](04_ansible_inventory_.md) file, which lists our `localhost` and `ansible_target` hosts.
        *   `playbooks/sample_playbook.yml`: Points to the specific playbook file to execute.

## Conclusion

You've learned that `RUN_PLAYBOOK.bash` is an essential "start button" for your `ans_dev_sandbox_playbook` project. It automates a series of critical steps—from generating SSH keys and spinning up a temporary target container to installing Ansible roles and collections—ensuring a consistent and reliable environment for testing your Ansible playbooks. This wrapper script simplifies what could be a complex, multi-step workflow into a single, easy-to-use command.

Now that you understand how to execute the entire process with a single command, let's dive deeper into one of the key components the wrapper sets up: the target machine itself.

[Next Chapter: Ansible Target Container](03_ansible_target_container_.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/README.md), [[2]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/RUN_PLAYBOOK.bash), [[3]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/containerfile), [[4]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/inventory/main.yml), [[5]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/playbooks/sample_playbook.yml), [[6]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/roles/requirements.yml)</sup></sub>