# Getting Started with Ansible Development Sandbox Playbook

## Overview

This guide provides a complete walkthrough for setting up and running the **ans_dev_sandbox_playbook** project. Whether you're new to Ansible or an experienced practitioner, you'll find step-by-step instructions to get up and running in minutes.

**Time to Complete:** ~10-15 minutes  
**Difficulty Level:** Beginner-friendly

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation Steps](#installation-steps)
3. [Quick Start Scenarios](#quick-start-scenarios)
4. [Verification](#verification)
5. [Next Steps](#next-steps)

---

## Prerequisites

Before beginning, ensure you have the following installed:

### Required
- **Ansible** (ansible-core >= 2.14 recommended)
  - Install: `pip install ansible` or `apt install ansible`
- **Python** (>= 3.10, < 3.14)
  - The activation script automatically selects the newest available Python version
  - Tested with Python 3.10, 3.11, 3.12, 3.13
  - Install: `apt install python3` or `brew install python3`
- **Git** (for version control)
  - Install: `apt install git` or `brew install git`
- **Bash** shell (usually pre-installed on Linux/Mac)

### Optional but Recommended
- **Docker** or **Podman** (for containerized test targets)
- **ansible-lint** & **yamllint** (for code validation)
- **Molecule** (for testing - installed automatically via requirements.txt)

### Check Your System

```bash
# Verify Ansible installation
ansible --version

# Verify Python version (should be >= 3.10, < 3.14)
python3 --version

# Verify Git
git --version
```

Expected output should show version numbers:
- ansible-core >= 2.14
- Python >= 3.10, < 3.14

---

## Installation Steps

### Step 1: Clone the Repository

```bash
# Clone the repository
git clone https://github.com/briankearney/ans_dev_sandbox_playbook.git

# Navigate to the project directory
cd ans_dev_sandbox_playbook

# List files to confirm successful clone
ls -la
```

You should see directories like `playbooks/`, `inventory/`, `roles/`, `molecule/`, `tests/`, etc.

### Step 2: Set Up Virtual Environment (Recommended)

Creating a Python virtual environment isolates dependencies and prevents conflicts with system packages.

```bash
# Activate the included sandbox environment setup
source ACTIVATE_SANDBOX_ENV.bash
```

This script will:
- Deactivate any existing virtual environment
- Locate or create a Python virtual environment in `.venv/`
- Configure Ansible environment variables
- Set up logging paths
- Install Python dependencies from `requirements.txt`

**Note:** The `requirements.txt` uses `ansible-dev-tools`, a meta-package that bundles:
- `ansible-core` — Core Ansible engine
- `ansible-lint` — Linting tool
- `molecule` — Testing framework
- `yamllint` — YAML validation
- Other development tools

**Alternative: Manual Virtual Environment Setup**

If the provided script doesn't work, set up manually:

```bash
# Create a virtual environment
python3 -m venv sandbox_env

# Activate it
source sandbox_env/bin/activate

# Upgrade pip, setuptools
pip install --upgrade pip setuptools wheel
```

### Step 3: Install Role Dependencies

The playbook uses the `ans_dev_sandbox_role`, which needs to be downloaded from GitHub.

```bash
# Install roles from the requirements file
ansible-galaxy install -r roles/requirements.yml --roles-path ./roles

# Verify installation
ls -la ./roles/
# You should see: ans_dev_sandbox_role/
```

If the role download fails, verify your internet connection and GitHub access.

### Step 4: Install Optional Collections

Some tasks may require additional Ansible collections:

```bash
# Install the posix collection (contains useful Unix-like utilities)
ansible-galaxy collection install ansible.posix

# Verify
ansible-galaxy collection list
```

### Step 5: Verify Configuration

Check that Ansible can read the configuration and inventory:

```bash
# Display Ansible configuration (verify paths are correct)
ansible-config view

# Display inventory
ansible-inventory -i inventory/main.yml --list
```

---

## Quick Start Scenarios

### Scenario A: Run Playbook Against Localhost (Simplest)

This runs the sample playbook directly against your local machine.

```bash
# Activate environment
source ACTIVATE_SANDBOX_ENV.bash

# Run the playbook
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -v
```

**Flags explained:**
- `-i inventory/main.yml` — Use the specified inventory file
- `-v` — Verbose output (use `-vv` or `-vvv` for more detail)

### Scenario B: Dry-Run (Check Mode)

Preview what would happen without making changes:

```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --check --diff
```

**Flags explained:**
- `--check` — Don't make changes (check mode)
- `--diff` — Show what would change

### Scenario C: Run with Containerized Target

If you have Docker or Podman, use the provided automation:

```bash
# Make the wrapper script executable
chmod +x RUN_PLAYBOOK.bash

# Run the automated setup and execution
./RUN_PLAYBOOK.bash
```

This script will:
- Generate SSH keys for the container
- Build a Docker/Podman image from the Containerfile
- Start an SSH-enabled container
- Install roles and collections
- Execute the playbook against the container

### Scenario D: Using Custom Variables

Modify the playbook variables before running:

```bash
# Edit the sample variables
nano playbooks/sample_playbook.yml

# Or set them via command line
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "sample_message='Custom Message'"
```

---

## Verification

### Test 1: Inventory Recognition

```bash
ansible all -i inventory/main.yml --list-hosts
```

Expected: Should list `localhost` and `ansible_target` from the `local` group.

### Test 2: Ping Remote Hosts

```bash
# Ping localhost (local connection)
ansible localhost -i inventory/main.yml -m ping
```

Expected output:
```
localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

### Test 3: Gather Facts

```bash
ansible all -i inventory/main.yml -m setup -a "filter=ansible_distribution"
```

Expected: Distribution information for each host.

### Test 4: Run a Simple Task

```bash
ansible localhost -i inventory/main.yml -m debug -a "msg='Hello Ansible!'"
```

Expected: Your message should be printed.

### Test 5: Full Playbook Execution

```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
```

Expected: Play runs successfully with no errors.

---

## Common Issues During Setup

### Issue: Command Not Found (ansible)

**Problem:** `ansible: command not found`

**Solution:**
```bash
# Install Ansible
pip install ansible

# Or using system package manager
apt install ansible          # Ubuntu/Debian
brew install ansible         # macOS
yum install ansible          # RHEL/CentOS
```

### Issue: Python Interpreter Not Found

**Problem:** `ERROR: the remote module interpreter is /usr/bin/python, but this location is not usable by this plugin`

**Solution:** Ansible can usually auto-detect Python. If issues persist:
```bash
# In inventory/main.yml, ensure this is set:
ansible_python_interpreter: auto_silent
```

### Issue: SSH Connection Failed

**Problem:** When using containerized targets, `Connection refused`

**Solution:**
```bash
# Ensure Docker/Podman is running
docker ps  # or podman ps

# Rebuild the container
chmod +x RUN_PLAYBOOK.bash
./RUN_PLAYBOOK.bash
```

### Issue: Module Not Found

**Problem:** `MODULE NOT FOUND`

**Solution:**
```bash
# Install required collections
ansible-galaxy collection install ansible.posix community.general
```

**Note:** The project uses specific collection versions:
- `ansible.posix` — Version 2.1.0 or compatible
- `community.general` — Version 12.0.1 or compatible

These are installed automatically by `RUN_PLAYBOOK.bash` if not present.

---

## Understanding Key Files

### `ACTIVATE_SANDBOX_ENV.bash`
Environment setup script that:
- Creates and activates Python virtual environment
- Sets Ansible configuration via environment variables
- Installs Python dependencies from requirements.txt
- Provides isolated, session-scoped configuration

**Note:** This project does not use `ansible.cfg`. All configuration is done via environment variables.

### `inventory/main.yml`
Defines hosts and groups:
```yaml
all:
  hosts:
    localhost:
      ansible_connection: local
  children:
    local:
      hosts:
        localhost: {}
```

### `playbooks/sample_playbook.yml`
The main playbook that applies the role:
```yaml
- name: Apply ans_dev_sandbox_role to localhost
  hosts: all
  roles:
    - role: ans_dev_sandbox_role
```

### `roles/requirements.yml`
Specifies roles to download from Galaxy:
```yaml
- src: https://github.com/briankearney/ans_dev_sandbox_role
  scm: git
  name: ans_dev_sandbox_role
  version: main
```

---

## Next Steps

 **Congratulations! You've successfully set up the playbook.**

Here's where to go next:

1. **Understand the Architecture** → Read the [Architecture Guide](./Architecture)
2. **Learn About Configuration** → Check the [Configuration Guide](./Configuration)
3. **Explore the Role** → See the [Ansible Role Reference](./Ansible-Role-Reference)
4. **Experiment with Playbooks** → Review [Playbooks Documentation](./Playbooks)
5. **Master Advanced Features** → Study [Advanced Topics](./Advanced-Topics)

---

## Ansible Command Reference

### Common Playbook Commands

```bash
# Standard playbook run
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

# Verbose output (add more v's for even more detail)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -v
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vv
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvv

# Dry-run with diff
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --check --diff

# Run specific tags only
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --tags "tag_name"

# Skip specific tags
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --skip-tags "tag_name"

# Pass extra variables
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -e "var_name=value"

# Start from specific task
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --start-at-task "Task Name"

# Specify number of parallel tasks (forks)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -f 10
```

---

## Tips for Success

 **Always use `--check --diff` first** when testing new playbooks  
 **Use verbose flags** (`-v`, `-vv`, `-vvv`) to debug issues  
 **Read the ansible.cfg file** to understand configuration  
 **Keep inventory organized** in groups for clarity  
 **Use meaningful names** for plays and tasks  
 **Test locally before deploying** to production  
 **Document your changes** with comments  

---

## Resources for Learning More

- [Ansible Official Documentation](https://docs.ansible.com/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/tips_tricks/)
- [YAML Syntax Guide](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html)
- [Ansible Modules Index](https://docs.ansible.com/ansible/latest/modules/modules_by_category.html)
- [Community Ansible Examples](https://github.com/ansible/ansible-examples)

---

**Next Page:** [Architecture Guide](./Architecture)

*Last Updated: November 2024*
