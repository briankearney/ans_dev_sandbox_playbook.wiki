# FAQ and Troubleshooting Guide

## Overview

This guide addresses common questions and issues encountered when working with the **ans_dev_sandbox_playbook** project.

---

## Table of Contents

1. [Frequently Asked Questions](#frequently-asked-questions)
2. [Common Issues and Solutions](#common-issues-and-solutions)
3. [Diagnostic Tools](#diagnostic-tools)
4. [Getting Help](#getting-help)

---

## Frequently Asked Questions

### General Questions

#### Q: What is the difference between this playbook and `ans_dev_sandbox_role`?

**A:** 
- **`ans_dev_sandbox_playbook`** — A wrapper project that demonstrates using roles
- **`ans_dev_sandbox_role`** — The actual reusable role that does the work
- The playbook calls the role through the standard Ansible execution model

#### Q: Can I use this on production servers?

**A:** 
**Not recommended.** This is a demonstration/learning project. The role simply clones a Git repository to a temporary directory. For production:
- Use in non-critical environments first
- Customize for your specific needs
- Add production-specific error handling
- Test thoroughly in staging
- Consider using a configuration management tool (Terraform, etc.) for infrastructure

#### Q: Do I need Docker/Podman?

**A:** 
No. They're optional and used by `RUN_PLAYBOOK.bash` for containerized testing. You can:
- Run playbooks against `localhost` directly
- Configure SSH access to real remote hosts in inventory
- Use the playbook with or without containers

#### Q: How do I run this against real production servers?

**A:** 
1. Update `inventory/main.yml` with real server IPs/hostnames
2. Configure SSH access (keys, users, ports)
3. Adjust variables for production (repository, paths, etc.)
4. Run playbook:
   ```bash
   ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
   ```

---

### Configuration Questions

#### Q: How do I add more hosts to the inventory?

**A:**
Edit `inventory/main.yml`:

```yaml
all:
  hosts:
    localhost:
      ansible_connection: local
    
    # Add new host
    my_server:
      ansible_host: 192.168.1.100
      ansible_port: 22
      ansible_user: admin
  
  children:
    local:
      hosts:
        localhost: {}
```

Then verify:
```bash
ansible all -i inventory/main.yml --list-hosts
```

#### Q: How do I use a different branch of the role?

**A:**
Edit `roles/requirements.yml`:

```yaml
- src: https://github.com/briankearney/ans_dev_sandbox_role
  scm: git
  name: ans_dev_sandbox_role
  version: develop  # Change from 'main' to 'develop'
```

Then reinstall:
```bash
ansible-galaxy install -r roles/requirements.yml --roles-path ./roles --force
```

#### Q: Can I use environment-specific configurations?

**A:**
Yes. Create separate inventory files:

```
inventory/
├── main.yml              # Default/local
├── production.yml        # Production
├── staging.yml          # Staging
└── development.yml      # Development
```

Run with appropriate inventory:
```bash
ansible-playbook -i inventory/production.yml playbooks/sample_playbook.yml
```

---

### Variable and Secret Questions

#### Q: How do I store sensitive data securely?

**A:**
Use Ansible Vault:

```bash
# Create encrypted file
ansible-vault create defaults/secrets.yml

# Edit encrypted file
ansible-vault edit defaults/secrets.yml

# Run playbook with vault
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --ask-vault-pass
```

See [Advanced Topics](./Advanced-Topics) for complete vault guide.

#### Q: How do I pass secrets from CI/CD?

**A:**
In CI/CD (GitHub Actions, GitLab CI, etc.):

```bash
# Store vault password as secret
# Then use in pipeline
echo "${{ secrets.VAULT_PASS }}" > /tmp/vault-pw.txt
chmod 600 /tmp/vault-pw.txt

# Run playbook
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --vault-password-file /tmp/vault-pw.txt

# Clean up
rm /tmp/vault-pw.txt
```

#### Q: Can I override variables from the command line?

**A:**
Yes, use `-e` flag:

```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "git_repo_url=https://github.com/your/repo" \
  -e "git_repo_version=v1.0"
```

---

## Common Issues and Solutions

### Issue: Molecule Verify Fails with argparse.ArgumentError

**Symptoms:** 
```
argparse.ArgumentError: argument --inventory/--ansible-inventory: conflicting option string: --ansible-inventory
ERROR    Verifier tests failed
```

**Cause:** Plugin conflict between `pytest-ansible` and `pytest-testinfra`. Both plugins register the same command-line argument (`--inventory` / `--ansible-inventory`), causing a conflict during pytest initialization. This issue affects Python 3.12+ due to stricter argparse validation and Python 3.13+ has additional compatibility issues.

**Solution:**

The `ACTIVATE_SANDBOX_ENV.bash` script automatically handles this issue by:
1. Selecting Python >3.9 and <3.15 (typically 3.10–3.14)
2. Uninstalling `pytest-ansible` after installing requirements

**Manual Fix (if needed):**
```bash
# 1. Ensure you're using Python >3.9 and <3.15
python --version

# 2. Recreate virtual environment with correct Python version
deactivate
rm -rf .venv
source ACTIVATE_SANDBOX_ENV.bash

# 3. Verify pytest-ansible is not installed
pip list | grep pytest-ansible  # Should show nothing

# 4. Test molecule verify
molecule verify -s default
```

**Alternative Manual Fix:**
```bash
# If you already have the environment, just remove the conflicting package
pip uninstall -y pytest-ansible
molecule verify -s default
```

**Why This Works:**
- `pytest-ansible` is a dependency of `ansible-dev-tools` but is not required for Molecule verify
- Molecule uses `pytest-testinfra` for verify steps, not `pytest-ansible`
- Removing `pytest-ansible` eliminates the plugin conflict without affecting Ansible functionality

**Prevention:**
- Always use `source ACTIVATE_SANDBOX_ENV.bash` to set up your environment
- The activation script ensures the correct Python version and removes conflicting packages
- The fix persists across virtual environment recreations

**Related Files:**
- `ACTIVATE_SANDBOX_ENV.bash` - Auto-removes pytest-ansible
- `pytest.ini` - Contains explanatory comment about the conflict
- `docs/TROUBLESHOOTING.md` - Detailed troubleshooting guide
- `constraints.txt` - Documents excluded packages

**References:**
- Issue reported: December 3, 2025
- Python versions affected: 3.12+ (argparse strictness), 3.13+ (additional incompatibilities)
- Recommended Python versions: 3.10–3.14

---

### Issue: Ansible Command Not Found

**Symptoms:** `ansible: command not found`

**Cause:** Ansible not installed or not in PATH

**Solution:**
```bash
# Install Ansible
pip install ansible

# Or use system package manager
apt install ansible              # Ubuntu/Debian
dnf install ansible              # Fedora/RHEL
brew install ansible             # macOS

# Verify installation
ansible --version
```

### Issue: Python Version Incompatibility

**Symptoms:** 
- `molecule: command not found` after creating virtual environment
- pytest plugin conflicts
- Virtual environment created with an unsupported Python (>= 3.15 or <= 3.9)

**Cause:** The project supports Python >3.9 and <3.15. Using 3.15+ or <=3.9 may cause environment or plugin incompatibilities.

**Solution:**
```bash
# 1. Check available Python versions
ls -1 /usr/bin/python3* | sort -V

# 2. Ensure Python 3.10–3.14 is installed
# Ubuntu/Debian:
sudo apt install python3.12 python3.12-venv

# Fedora/RHEL:
sudo dnf install python3.12

# macOS:
brew install python@3.12

# 3. Recreate virtual environment (script auto-selects correct version)
deactivate
rm -rf .venv
source ACTIVATE_SANDBOX_ENV.bash

# 4. Verify correct Python version is being used
python --version  # Should show a version between 3.10.x and 3.14.x
```

**How the Auto-Selection Works:**
The `ACTIVATE_SANDBOX_ENV.bash` script automatically:
1. Scans `/usr/bin/`, `/usr/local/bin/`, `/opt/*/bin/` for Python interpreters
2. Parses semantic versions and selects the newest version < 3.15.0
3. Creates virtual environment with the selected interpreter
4. Falls back to `python3` in PATH if no suitable candidates are found

---

### Issue: Python Interpreter Not Found on Remote Host

**Symptoms:** `ERROR! the remote module interpreter is /usr/bin/python, but this location is not usable`

**Cause:** Ansible can't find Python on target host

**Solution:**
```yaml
# In inventory/main.yml
all:
  hosts:
    localhost:
      ansible_python_interpreter: /usr/bin/python3
      # Or use auto-detection:
      ansible_python_interpreter: auto_silent
```

Or specify on command line:
```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e 'ansible_python_interpreter=/usr/bin/python3'
```

### Issue: SSH Connection Failed

**Symptoms:** `ERROR! Failed to connect to the host via ssh: Permission denied (publickey)`

**Cause:** SSH key or credentials issue

**Solution:**

```bash
# 1. Verify SSH key exists
test -f ~/.ssh/id_rsa && echo "Key exists" || echo "Key not found"

# 2. Check permissions (must be 600)
chmod 600 ~/.ssh/id_rsa
chmod 700 ~/.ssh

# 3. Test SSH connection
ssh -i ~/.ssh/id_rsa user@host

# 4. Add to inventory
all:
  hosts:
    target:
      ansible_host: target.example.com
      ansible_user: ubuntu
      ansible_ssh_private_key_file: ~/.ssh/id_rsa
```

### Issue: Permission Denied on Task

**Symptoms:** `Permission denied`, task fails with "access denied"

**Cause:** Insufficient privileges for operation

**Solution:**
```yaml
# Option 1: Use become (sudo)
- name: Task requiring elevated privileges
  command: /usr/bin/systemctl restart apache2
  become: true  # Uses sudo
  become_user: root

# Option 2: Run as different user
- name: Task running as specific user
  command: /usr/bin/id
  become: true
  become_user: www-data

# Option 3: Configure sudoers for password-less execution
# On target host, add to /etc/sudoers (use visudo)
# ansible ALL=(ALL) NOPASSWD: ALL
```

### Issue: Container Won't Start

**Symptoms:** `docker: Error response from daemon` or `podman error`

**Cause:** 
- Docker/Podman daemon not running
- Port already in use
- Insufficient permissions

**Solution:**
```bash
# 1. Start Docker daemon
sudo systemctl start docker
sudo systemctl enable docker  # Enable on boot

# 2. Check if daemon is running
docker ps

# 3. Check for port conflicts
netstat -tulpn | grep 2222

# 4. Fix permissions (if needed)
sudo usermod -aG docker $USER
newgrp docker  # Apply group changes
# Then logout and login again

# 5. Try again
./RUN_PLAYBOOK.bash
```

### Issue: Podman Database Configuration Mismatch

**Symptoms:** 
```
ERRO[0000] User-selected graph driver "overlay" overwritten by graph driver "vfs" from database - delete libpod local files to resolve
database configuration mismatch: graphroot "/var/lib/containers/storage" does not match "/home/<user>/.local/share/containers/storage"
Error: database configuration mismatch
```

**Cause:** 
Path inconsistencies in Podman's storage configuration, typically caused by:
- Using VS Code installed via Snap package on Linux
- User home directory path changes
- Switching between rootful and rootless Podman modes
- Stored storage path (graphroot or static directory) does not match current runtime environment

When VS Code is installed via Snap, it runs in a confined environment with different path mappings. This can cause Podman's database to store paths that don't match the runtime environment, especially affecting `~/.local/share/containers/storage` vs `/var/lib/containers/storage`.

**Solution:**

**Option 1: Reset Podman Storage (Recommended - Destroys All Containers and Images)**

```bash
# 1. Stop all running containers
podman stop --all

# 2. Remove all containers, images, volumes, and reset storage
podman system reset --force

# 3. Verify configuration
podman info | grep -A 5 graphRoot

# 4. Test Podman
podman run --rm hello-world
```

⚠️ **Warning:** `podman system reset` will delete ALL containers, images, volumes, and pods. Back up any important data first.

**Option 2: Reconfigure Storage Paths (Preserves Data)**

```bash
# 1. Stop all containers
podman stop --all

# 2. Edit storage configuration
nano ~/.config/containers/storage.conf

# 3. Set consistent paths (example for rootless)
[storage]
driver = "overlay"
graphroot = "/home/$USER/.local/share/containers/storage"
runroot = "/run/user/$UID/containers"

# 4. Restart Podman
podman system migrate

# 5. Verify
podman info | grep -A 5 graphRoot
```

**Option 3: Remove and Recreate Storage Database**

```bash
# 1. Stop all containers
podman stop --all

# 2. Remove Podman's database files (preserves images/containers)
rm -f ~/.local/share/containers/storage/libpod/bolt_state.db
rm -f ~/.local/share/containers/storage/libpod/bolt_state.db-lock

# 3. Recreate database
podman system migrate

# 4. Verify containers are still present
podman ps -a
```

**Prevention:**

1. **Use consistent Podman installation method:**
   ```bash
   # Avoid Snap for VS Code if using Podman
   # Install VS Code via deb package instead:
   wget -O code.deb 'https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64'
   sudo dpkg -i code.deb
   sudo apt-get install -f  # Fix dependencies
   ```

2. **Configure storage.conf explicitly:**
   ```bash
   # Create/edit ~/.config/containers/storage.conf
   mkdir -p ~/.config/containers
   
   cat > ~/.config/containers/storage.conf << 'EOF'
   [storage]
   driver = "overlay"
   graphroot = "$HOME/.local/share/containers/storage"
   
   [storage.options]
   mount_program = "/usr/bin/fuse-overlayfs"
   EOF
   ```

3. **Set environment variables in your shell profile:**
   ```bash
   # Add to ~/.bashrc or ~/.zshrc
   export CONTAINERS_STORAGE_CONF="$HOME/.config/containers/storage.conf"
   ```

**Verification:**

After applying a fix, verify Podman is working correctly:

```bash
# Check storage configuration
podman info | grep -A 10 store

# Expected output should show consistent paths:
# store:
#   configFile: /home/user/.config/containers/storage.conf
#   graphRoot: /home/user/.local/share/containers/storage
#   graphDriverName: overlay

# Test container creation
podman run --rm alpine echo "Podman is working"

# Verify from within VS Code terminal
# (Open VS Code terminal and run the same test)
```

**Related Issues:**
- Container operations fail with path errors
- Podman commands work in regular terminal but fail in VS Code
- "overlay" vs "vfs" driver conflicts
- Rootful/rootless mode inconsistencies

**References:**
- Podman Storage Configuration: https://github.com/containers/storage/blob/main/docs/containers-storage.conf.5.md
- VS Code Snap confinement issues: https://github.com/microsoft/vscode/issues?q=snap
- Reported: December 2025

---

### Issue: Vault Password Wrong

**Symptoms:** `ERROR! Decryption failed (no vault secrets) for 'defaults/main.yml'`

**Cause:** Incorrect vault password provided

**Solution:**
```bash
# 1. Try again with correct password
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --ask-vault-pass
# Enter correct password when prompted

# 2. Or use password file
echo 'correct-password' > ~/.vault_pass
chmod 600 ~/.vault_pass
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --vault-password-file ~/.vault_pass

# 3. If you forgot password, you'll need to:
# - Recover from backup
# - Or re-encrypt with new password (if you have access)
```

### Issue: Task Hangs or Times Out

**Symptoms:** Task runs but never completes, appears stuck

**Cause:** 
- Network connectivity issues
- Slow operations
- Waiting for user input

**Solution:**
```bash
# 1. Increase timeout
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e 'ansible_command_timeout=300'  # 5 minutes

# 2. Enable verbose output to see what's happening
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvvv

# 3. In playbook, set task timeout
- name: Long-running task
  command: /slow/operation
  async: 300    # Allow 300 seconds (5 minutes)
  poll: 10      # Check every 10 seconds

# 4. For shell commands, avoid prompts
- name: Run command without prompts
  shell: |
    command_that_might_prompt < /dev/null
```

### Issue: Git Clone Fails

**Symptoms:** `failed to connect to github.com`, `Repository not found`

**Cause:** 
- Network connectivity
- Invalid repository URL
- Authentication required

**Solution:**
```bash
# 1. Test Git connectivity
git ls-remote https://github.com/briankearney/ans_dev_sandbox_role HEAD

# 2. Verify repository URL in defaults
cat defaults/main.yml | grep git_repo_url

# 3. For private repositories, use SSH with key
- name: Clone private repository
  ansible.builtin.git:
    repo: git@github.com:org/private-repo.git
    dest: /tmp/repo
    key_file: ~/.ssh/github_key

# 4. Or provide credentials inline
- name: Clone with credentials
  ansible.builtin.git:
    repo: "https://user:{{ github_token }}@github.com/org/repo.git"
    dest: /tmp/repo
```

### Issue: File Not Found in Role

**Symptoms:** `ERROR! Unable to find role`, `ERROR! 'include_tasks: {{ file }}' requires a module`

**Cause:** 
- Role not installed
- Wrong path
- Syntax error

**Solution:**
```bash
# 1. Install roles
ansible-galaxy install -r roles/requirements.yml --roles-path ./roles

# 2. Verify role installed
ls -la roles/
ls -la roles/ans_dev_sandbox_role/

# 3. Check include_tasks syntax
# Should be:
- name: Include task
  ansible.builtin.include_tasks:
    file: subtask.yml

# 4. Verify task file exists
ls -la roles/ans_dev_sandbox_role/tasks/

# 5. Check for path issues
# Task files must be relative to tasks/ directory
```

---

## Diagnostic Tools

### Verify Installation

```bash
#!/bin/bash
# Script to verify all components are installed

echo "Checking Ansible installation..."
ansible --version || echo " Ansible not found"

echo "Checking Python..."
python3 --version || echo " Python not found"

echo "Checking Git..."
git --version || echo " Git not found"

echo "Checking Docker/Podman..."
if command -v docker &> /dev/null; then
    echo " Docker found: $(docker --version)"
elif command -v podman &> /dev/null; then
    echo " Podman found: $(podman --version)"
else
    echo "! Neither Docker nor Podman found"
fi

echo "Checking virtual environment..."
if [[ -d .venv ]]; then
    echo " Virtual environment exists"
else
    echo "! Virtual environment not found"
fi
```

### Test Ansible Connectivity

```bash
#!/bin/bash
# Test connection to all inventory hosts

echo "Testing Ansible connectivity..."

# List all hosts
echo "Hosts in inventory:"
ansible all -i inventory/main.yml --list-hosts

# Ping each host
echo "Pinging hosts..."
ansible all -i inventory/main.yml -m ping

# Gather facts
echo "Gathering facts..."
ansible all -i inventory/main.yml -m setup -a "filter=ansible_distribution" | head -20
```

### Debug Role Execution

```bash
#!/bin/bash
# Detailed debugging of role execution

echo "Debugging role execution..."

# List role tasks
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --list-tasks

# List role variables
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --list-vars

# Run with maximum verbosity
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvvv
```

---

## Getting Help

### Resources

1. **Official Documentation**
   - [Ansible Documentation](https://docs.ansible.com/)
   - [Ansible Best Practices](https://docs.ansible.com/ansible/latest/tips_tricks/)

2. **Community**
   - [Ansible Community](https://www.ansible.com/community)
   - [Stack Overflow](https://stackoverflow.com/questions/tagged/ansible) (tag: ansible)
   - [Reddit](https://www.reddit.com/r/ansible/) - r/ansible

3. **Project-Specific**
   - GitHub Issues (on the project repository)
   - Project README.md files
   - Inline comments in playbooks/roles

### How to Report Issues

When reporting a problem, include:

```
**Environment:**
- OS: [Linux/macOS/Windows]
- Python version: [output of `python3 --version`]
- Ansible version: [output of `ansible --version`]
- Container runtime: [Docker/Podman/None]

**Steps to reproduce:**
1. [First step]
2. [Second step]
3. [...]

**Expected behavior:**
[What should happen]

**Actual behavior:**
[What actually happens]

**Error output:**
[Complete error message, wrapped in code block]

**Configuration:**
- Playbook file: [which playbook]
- Inventory file: [which inventory]
- Variables used: [any custom variables]
```

### Example Issue Report

```
**Environment:**
- OS: Ubuntu 22.04
- Python version: 3.10.8
- Ansible version: 2.14.0
- Container runtime: Docker

**Steps to reproduce:**
1. `git clone https://github.com/briankearney/ans_dev_sandbox_playbook.git`
2. `cd ans_dev_sandbox_playbook`
3. `source ACTIVATE_SANDBOX_ENV.bash`
4. `ansible-galaxy install -r roles/requirements.yml --roles-path ./roles`
5. `ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml`

**Error output:**
```
ERROR! 'ans_dev_sandbox_role' is not a valid role
```

**Expected behavior:**
Playbook should execute successfully

**Actual behavior:**
Playbook fails saying role is not valid
```

---

## Quick Reference: Common Commands

```bash
# Setup
source ACTIVATE_SANDBOX_ENV.bash
ansible-galaxy install -r roles/requirements.yml --roles-path ./roles

# Validate
ansible-playbook playbooks/sample_playbook.yml --syntax-check
yamllint playbooks/sample_playbook.yml
ansible-lint playbooks/sample_playbook.yml

# Test
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --check --diff

# Run
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

# Debug
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvvv
ansible all -i inventory/main.yml -m ping
ansible all -i inventory/main.yml -m setup

# Container
./RUN_PLAYBOOK.bash
docker ps  # or: podman ps
```

---

**Previous Page:** [Testing & Validation](./Testing-and-Validation)  
**Next Page:** [File Reference](./File-Reference)

*Last Updated: December 2025*
