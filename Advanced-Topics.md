# Advanced Topics Guide

## Overview

This guide covers advanced features and techniques for the **ans_dev_sandbox_playbook** project, including Ansible Vault management, containerization, and enterprise-grade best practices.

---

## Table of Contents

1. [Ansible Vault Management](#ansible-vault-management)
2. [Docker and Podman Targets](#docker-and-podman-targets)
3. [Ansible Best Practices](#ansible-best-practices)
4. [Advanced Variables and Templating](#advanced-variables-and-templating)
5. [Performance Optimization](#performance-optimization)
6. [Security Hardening](#security-hardening)

---

## Ansible Vault Management

### Understanding Ansible Vault

Ansible Vault is an encryption system for storing sensitive data in YAML files. It allows:
- Encrypting entire files or individual variables
- Version control of encrypted secrets
- Role-based access to vault passwords

### Vault Architecture

```mermaid
graph LR
    A["Secret Data<br/>(Plain Text)"]
    B["Vault Encryption<br/>(AES-256)"]
    C["Encrypted File<br/>(.yml)"]
    D["Vault Password<br/>(./vault-pw.txt)"]
    E["Decrypted Data<br/>(In Memory)"]
    F["Ansible Task<br/>(Uses Secret)"]
    
    A -->|encrypt| B
    B -->|create| C
    
    C -->|decrypt<br/>with| D
    D --> E
    E -->|access| F
    
    style A fill:#ffcccc
    style B fill:#ffe082
    style C fill:#ffebee
    style D fill:#ffd54f
    style E fill:#c8e6c9
    style F fill:#b3e5fc
```

### Creating Vault Files

#### Method 1: Encrypt Existing File

```bash
# Create a plain text file with secrets
cat > secret_vars.yml << EOF
database_password: "super_secret_123"
api_key: "sk_live_abcd1234"
ssl_cert_content: |
  -----BEGIN CERTIFICATE-----
  MIIBkTCB+wIJAKHk...
  -----END CERTIFICATE-----
EOF

# Encrypt the file
ansible-vault encrypt secret_vars.yml

# Verify it's encrypted
cat secret_vars.yml
# Output: $ANSIBLE_VAULT;1.1;AES256
# [encrypted binary content]
```

#### Method 2: Create Encrypted File Directly

```bash
# Create and encrypt in one step
ansible-vault create defaults/vault.yml

# This opens an editor where you type secrets
# When you save and exit, file is automatically encrypted
```

#### Method 3: Encrypt Individual Variables

```yaml
# In a playbook or defaults file
database_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  39623765303836663961306533383933386432353630653465663063643738636562646464626162
  [encrypted content...]
```

### Vault Password Management

#### Using Password File

```bash
# Create password file
echo 'my_vault_password_123' > ~/.vault_pass

# Set restrictive permissions (critical!)
chmod 600 ~/.vault_pass

# Use in playbook
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --vault-password-file ~/.vault_pass
```

**Never commit `vault-pw.txt` to version control!** Add to `.gitignore`:

```bash
echo 'vault-pw.txt' >> .gitignore
echo '/.vault_pass' >> .gitignore
```

#### Interactive Password Entry

```bash
# Prompt for password (default)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --ask-vault-pass

# Enter password when prompted
Vault password:
```

#### Environment Variable

```bash
# Set password via environment
export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass

# Now you don't need --vault-password-file flag
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
```

### Working with Encrypted Files

```bash
# View encrypted file (prompts for password)
ansible-vault view defaults/vault.yml
Vault password:
# [displays decrypted content]

# Edit encrypted file
ansible-vault edit defaults/vault.yml
# [opens editor with decrypted content]
# When you save, file is re-encrypted

# Decrypt for editing in regular editor
ansible-vault decrypt defaults/vault.yml
# [file is now plain text]
# Edit the file...
# Re-encrypt when done
ansible-vault encrypt defaults/vault.yml

# Change vault password
ansible-vault rekey defaults/vault.yml
# [prompts for old and new password]

# Re-encrypt with new password file
ansible-vault rekey --vault-password-file old_pass.txt \
                    --new-vault-password-file new_pass.txt \
                    defaults/vault.yml
```

### Mixing Encrypted and Plain Variables

**Best Practice:** Use separate files for encrypted and plain variables

```bash
# Directory structure
inventory/
├── group_vars/
│   ├── production/
│   │   ├── vars.yml          # Plain variables
│   │   └── vault.yml         # Encrypted variables (vault-encrypted)
│   └── development/
│       ├── vars.yml
│       └── vault.yml
```

**Content of `group_vars/production/vars.yml`:**
```yaml
---
# Non-sensitive configuration
environment: production
server_port: 443
log_level: info
enable_monitoring: true

# Reference vault variables
database_password: "{{ vault_database_password }}"
api_key: "{{ vault_api_key }}"
ssl_certificate: "{{ vault_ssl_certificate }}"
```

**Content of `group_vars/production/vault.yml`:**
```yaml
---
# Encrypted sensitive variables
vault_database_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  [encrypted password]

vault_api_key: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  [encrypted api key]

vault_ssl_certificate: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  [encrypted certificate]
```

### Vault Security Best Practices

####  DO's

1. **Use secure passwords**
   ```bash
   # Generate strong password
   openssl rand -base64 32 > ~/.vault_pass
   chmod 600 ~/.vault_pass
   ```

2. **Store vault passwords securely**
   - Use secret management tools (HashiCorp Vault, AWS Secrets Manager)
   - In CI/CD, use environment variables or secure vaults
   - Never commit passwords to version control

3. **Separate environments**
   ```
   inventory/
   ├── development/
   │   └── vault.yml (dev password)
   ├── staging/
   │   └── vault.yml (staging password)
   └── production/
       └── vault.yml (production password - most secure)
   ```

4. **Rotate passwords periodically**
   ```bash
   # Every 90 days, change vault password
   ansible-vault rekey --vault-password-file old_pass.txt \
                       --new-vault-password-file new_pass.txt \
                       defaults/vault.yml
   ```

####  DON'Ts

1. **Don't commit vault passwords**
   ```bash
   # DON'T do this
   git add vault-pw.txt          # Wrong!
   
   # DO this
   echo 'vault-pw.txt' >> .gitignore
   ```

2. **Don't use weak passwords**
   ```bash
   # Bad
   echo 'password123' > vault-pw.txt
   
   # Good
   openssl rand -base64 32 > vault-pw.txt
   ```

3. **Don't share vault passwords via email/chat**
   - Use secure channels only
   - In teams, use dedicated secret management

4. **Don't encrypt entire playbooks**
   - Only encrypt sensitive data
   - Keep structure and logic visible

---

## Docker and Podman Targets

### Understanding Container Targets

The `containerfile` provides a containerized SSH-accessible target for safe testing of Ansible automation.

### Containerfile Structure

```dockerfile
FROM fedora:latest

# Install OpenSSH and utilities
RUN dnf -y install openssh-server openssh-clients python3 git procps && \
    ssh-keygen -A && \
    dnf clean all

# Expose SSH port
EXPOSE 22

# Health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
  CMD pgrep -x sshd >/dev/null || exit 1

# Run sshd
CMD ["/usr/sbin/sshd", "-dD"]
```

### Container Execution Flow

```mermaid
graph TD
    A["RUN_PLAYBOOK.bash<br/>starts"]
    B["Build container<br/>from containerfile"]
    C["Tag image:<br/>ansible_target"]
    D["Generate SSH<br/>keys"]
    E["Run container:<br/>ansible_target"]
    F["Container listens<br/>on port 2222"]
    G["Ansible SSH to<br/>127.0.0.1:2222"]
    H["Execute tasks<br/>inside container"]
    I["Container stops<br/>on playbook end"]
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    
    style B fill:#ffccbc
    style E fill:#b3e5fc
    style G fill:#f8bbd0
    style H fill:#c8e6c9
```

### Docker vs Podman

| Aspect | Docker | Podman |
|--------|--------|--------|
| **Daemon** | Requires docker daemon | Daemonless |
| **Container Runtime** | containerd | crun or runc |
| **Rootless** | Requires sudo setup | Native support |
| **SELinux** | Limited support | Full support |
| **Installation** | Larger footprint | Lightweight |
| **Compatibility** | Industry standard | OCI-compliant |

### Using Docker

```bash
# Install Docker
curl -fsSL https://get.docker.com | sh

# Start Docker daemon
sudo systemctl start docker
sudo systemctl enable docker

# Run playbook (uses Docker automatically)
./RUN_PLAYBOOK.bash

# View containers
docker ps -a

# View images
docker images | grep ansible_target

# Manually run image
docker run -it -p 2222:22 ansible_target:latest
```

### Using Podman

```bash
# Install Podman
apt install podman      # Ubuntu/Debian
dnf install podman      # Fedora
brew install podman     # macOS

# Run playbook (uses Podman automatically)
./RUN_PLAYBOOK.bash

# View containers
podman ps -a

# View images
podman images | grep ansible_target

# Manually run image
podman run -it -p 2222:22 ansible_target:latest
```

### Port Mapping and SSH

The container maps port 22 (SSH inside container) to port 2222 on host:

```bash
# SSH directly to container
ssh -i ssh_keys/ansible_target -p 2222 root@localhost

# From Ansible inventory
ansible_target:
  ansible_host: 127.0.0.1
  ansible_port: 2222
  ansible_user: root
```

### Container Management

```bash
# List running containers
docker ps        # or: podman ps

# List all containers
docker ps -a     # or: podman ps -a

# View container logs
docker logs ansible_target     # or: podman logs

# Stop container
docker stop ansible_target     # or: podman stop

# Start container
docker start ansible_target    # or: podman start

# Remove container
docker rm ansible_target       # or: podman rm

# View image history
docker history ansible_target:latest

# Inspect container
docker inspect ansible_target  # or: podman inspect
```

### Customizing the Container Image

To modify the container environment, edit `containerfile`:

```dockerfile
FROM fedora:latest

# Add your customizations
RUN dnf install -y \
    curl wget git htop vim \
    python3-devel \
    && dnf clean all

# Add custom configuration
COPY ssh_config /etc/ssh/sshd_config.d/custom.conf

EXPOSE 22
HEALTHCHECK --interval=30s CMD pgrep -x sshd >/dev/null || exit 1
CMD ["/usr/sbin/sshd", "-dD"]
```

Then rebuild:

```bash
# Force rebuild (don't use cache)
docker build --no-cache -f containerfile -t ansible_target .

# or
podman build --no-cache -f containerfile -t ansible_target .
```

---

## Ansible Best Practices

### Role Development Best Practices

```yaml
# 1. Use meaningful role structure
roles/
├── common/           # Applied to all hosts
├── webserver/        # Web server configuration
├── database/         # Database configuration
└── monitoring/       # Monitoring setup

# 2. Use consistent naming conventions
# Variable names: prefix with role name
common_ntp_server: "time.nist.gov"
webserver_port: 80

# Task names: start with verb
- name: Install Apache
- name: Start service
- name: Configure firewall
```

### Playbook Organization

```yaml
# 1. Logical grouping
playbooks/
├── site.yml                    # Deploy everything
├── webservers.yml              # Deploy web servers
├── databases.yml               # Deploy databases
├── deploy.yml                  # Rolling deployment
├── patch.yml                   # Security patches
└── maintenance/
    ├── backup.yml
    ├── restore.yml
    └── cleanup.yml

# 2. Clean structure in playbook
- name: Play name
  hosts: target
  
  # Options first (alphabetical)
  become: true
  gather_facts: true
  
  # Variables
  vars:
    var1: value1
    var2: value2
  
  # Execution blocks
  pre_tasks:
  roles:
  tasks:
  handlers:
  post_tasks:
```

### Idempotency

Write tasks that produce the same result when run multiple times:

```yaml
# BAD - Not idempotent (creates duplicate entries)
- name: Add user to group (BAD)
  shell: "echo 'user_group' >> /etc/group"

# GOOD - Idempotent (uses proper module)
- name: Add user to group (GOOD)
  group:
    name: user_group
    state: present
```

### Error Handling

```yaml
tasks:
  # 1. Use failed_when for conditional failure
  - name: Task that might fail
    shell: /some/command
    failed_when: ansible_failed_when_condition is defined
  
  # 2. Use changed_when for conditional change
  - name: Check service status
    command: systemctl is-active myservice
    register: result
    changed_when: false  # This command doesn't change anything
  
  # 3. Use block/rescue/always for error handling
  - name: Task with error handling
    block:
      - name: Try operation
        command: /risky/command
    rescue:
      - name: Handle failure
        debug:
          msg: "Operation failed, trying alternative"
    always:
      - name: Always cleanup
        file:
          path: /tmp/temp_file
          state: absent
```

---

## Advanced Variables and Templating

### Jinja2 Filters

```yaml
# String filters
- debug:
    msg: "{{ 'hello' | upper }}"        # HELLO
    # msg: "{{ 'HELLO' | lower }}"      # hello
    # msg: "{{ 'hello world' | title }}"  # Hello World

# List filters
- debug:
    msg: "{{ [1,2,3] | length }}"       # 3
    # msg: "{{ [1,2,3] | min }}"        # 1
    # msg: "{{ [1,2,3] | max }}"        # 3
    # msg: "{{ [1,2,3] | sum }}"        # 6

# Conditional filters
- debug:
    msg: "{{ undefined_var | default('default_value') }}"
    # msg: "{{ list_var | selectattr('enabled') | list }}"
    # msg: "{{ list_var | rejectattr('disabled') | list }}"

# JSON filters
- debug:
    msg: "{{ my_dict | to_json }}"
    # msg: "{{ my_dict | to_yaml }}"
    # msg: "{{ my_dict | to_nice_json }}"
```

### Complex Variable Structures

```yaml
# Nested dictionaries
servers:
  web1:
    ip: 192.168.1.1
    port: 80
    ssl: false
  web2:
    ip: 192.168.1.2
    port: 443
    ssl: true

# Access in tasks
- debug:
    msg: "{{ servers.web1.ip }}"  # 192.168.1.1
    # msg: "{{ servers['web1']['port'] }}"  # 80

# Iterate
- name: Configure servers
  template:
    src: nginx.conf.j2
    dest: "/etc/nginx/sites/{{ item.key }}.conf"
  loop: "{{ servers | dict2items }}"
  # item.key = web1, web2
  # item.value.ip, item.value.port, etc.
```

### Dynamic Inventory

```yaml
# Using set_fact for dynamic values
- name: Dynamic inventory
  set_fact:
    dynamic_hosts: "{{ groups['all'] | map(attribute='ansible_host') | list }}"

- name: Use dynamic values
  debug:
    var: dynamic_hosts
```

---

## Performance Optimization

### Reducing Playbook Execution Time

#### 1. Increase Parallelism

```bash
# Default: 5 parallel tasks
# Increase to 20
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -f 20

# Or set via environment variable
export ANSIBLE_FORKS=20
```

#### 2. Skip Fact Gathering

```yaml
- name: Play that doesn't need facts
  hosts: all
  gather_facts: no  # Skip the 30-60 second fact gathering
  
  tasks:
    - name: Task
      debug:
        msg: "Running without facts"
```

#### 3. Use Fact Caching

```bash
# Set via environment variables
export ANSIBLE_CACHE_PLUGIN=jsonfile
export ANSIBLE_CACHE_PLUGIN_CONNECTION=/tmp/ansible_facts
export ANSIBLE_CACHE_PLUGIN_TIMEOUT=3600  # Cache for 1 hour
```

#### 4. Use Serial for Rolling Updates

```yaml
- name: Rolling deployment
  hosts: webservers
  serial: 2  # Update 2 hosts at a time
  
  tasks:
    - name: Update application
      copy:
        src: app/
        dest: /opt/app/
    
    - name: Restart application
      service:
        name: app
        state: restarted
```

#### 5. Use Async Tasks

```yaml
- name: Long-running task
  command: /slow/command
  async: 300  # Allow 300 seconds
  poll: 0     # Don't wait (fire and forget)
  register: slow_task

- name: Check status later
  async_status:
    jid: "{{ slow_task.ansible_job_id }}"
  register: job_result
  until: job_result.finished
  retries: 30
```

---

## Security Hardening

### Secure SSH Configuration

```yaml
# In inventory
all:
  hosts:
    target:
      ansible_host: example.com
      ansible_port: 22
      ansible_user: deploy
      ansible_ssh_private_key_file: ~/.ssh/id_rsa
      # Additional security options
      ansible_ssh_extra_args: "-o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=/dev/null"
      ansible_ssh_pipelining: true  # More efficient
```

### Principle of Least Privilege

```yaml
- name: Run task without unnecessary privileges
  copy:
    src: app.conf
    dest: /etc/app/app.conf
    owner: app
    group: app
    mode: '0644'
  # Only use become: true when needed for this specific task
  become: true
  become_user: app
```

### Credential Management

```yaml
# DO NOT do this:
database_password: "hardcoded_password"

# DO this instead:
database_password: "{{ vault_database_password }}"

# Or use environment variables:
- name: Task using env variable
  shell: mysql -u user -p"{{ lookup('env', 'DB_PASSWORD') }}" -e "SELECT 1"
```

### Logging and Auditing

```yaml
# Enable logging
- name: Task with logging
  command: /important/command
  register: command_result
  changed_when: false

- name: Log the result
  copy:
    content: "{{ command_result.stdout }}"
    dest: /var/log/ansible/command_{{ inventory_hostname }}.log
```

---

## Next Steps

- **Test Your Knowledge:** See [Testing & Validation](./Testing-and-Validation)
- **Troubleshoot Issues:** Check [FAQ & Troubleshooting](./FAQ-and-Troubleshooting)
- **Reference Files:** Review [File Reference](./File-Reference)

---

**Previous Page:** [Helper Scripts](./Helper-Scripts)  
**Next Page:** [Testing & Validation](./Testing-and-Validation)

*Last Updated: November 2024*
