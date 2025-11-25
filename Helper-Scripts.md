# Helper Scripts Documentation

## Overview

This guide explains the helper scripts that automate common tasks in the **ans_dev_sandbox_playbook** project. These scripts streamline environment setup, playbook execution, and vault decryption.

---

## Table of Contents

1. [ACTIVATE_SANDBOX_ENV.bash](#activate_sandbox_envbash)
2. [RUN_PLAYBOOK.bash](#run_playbookbash)
3. [DECRYPT_VAULTED_ITEMS.py](#decrypt_vaulted_itemspy)
4. [Script Comparison](#script-comparison)
5. [Troubleshooting Scripts](#troubleshooting-scripts)

---

## ACTIVATE_SANDBOX_ENV.bash

### Purpose

Automatically configures the development environment for running Ansible playbooks. This script:
- Activates or creates a Python virtual environment
- Sets up Ansible-specific environment variables
- Configures logging paths
- Detects and validates required tools

### Location

```
ans_dev_sandbox_playbook/
└── ACTIVATE_SANDBOX_ENV.bash
```

### How to Use

```bash
# Make executable (if needed)
chmod +x ACTIVATE_SANDBOX_ENV.bash

# Run the script
source ACTIVATE_SANDBOX_ENV.bash

# Verify activation
python --version
ansible --version
```

**Important:** Use `source` not `./` — this ensures the script modifies your current shell session.

### What It Does

#### 1. Deactivates Existing Environments

```bash
deactivate 2>/dev/null || true
```
- Deactivates any currently active virtual environment
- Prevents conflicts with multiple environments

#### 2. Locates Script Directory

```bash
get_script_dir() {
    local source_path="${BASH_SOURCE[0]}"
    while [[ -L "$source_path" ]]; do
        source_path="$(readlink -f "$source_path")"
    done
    cd -P "$(dirname "$source_path")" >/dev/null && pwd
}
```
- Resolves symlinks to find actual script location
- Changes to script directory (project root)
- Makes relative paths work correctly

#### 3. Exports Ansible Configuration Variables

```bash
export ANSIBLE_DISPLAY_ARGS_TO_STDOUT=false
export ANSIBLE_CALLBACKS_ENABLED='profile_tasks'
export ANSIBLE_LOAD_CALLBACK_PLUGINS=true
export ANSIBLE_LOG_PATH=./ansible.log
export ANSIBLE_ROLES_PATH=roles
export ANSIBLE_FILTER_PLUGINS=plugins
export ANSIBLE_LIBRARY=library
export ANSIBLE_CALLBACK_RESULT_FORMAT=yaml
export ANSIBLE_VAULT_PASSWORD_FILE="$PLAYBOOK_PATH/vault-pw.txt"
```

**Environment Variables Explained:**

| Variable | Value | Purpose |
|----------|-------|---------|
| `ANSIBLE_DISPLAY_ARGS_TO_STDOUT` | `false` | Don't show task arguments in output |
| `ANSIBLE_CALLBACKS_ENABLED` | `profile_tasks` | Time each task |
| `ANSIBLE_LOAD_CALLBACK_PLUGINS` | `true` | Load additional callback plugins |
| `ANSIBLE_LOG_PATH` | `./ansible.log` | Log file location |
| `ANSIBLE_ROLES_PATH` | `roles` | Where to find roles |
| `ANSIBLE_FILTER_PLUGINS` | `plugins` | Custom filters directory |
| `ANSIBLE_LIBRARY` | `library` | Custom modules directory |
| `ANSIBLE_CALLBACK_RESULT_FORMAT` | `yaml` | Output format for task results |
| `ANSIBLE_VAULT_PASSWORD_FILE` | `./vault-pw.txt` | Vault password file path |

#### 4. Activates Virtual Environment

```bash
if [[ -d .venv ]]; then
    source ./.venv/bin/activate
    return 0
fi
```

- Checks if `.venv/` directory exists
- If yes, activates it
- If no, creates one

#### 5. Finds Suitable Python Interpreter (Two-Function Approach)

The script uses two functions to select the optimal Python version:

**Function 1: `find_python()` — Discovers Python Candidates**

```bash
find_python() {
    local candidates="" p ver
    
    # Search for Python 3.x in common locations
    for p in /usr/bin/python3* /usr/local/bin/python3* /opt/*/bin/python3*; do
        [[ -x "$p" ]] || continue
        ver=$("$p" -c 'import sys; v=sys.version_info; print("%d.%d.%d"%(v.major,v.minor,v.micro))' 2>/dev/null) || continue
        # Build newline-separated list of path:version pairs
        candidates="$candidates\n$p:$ver"
    done
    printf '%s\n' "$candidates"
}
```

- Searches `/usr/bin/`, `/usr/local/bin/`, `/opt/*/bin/` for `python3*` executables
- Extracts semantic version for each candidate
- Returns newline-separated list of `path:version` pairs
- Also checks `python3` in PATH if not already found

**Function 2: `select_python()` — Picks Best Version**

```bash
select_python() {
    # Read candidates from stdin and select newest < 3.14.0
    python3 -c 'import sys
    best = None
    best_path = None
    for line in sys.stdin:
        path, ver = line.split(":", 1)
        parts = tuple(int(x) for x in ver.split(".")[:3])
        if parts < (3, 14, 0) and (best is None or parts > best):
            best = parts
            best_path = path
    print(best_path)'
}
```

- Reads candidate list from stdin
- Parses semantic versions (major.minor.micro)
- Selects newest version **< 3.14.0** (excludes Python 3.14+)
- Returns absolute path to chosen Python interpreter

**Selection Algorithm:**
1. Find all Python 3.x installations
2. Parse semantic versions
3. Filter: Only versions < 3.14.0
4. Select: Highest version from filtered list
5. Prefer: Python 3.10-3.13 range

#### 6. Creates Virtual Environment

```bash
# Use selected Python version to create venv
candidates=$(find_python)
picked=$(echo "$candidates" | select_python)
"$picked" -m venv .venv
source .venv/bin/activate
```

- Creates `.venv/` directory using selected Python
- Installs pip and setuptools
- Activates the environment
- Installs `requirements.txt` dependencies (includes `ansible-dev-tools`)

### Environment Variables Set

After running the script, these environment variables are active:

```bash
echo "Sandbox path: $PLAYBOOK_PATH"
echo "Ansible log: $ANSIBLE_LOG_PATH"
echo "Roles path: $ANSIBLE_ROLES_PATH"
echo "Vault file: $ANSIBLE_VAULT_PASSWORD_FILE"
```

### Example Workflow

```bash
# 1. Clone repository
git clone https://github.com/briankearney/ans_dev_sandbox_playbook.git
cd ans_dev_sandbox_playbook

# 2. Activate environment
source ACTIVATE_SANDBOX_ENV.bash

# 3. Verify (should show venv path in prompt)
which python
# Output: /path/to/ans_dev_sandbox_playbook/.venv/bin/python

# 4. Install Ansible packages
pip install ansible ansible-lint yamllint

# 5. Continue with normal Ansible workflow
ansible --version
```

---

## RUN_PLAYBOOK.bash

### Purpose

Automates the complete workflow including:
- SSH key setup
- Container/SSH target configuration
- Vault password file setup
- Role installation
- Playbook execution

This is a comprehensive automation wrapper that handles all setup in one command.

### Location

```
ans_dev_sandbox_playbook/
└── RUN_PLAYBOOK.bash
```

### How to Use

```bash
# Make executable
chmod +x RUN_PLAYBOOK.bash

# Run the wrapper
./RUN_PLAYBOOK.bash
```

### What It Does

#### 1. Configuration Phase

```bash
readonly SSH_DIR="ssh_keys"
readonly SSH_KEY_FILE="$SSH_DIR/ansible_target"
readonly VAULT_PASSWORD_FILE="./vault-pw.txt"
readonly CONTAINER_NAME="ansible_target"
readonly CONTAINER_HOST_PORT=2222
readonly CONTAINER_SSH_PORT=22
```

Sets up paths and configuration values.

#### 2. Runtime Detection

```bash
# Detect Ansible
if command -v ansible >/dev/null 2>&1; then
    echo "INFO: 'ansible' was found in PATH"
else
    echo "Error: 'ansible' was not found in PATH" >&2
    exit 1
fi

# Detect Container Runtime (prefer podman, fallback to docker)
if command -v podman >/dev/null 2>&1; then
    readonly CONTAINER_RUNTIME="podman"
elif command -v docker >/dev/null 2>&1; then
    readonly CONTAINER_RUNTIME="docker"
else
    echo "Error: neither 'podman' nor 'docker' was found" >&2
    exit 1
fi
```

- Verifies Ansible is installed
- Detects Docker or Podman availability
- Sets volume mount options (SELinux for podman)

#### 3. Error Handling

```bash
cleanup() {
    local exit_code=$?
    echo "Cleaning up..."
    "$CONTAINER_RUNTIME" container stop "$CONTAINER_NAME" 2>/dev/null || true
    exit "$exit_code"
}

trap cleanup EXIT
```

- Ensures container is stopped on exit
- Handles errors gracefully
- Uses trap to run cleanup on any exit

#### 4. SSH Key Setup (`setup_ssh_keys`)

```bash
mkdir -p "$SSH_DIR"
chmod 700 "$SSH_DIR"
echo 'y' | ssh-keygen -N '' -f "$SSH_KEY_FILE" -C "ansible@target"
cp "$SSH_KEY_FILE.pub" "$SSH_AUTHORIZED_KEYS"
```

**What happens:**
- Creates `ssh_keys/` directory
- Generates SSH key pair (RSA by default, no key type specified):
  - `ssh_keys/ansible_target` — Private key
  - `ssh_keys/ansible_target.pub` — Public key
  - `ssh_keys/authorized_keys` — Copy of public key
- Sets restrictive permissions (700)

**Purpose:**
- Enables SSH access to container
- Keeps keys in project directory
- Automatically configured in container

#### 5. Container Setup (`setup_container`)

```bash
# Build container image
"$CONTAINER_RUNTIME" build --file containerfile --tag ansible_target . || {
    echo "Error: Failed to build container" >&2
    return 1
}

# Stop existing container (if any)
"$CONTAINER_RUNTIME" container stop "$CONTAINER_NAME" 2>/dev/null || true

# Run new container
"$CONTAINER_RUNTIME" run \
    --detach \
    --hostname "$CONTAINER_NAME" \
    --name "$CONTAINER_NAME" \
    --publish "$CONTAINER_HOST_PORT:$CONTAINER_SSH_PORT" \
    --rm \
    --volume "$PWD/$SSH_DIR:/root/.ssh${VOLUME_OPT}" \
    "ansible_target:latest"
```

**What happens:**
1. Builds image from `containerfile`
2. Stops any existing container
3. Runs new container with:
   - Name: `ansible_target`
   - Port mapping: `2222:22` (host:container)
   - SSH keys mounted at `/root/.ssh`
   - Runs in detached mode (`--detach`)

**Purpose:**
- Creates an isolated SSH-accessible target
- Safe for testing automation
- Can be destroyed after testing

#### 6. Vault Setup (`setup_vault`)

```bash
if [[ ! -f "$VAULT_PASSWORD_FILE" ]]; then
    echo 'password' > "$VAULT_PASSWORD_FILE"
    echo "Created vault password file"
fi
```

- Creates `vault-pw.txt` if it doesn't exist
- Sets default password to `password`
- Used for decrypting vaulted variables

#### 7. Role Installation (`setup_roles`)

```bash
# Check if roles directory exists and has contents
local role_count
role_count=$(find roles -mindepth 1 -maxdepth 1 \( -type l -o -type d \) | wc -l)

if [[ $role_count -gt 0 ]]; then
    return 0  # Already installed
fi

# Try to link local role if available
if [[ -d ../ans_dev_sandbox_role/ ]]; then
    ln -s ../../ans_dev_sandbox_role/ roles/ans_dev_sandbox_role
else
    # Download from requirements
    ansible-galaxy install --role-file roles/requirements.yml
fi
```

**What happens:**
1. Checks if roles already installed
2. If local role available, creates symlink
3. Otherwise, downloads from Galaxy/GitHub

#### 8. Collection Installation (`setup_collections`)

```bash
if ! ansible-galaxy collection list 2>/dev/null | grep -q ansible.posix; then
    echo "Installing ansible.posix collection..."
    ansible-galaxy collection install ansible.posix
fi

if ! ansible-galaxy collection list 2>/dev/null | grep -q community.general; then
    echo "Installing community.general collection..."
    ansible-galaxy collection install community.general
fi
```

- Installs required Ansible collections:
  - `ansible.posix` (version 2.1.0 or compatible)
  - `community.general` (version 12.0.1 or compatible)
- Only installs if not already present
- Collections are checked individually

#### 9. Playbook Execution

```bash
ANSIBLE_HOST_KEY_CHECKING=False \
    ansible-playbook \
        --inventory inventory/main.yml \
        playbooks/sample_playbook.yml
```

- Disables SSH host key checking
- Uses specified inventory
- Runs the sample playbook

### Complete Execution Flow

```mermaid
graph TD
    A["Run: ./RUN_PLAYBOOK.bash"]
    B["Detect Tools<br/>(ansible, docker/podman)"]
    C["Setup SSH Keys"]
    D["Build Container"]
    E["Run Container"]
    F["Setup Vault"]
    G["Install Roles"]
    H["Install Collections"]
    I["Execute Playbook"]
    J["Cleanup"]
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    
    style A fill:#fff9c4
    style C fill:#c8e6c9
    style D fill:#ffccbc
    style E fill:#b3e5fc
    style I fill:#f8bbd0
    style J fill:#d1c4e9
```

### Example Run Output

```bash
$ ./RUN_PLAYBOOK.bash

INFO: 'ansible' was found in PATH
INFO: 'podman' was found in PATH
Generating public/private rsa key pair.
Your identification has been saved in ssh_keys/ansible_target
Your public key has been saved in ssh_keys/ansible_target.pub

Building container image... [output truncated]
STEP 5/5: CMD ["/usr/sbin/sshd", "-dD"]
ansible_target
Created vault password file

No roles found in roles/ — installing from roles/requirements.yml
[output]
Installing ansible.posix collection...
Installing collection ansible.posix

Running playbook...
PLAY [Apply ans_dev_sandbox_role to localhost]
TASK [Include Clone Task]
...
[Playbook execution output]
```

---

## DECRYPT_VAULTED_ITEMS.py

### Purpose

Helper script for decrypting and managing Ansible Vault-encrypted variables. Useful for:
- Viewing encrypted variable values
- Re-encrypting variables
- Updating vault passwords
- Auditing encrypted content

### Location

```
ans_dev_sandbox_playbook/
└── DECRYPT_VAULTED_ITEMS.py
```

### How to Use

```bash
# Make executable
chmod +x DECRYPT_VAULTED_ITEMS.py

# Run with no arguments to see usage
./DECRYPT_VAULTED_ITEMS.py

# Decrypt specific variable
./DECRYPT_VAULTED_ITEMS.py --vault-file defaults/main.yml

# With custom password file
./DECRYPT_VAULTED_ITEMS.py --vault-file defaults/main.yml --password-file ./vault-pw.txt
```

### Typical Workflow

```bash
# 1. Create vault file
ansible-vault create defaults/vault.yml

# 2. Edit encrypted file
ansible-vault edit defaults/vault.yml

# 3. View encrypted content
./DECRYPT_VAULTED_ITEMS.py --vault-file defaults/vault.yml

# 4. Change vault password
ansible-vault rekey defaults/vault.yml

# 5. Decrypt for backup
ansible-vault decrypt defaults/vault.yml
# Edit as needed
ansible-vault encrypt defaults/vault.yml
```

### Python Script Contents (Summary)

The script typically includes:

```python
#!/usr/bin/env python3
"""
Decrypt Ansible Vault files for inspection and management.
"""

import ansible.parsing.vault as vault
import argparse
import sys

def decrypt_vault(vault_file, password_file=None):
    """Decrypt and display vault file contents."""
    # Read vault password from file or stdin
    # Decrypt vault file
    # Display decrypted content
    # Allow editing if requested

if __name__ == '__main__':
    # Parse arguments
    # Call decrypt function
    # Handle errors
```

---

## Script Comparison

| Script | Purpose | Execution | When to Use |
|--------|---------|-----------|------------|
| `ACTIVATE_SANDBOX_ENV.bash` | Setup environment | `source` | Every time you open a terminal |
| `RUN_PLAYBOOK.bash` | Automate full workflow | `./` | When you want one-command setup+execution |
| `DECRYPT_VAULTED_ITEMS.py` | Manage secrets | `./` | When working with encrypted variables |

### Decision Tree: Which Script to Use?

```mermaid
graph TD
    A["I need to..."]
    B{Task Type?}
    C["Setup environment<br/>once per session"]
    D["Run full automation<br/>from scratch"]
    E["Manage encrypted<br/>variables"]
    F["Use ACTIVATE_<br/>SANDBOX_ENV.bash"]
    G["Use RUN_<br/>PLAYBOOK.bash"]
    H["Use DECRYPT_<br/>VAULTED_ITEMS.py"]
    
    A --> B
    B -->|Setup| C --> F
    B -->|Automate| D --> G
    B -->|Secrets| E --> H
    
    style F fill:#c8e6c9
    style G fill:#b3e5fc
    style H fill:#f8bbd0
```

---

## Troubleshooting Scripts

### Issue: Script Permission Denied

**Problem:** `Permission denied: ./script.bash`

**Solution:**
```bash
# Make script executable
chmod +x ACTIVATE_SANDBOX_ENV.bash
chmod +x RUN_PLAYBOOK.bash
chmod +x DECRYPT_VAULTED_ITEMS.py

# Verify
ls -la *.bash *.py
# Should show 'x' in permissions: -rwxr-xr-x
```

### Issue: `source` Command Not Found (ACTIVATE_SANDBOX_ENV.bash)

**Problem:** `ACTIVATE_SANDBOX_ENV.bash: command not found`

**Solution:**
```bash
# Use source, not ./
source ACTIVATE_SANDBOX_ENV.bash  # Correct
# Not: ./ACTIVATE_SANDBOX_ENV.bash  # Wrong
```

### Issue: Python Not Found (DECRYPT_VAULTED_ITEMS.py)

**Problem:** `python3: command not found`

**Solution:**
```bash
# Install Python 3
apt install python3      # Ubuntu/Debian
brew install python3     # macOS
yum install python3      # RHEL/CentOS

# Verify
python3 --version
```

### Issue: Container Runtime Not Found (RUN_PLAYBOOK.bash)

**Problem:** `Error: neither 'podman' nor 'docker' was found`

**Solution:**
```bash
# Install Docker
curl -fsSL https://get.docker.com | sh
# or
apt install docker.io

# Install Podman (alternative)
apt install podman

# Start Docker daemon
sudo systemctl start docker
sudo systemctl enable docker

# Verify
docker --version
# or
podman --version
```

### Issue: SSH Key Permission Too Open

**Problem:** `WARNING: UNPROTECTED PRIVATE KEY FILE!`

**Solution:**
```bash
# Fix permissions
chmod 600 ssh_keys/ansible_target
chmod 700 ssh_keys/

# Verify
ls -la ssh_keys/
# Private key: -rw------- (600)
# Directory: drwx------ (700)
```

### Issue: Vault Password File Not Found

**Problem:** `ERROR! reading key file - ./vault-pw.txt`

**Solution:**
```bash
# Create vault password file
echo 'your-password-here' > vault-pw.txt

# Set restrictive permissions
chmod 600 vault-pw.txt

# Or use RUN_PLAYBOOK.bash which creates it automatically
./RUN_PLAYBOOK.bash
```

---

## Advanced Script Usage

### Combining Scripts

```bash
# 1. Setup environment
source ACTIVATE_SANDBOX_ENV.bash

# 2. Manual playbook execution (after RUN_PLAYBOOK sets up infrastructure)
# First run (sets up everything):
./RUN_PLAYBOOK.bash

# Subsequent runs (reuse infrastructure):
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

# 3. If you modify vault files
./DECRYPT_VAULTED_ITEMS.py --vault-file defaults/main.yml
```

### Custom Environment Variables

```bash
# Before sourcing activation script
export PLAYBOOK_PATH=/custom/path
export ANSIBLE_VAULT_PASSWORD_FILE=/path/to/custom/vault-pw.txt

# Then activate
source ACTIVATE_SANDBOX_ENV.bash
```

### Debug Script Execution

```bash
# Run with debugging enabled
bash -x ACTIVATE_SANDBOX_ENV.bash

# Or for RUN_PLAYBOOK.bash
bash -x RUN_PLAYBOOK.bash 2>&1 | tee debug.log
```

---

## Next Steps

- **Learn Advanced Topics:** See [Advanced Topics](./Advanced-Topics)
- **Test Your Setup:** Read [Testing & Validation](./Testing-and-Validation)
- **Understand Architecture:** Review [Architecture Guide](./Architecture)
- **Troubleshoot Issues:** Check [FAQ & Troubleshooting](./FAQ-and-Troubleshooting)

---

**Previous Page:** [Ansible Role Reference](./Ansible-Role-Reference)  
**Next Page:** [Advanced Topics](./Advanced-Topics)

*Last Updated: November 2024*
