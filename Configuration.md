# Configuration Guide - Ansible Development Sandbox Playbook

## Overview

This guide explains how to configure and customize the **ans_dev_sandbox_playbook** project, including inventory setup, variable management, default settings, and Ansible configuration options.

---

## Table of Contents

1. [Ansible Configuration](#ansible-configuration)
2. [Inventory Structure](#inventory-structure)
3. [Variables and Defaults](#variables-and-defaults)
4. [Customization Examples](#customization-examples)
5. [Best Practices](#best-practices)

---

## Ansible Configuration

### Configuration Philosophy: No `ansible.cfg`

**Important:** This project intentionally does **not** include an `ansible.cfg` file. In enterprise environments (Fortune 100 companies, government agencies), configuration files like `ansible.cfg` are often prohibited by security policies due to concerns about:
- Unauthorized configuration changes
- Security policy bypasses
- Audit trail gaps
- Configuration drift across teams

Instead, this repository uses **environment variables** exclusively for configuration.

### Environment-Based Configuration

All Ansible configuration is managed through environment variables written by `python sandbox.py activate` into `.env`. This approach provides:
-  **Enterprise compatibility** - Works in environments that prohibit `ansible.cfg`
-  **Explicit configuration** - All settings visible in one script
-  **Session isolation** - Settings only apply to the current shell session
-  **Easy auditing** - Configuration changes tracked in version control
-  **No side effects** - Doesn't modify global Ansible behavior

### Key Environment Variables

The `python sandbox.py activate` command writes these critical environment variables into `.env`:

```bash
# Core Ansible configuration
export ANSIBLE_ROLES_PATH=roles
export ANSIBLE_LOG_PATH=./ansible.log
export ANSIBLE_VAULT_PASSWORD_FILE="$PLAYBOOK_PATH/vault-pw.txt"

# Callback and output configuration
export ANSIBLE_DISPLAY_ARGS_TO_STDOUT=false
export ANSIBLE_CALLBACKS_ENABLED='profile_tasks'
export ANSIBLE_LOAD_CALLBACK_PLUGINS=true
export ANSIBLE_CALLBACK_RESULT_FORMAT=yaml

# Plugin paths
export ANSIBLE_FILTER_PLUGINS=plugins
export ANSIBLE_LIBRARY=library
```

### Viewing Current Configuration

```bash
# Display all effective Ansible settings
ansible-config dump

# Show only environment variables
env | grep ANSIBLE

# View playbook path and key variables
echo "Playbook path: $PLAYBOOK_PATH"
echo "Roles path: $ANSIBLE_ROLES_PATH"
echo "Log path: $ANSIBLE_LOG_PATH"
```

### Customizing Configuration

To customize Ansible behavior, either:

**Option 1: Edit `.env` after running `python sandbox.py activate`** (Recommended)
```bash
cat >> .env <<'EOF'
ANSIBLE_FORKS=20
ANSIBLE_TIMEOUT=30
EOF
```

**Option 2: Export after activation**
```bash
python sandbox.py activate
source .venv/bin/activate
export ANSIBLE_FORKS=20
```

---

## Inventory Structure

### What is Inventory?

Inventory is a file (or directory) that defines:
- **Hosts** — Machines Ansible manages
- **Groups** — Logical collections of hosts
- **Variables** — Host-specific or group-specific settings
- **Connection details** — How to reach each host

### Inventory File Location

```bash
# Default location
inventory/main.yml

# Specify inventory when running playbooks
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

# Use alternative inventory
ansible-playbook -i custom_inventory.yml playbooks/sample_playbook.yml
```

### Current Inventory Structure

```yaml
---
# Define all hosts and groups
all:
  # Define individual hosts
  hosts:
    # Host 1: Local machine (no SSH needed)
    localhost:
      ansible_connection: local           # Use local connection
      ansible_python_interpreter: auto_silent  # Auto-detect Python
    
    # Host 2: Remote/containerized target
    ansible_target:
      ansible_host: 127.0.0.1            # Hostname or IP
      ansible_port: 2222                 # SSH port
      ansible_python_interpreter: auto_silent
      ansible_user: root                 # SSH user
  
  # Define groups (collections of hosts)
  children:
    # Group: All local hosts
    local:
      hosts:
        localhost: {}
        ansible_target: {}
```

### Host Variables vs Group Variables

```yaml
all:
  hosts:
    # Host-specific variables
    webserver1:
      server_role: web
      server_port: 80
  
  children:
    webservers:
      hosts:
        webserver1: {}
        webserver2: {}
      # Group-specific variables (apply to all hosts in group)
      vars:
        ntp_server: time.nist.gov
        environment: production
```

### Using Group Variables Files

Alternative to inline variables in inventory:

```bash
# Directory structure
inventory/
├── main.yml              # Hosts and groups
├── group_vars/
│   ├── all.yml          # Variables for 'all' group
│   ├── local.yml        # Variables for 'local' group
│   └── webservers.yml   # Variables for 'webservers' group
└── host_vars/
    ├── localhost.yml    # Variables for 'localhost' host
    └── ansible_target.yml
```

**Content of `group_vars/all.yml`:**
```yaml
---
# Variables available to all hosts
default_user: ansible
default_shell: /bin/bash
ntp_enabled: true
```

**Content of `host_vars/localhost.yml`:**
```yaml
---
# Variables specific to localhost
server_type: development
local_temp_dir: /tmp
```

### Dynamic Inventory

For advanced setups with cloud resources, use dynamic inventory plugins:

```bash
# Use AWS EC2 inventory plugin
ansible-playbook -i aws_ec2.yml playbooks/sample_playbook.yml

# Use Docker inventory plugin
ansible-playbook -i docker_hosts.yml playbooks/sample_playbook.yml
```

---

## Variables and Defaults

### Variable Precedence (Priority Order)

Ansible uses this priority order to resolve variables (highest priority first):

1. **Command-line variables** (`-e` flag)
   ```bash
   ansible-playbook ... -e "app_port=8080"
   ```

2. **Play variables** (in playbook)
   ```yaml
   plays:
     vars:
       app_port: 8080
   ```

3. **Block variables** (in playbook)
   ```yaml
   blocks:
     - name: Block name
       vars:
         app_port: 8080
   ```

4. **Task variables** (in playbook)
   ```yaml
   tasks:
     - name: Task name
       vars:
         app_port: 8080
   ```

5. **Host variables** (inventory)
   ```yaml
   hosts:
     myhost:
       app_port: 8080
   ```

6. **Group variables** (inventory)
   ```yaml
   children:
     mygroup:
       vars:
         app_port: 8080
   ```

7. **Role defaults** (`roles/<role>/defaults/main.yml`)
8. **Role variables** (`roles/<role>/vars/main.yml`)
9. **Facts** (gathered from target host at runtime)

### Default Variables Location

**File:** `defaults/main.yml`

**Current defaults:**
```yaml
---
# Sample plain text variable
sample_message: "Hello from sample playbook"
```

### How to Override Defaults

#### Method 1: Command Line
```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "sample_message='Custom message'"
```

#### Method 2: In Playbook
```yaml
---
- name: Apply role with custom variables
  hosts: all
  
  vars:
    sample_message: "Custom message from playbook"
  
  roles:
    - role: ans_dev_sandbox_role
```

#### Method 3: In Inventory
```yaml
all:
  hosts:
    localhost:
      ansible_connection: local
      sample_message: "Custom message from inventory"
```

#### Method 4: In Group Variables File
```yaml
# group_vars/all.yml
---
sample_message: "Custom message for all hosts"
```

### Variable Naming Conventions

Follow these conventions for consistency:

```yaml
# Use snake_case (not camelCase)
server_name: webserver1
app_port: 8080
enable_https: true

# Prefix sensitive variables with vault_
vault_db_password: "{{ lookup('password', '/dev/null', length=20) }}"
db_password: "{{ vault_db_password }}"

# Use descriptive, hierarchical names
httpd_service_enabled: true
httpd_service_state: started
httpd_port: 80
httpd_ssl_enabled: true
```

### Accessing Variables in Tasks

```yaml
- name: Use variables in task
  debug:
    msg: "Server name is {{ server_name }} on port {{ app_port }}"
```

### Complex Variables (Lists and Dicts)

```yaml
# List variables
allowed_users:
  - admin
  - john
  - jane

# Dictionary variables
database:
  host: localhost
  port: 5432
  name: mydb
  credentials:
    user: dbuser
    password: secret

# Access in task
- debug:
    msg: "First user: {{ allowed_users[0] }}"

- debug:
    msg: "Database host: {{ database.host }}"
```

---

## Customization Examples

### Example 1: Adding a New Host to Inventory

```yaml
# inventory/main.yml
all:
  hosts:
    localhost:
      ansible_connection: local
    
    # Add new host
    production_server:
      ansible_host: 192.168.1.100
      ansible_port: 22
      ansible_user: ubuntu
      ansible_python_interpreter: auto_silent
      
      # Host-specific variables
      environment: production
      server_role: web
  
  children:
    local:
      hosts:
        localhost: {}
    
    # New group
    production:
      hosts:
        production_server: {}
      vars:
        # Group-specific variables
        enable_monitoring: true
        backup_enabled: true
```

**Verify the new host:**
```bash
ansible all -i inventory/main.yml --list-hosts
ansible production_server -i inventory/main.yml -m ping
```

### Example 2: Creating Custom Variables File

```bash
# Create group variables file
mkdir -p inventory/group_vars
touch inventory/group_vars/production.yml
```

**Content of `inventory/group_vars/production.yml`:**
```yaml
---
# Production environment variables
environment: production
enable_ssl: true
log_level: info
backup_frequency: daily
backup_retention_days: 30

# Production-specific services
services:
  - name: httpd
    state: started
    enabled: true
  - name: postgresql
    state: started
    enabled: true
```

### Example 3: Modifying Default Variables

**Original `defaults/main.yml`:**
```yaml
---
sample_message: "Hello from sample playbook"
git_repo_url: "https://github.com/example/repo.git"
git_repo_dest: "/tmp/repo"
```

**Updated version with more options:**
```yaml
---
# Core variables
sample_message: "Hello from sample playbook"

# Git repository settings
git_repo_url: "https://github.com/briankearney/ans_dev_sandbox_role.git"
git_repo_dest: "/tmp/sandbox_repo"
git_repo_version: "main"

# Logging
log_level: "info"
log_format: "json"

# Timeouts and retries
connection_timeout: 30
max_retries: 3
```

### Example 4: Using Vault for Secrets

**Create a vault file:**
```bash
ansible-vault create inventory/group_vars/production/vault.yml
```

**Content of vault file:**
```yaml
---
# Encrypted sensitive variables
vault_db_password: "SuperSecretPassword123!"
vault_api_key: "sk_live_abcd1234efgh5678"
vault_ssl_key: |
  -----BEGIN PRIVATE KEY-----
  MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQDU8...
  -----END PRIVATE KEY-----
```

**Reference in regular variables file (`inventory/group_vars/production/vars.yml`):**
```yaml
---
db_password: "{{ vault_db_password }}"
api_key: "{{ vault_api_key }}"
ssl_key: "{{ vault_ssl_key }}"
```

**Run playbook with vault:**
```bash
# Prompt for vault password
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --ask-vault-pass

# Use vault password file
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --vault-password-file ./vault-pw.txt
```

### Example 5: Environment-Specific Configuration

```bash
# Directory structure for multi-environment setup
inventory/
├── dev/
│   ├── hosts.yml
│   └── group_vars/
│       └── all.yml
├── staging/
│   ├── hosts.yml
│   └── group_vars/
│       └── all.yml
└── production/
    ├── hosts.yml
    └── group_vars/
        └── all.yml
```

**Run with environment:**
```bash
# Development
ansible-playbook -i inventory/dev/hosts.yml playbooks/sample_playbook.yml

# Staging
ansible-playbook -i inventory/staging/hosts.yml playbooks/sample_playbook.yml

# Production
ansible-playbook -i inventory/production/hosts.yml playbooks/sample_playbook.yml
```

---

## Best Practices

###  DO's

1. **Use descriptive variable names**
   ```yaml
   # Good
   webserver_port: 80
   
   # Bad
   port: 80
   ```

2. **Keep variables organized by purpose**
   ```yaml
   # Grouping related variables
   httpd:
     port: 80
     user: apache
     service_state: started
   ```

3. **Use YAML multi-line strings for complex values**
   ```yaml
   # Good
   long_description: |
     This is a long description
     that spans multiple lines
   
   # Less readable
   long_description: "This is a long description that spans multiple lines"
   ```

4. **Document variable purposes**
   ```yaml
   # Enable HTTPS for all connections
   enable_https: true
   
   # Number of retries before failing
   max_retries: 3
   ```

5. **Use Vault for sensitive data**
   ```yaml
   # Use vault for passwords, keys, etc.
   vault_db_password: "{{ vault_db_password }}"
   vault_api_token: "{{ vault_api_token }}"
   ```

###  DON'Ts

1. **Don't hardcode secrets in regular files**
   ```yaml
   # Bad
   db_password: "SuperSecret123!"
   ```

2. **Don't mix variable sources unpredictably**
   - Keep related variables in one place
   - Document which files override which

3. **Don't use dynamic variable names (usually)**
   ```yaml
   # Bad - hard to understand and debug
   "{{ item }}_host": "{{ host }}"
   
   # Good - clear and explicit
   server_host: "{{ host }}"
   ```

4. **Don't overuse role defaults when group variables are clearer**
   - Use role defaults for role-specific settings
   - Use group/host variables for environment-specific settings

---

## Configuration Validation

### Validate Inventory Syntax

```bash
# List all hosts in inventory
ansible-inventory -i inventory/main.yml --list

# Get specific group
ansible-inventory -i inventory/main.yml --graph

# Get YAML format
ansible-inventory -i inventory/main.yml --yaml
```

### Validate Playbook Syntax

```bash
# Check playbook syntax
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --syntax-check

# Dry-run with diff
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --check --diff
```

### Validate Configuration with Linters

```bash
# Install linters
pip install ansible-lint yamllint

# Lint Ansible files
ansible-lint playbooks/

# Lint YAML files
yamllint defaults/main.yml inventory/main.yml
```

---

## Troubleshooting Configuration Issues

### Issue: Inventory Host Not Found

**Problem:** `ERROR! Unable to parse...as an inventory source`

**Solution:**
```bash
# Verify inventory file exists
test -f inventory/main.yml && echo "File exists"

# Validate YAML syntax
yamllint inventory/main.yml

# Test with ansible-inventory
ansible-inventory -i inventory/main.yml --list
```

### Issue: Variable Not Found

**Problem:** `ERROR! The variable 'my_var' is undefined`

**Solution:**
```bash
# Check variable precedence (debug task)
- debug:
    var: my_var

# Check all available variables
- debug:
    var: hostvars
```

### Issue: SSH Connection Failed

**Problem:** `ERROR! Failed to connect to the host via ssh`

**Solution:**
```yaml
# Ensure correct SSH settings in inventory
ansible_host: correct_ip_or_hostname
ansible_port: 22                    # Default SSH port
ansible_user: correct_username
ansible_ssh_private_key_file: /path/to/key
```

---

## Advanced Configuration Topics

### Using Ansible Filters with Variables

```yaml
- name: Use filters with variables
  debug:
    msg: "{{ sample_message | upper }}"  # Output: HELLO FROM SAMPLE PLAYBOOK

- name: Use default filter
  debug:
    msg: "{{ undefined_var | default('default value') }}"  # Output: default value

- name: Use conditional filter
  debug:
    msg: "{{ my_list | selectattr('enabled', 'equalto', true) | list }}"
```

### Dynamic Variable Loading

```yaml
- name: Load variables from file
  include_vars:
    file: vars/dynamic_vars.yml
    name: dynamic_vars

- name: Use dynamic variables
  debug:
    var: dynamic_vars
```

---

## Next Steps

- **Learn Architecture Details:** See [Architecture Guide](./Architecture)
- **Understand Playbooks:** Check [Playbooks Documentation](./Playbooks)
- **Master the Role:** Read [Ansible Role Reference](./Ansible-Role-Reference)
- **Advanced Configuration:** Explore [Advanced Topics](./Advanced-Topics)

---

**Previous Page:** [Architecture Guide](./Architecture)  
**Next Page:** [Playbooks Documentation](./Playbooks)

*Last Updated: November 2024*
