# Playbooks Documentation - Ansible Development Sandbox Playbook

## Overview

This guide explains how to understand, create, modify, and execute Ansible playbooks in the **ans_dev_sandbox_playbook** project.

---

## Table of Contents

1. [Understanding Playbooks](#understanding-playbooks)
2. [Sample Playbook Walkthrough](#sample-playbook-walkthrough)
3. [Playbook Anatomy](#playbook-anatomy)
4. [Running Playbooks](#running-playbooks)
5. [Common Patterns](#common-patterns)
6. [Creating Custom Playbooks](#creating-custom-playbooks)
7. [Best Practices](#best-practices)

---

## Understanding Playbooks

### What is a Playbook?

An Ansible playbook is a YAML file that defines a series of plays. Each play:
- Targets specific hosts or groups
- Defines variables and settings
- Contains tasks, roles, handlers, and other constructs

**Playbook Structure:**
```
Playbook (file)
  ├─ Play 1
  │   ├─ Hosts definition
  │   ├─ Variables
  │   ├─ Pre-tasks
  │   ├─ Roles
  │   ├─ Tasks
  │   ├─ Handlers
  │   └─ Post-tasks
  │
  └─ Play 2 (another set of hosts)
      ├─ Hosts definition
      ├─ Tasks
      └─ ...
```

### Playbook Execution Flow

```mermaid
graph TD
    A["Load Playbook File<br/>(YAML)"]
    B["Parse Plays"]
    C["For Each Play"]
    D["Resolve Target Hosts"]
    E["Gather Facts<br/>(optional)"]
    F["Execute Pre-tasks"]
    G["Include Roles"]
    H["Execute Tasks"]
    I["Execute Handlers<br/>(if notified)"]
    J["Execute Post-tasks"]
    K["Move to Next Play"]
    L["Generate Report"]
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K -->|more plays| C
    K -->|no more plays| L
    
    style A fill:#fff3e0
    style B fill:#e8f5e9
    style H fill:#f3e5f5
    style L fill:#e1f5ff
```

---

## Sample Playbook Walkthrough

### Current Sample Playbook

**File:** `playbooks/sample_playbook.yml`

```yaml
---
- name: Apply ans_dev_sandbox_role to localhost
  hosts: all
  gather_facts: false

  vars:
    # Example message - using correct spelling
    sample_message: "Hello from sample playbook"

  roles:
    - role: ans_dev_sandbox_role

  post_tasks:
    - name: Clean up temporary directory created by ans_dev_sandbox_role
      ansible.builtin.file:
        path: "{{ temp_dir_results.path }}"
        state: absent
      when: temp_dir_results is defined and temp_dir_results.path is defined
      failed_when: false
...
```

### Section-by-Section Breakdown

#### 1. Play Declaration
```yaml
- name: Apply ans_dev_sandbox_role to localhost
```
- **`-`** — Starts a new play in the playbook
- **`name`** — Descriptive name for the play (displayed in output)

#### 2. Host Definition
```yaml
  hosts: all
```
- **`hosts`** — Which hosts to target
- **`all`** — All hosts from inventory
- **Alternatives:** `localhost`, `webservers`, specific hostnames

#### 3. Options
```yaml
  gather_facts: false
```
- **`gather_facts`** — Whether to gather system facts
- **`false`** — Skip fact gathering (faster, but facts unavailable)
- **`true`** — Gather facts (default)

#### 4. Variables
```yaml
  vars:
    sample_message: "Hello from sample playbook"
```
- Defines play-level variables
- Accessible in all tasks/roles in this play

#### 5. Roles Section
```yaml
  roles:
    - role: ans_dev_sandbox_role
```
- **`roles`** — Include reusable roles
- **`role`** — Name of role to include
- Roles execute their tasks on each host

#### 6. Post-Tasks Section
```yaml
  post_tasks:
    - name: Clean up temporary directory created by ans_dev_sandbox_role
      ansible.builtin.file:
        path: "{{ temp_dir_results.path }}"
        state: absent
      when: temp_dir_results is defined and temp_dir_results.path is defined
      failed_when: false
```
- **Post-tasks** — Run after roles and main tasks
- **`when`** — Conditional execution
- **`failed_when`** — Treat as failure only if condition is true

---

## Playbook Anatomy

### Complete Playbook Structure

```yaml
---
# Play 1
- name: Descriptive play name
  hosts: target_group
  
  # Options
  become: true                    # Run with elevated privileges
  remote_user: ubuntu            # SSH user
  gather_facts: true             # Gather system facts
  vars_files:                     # Load variables from files
    - vars/main.yml
  environment:                    # Set environment variables
    HTTP_PROXY: http://proxy:8080
  
  # Variables defined inline
  vars:
    app_name: myapp
    app_port: 8080
  
  # Pre-execution tasks
  pre_tasks:
    - name: Pre-task name
      debug:
        msg: "Running before roles"
  
  # Roles to include
  roles:
    - role: common
      vars:
        package_name: curl
    - role: webserver
  
  # Main tasks
  tasks:
    - name: Main task
      debug:
        msg: "Main playbook task"
  
  # Handler definitions (triggered by notify)
  handlers:
    - name: Restart service
      service:
        name: httpd
        state: restarted
  
  # Post-execution tasks
  post_tasks:
    - name: Post-task name
      debug:
        msg: "Running after roles and tasks"

# Play 2 (targeting different hosts)
- name: Another play
  hosts: database_servers
  tasks:
    - name: Database task
      debug:
        msg: "Database setup"
```

### Play-Level Keywords

| Keyword | Purpose | Example |
|---------|---------|---------|
| `name` | Play description | `"Deploy web application"` |
| `hosts` | Target hosts/groups | `all`, `webservers`, `localhost` |
| `vars` | Define variables | `app_port: 8080` |
| `vars_files` | Load variables from file | `- vars/secrets.yml` |
| `tasks` | List of tasks to execute | Task definitions |
| `roles` | Include roles | `- role: common` |
| `handlers` | Define handlers | Handler definitions |
| `pre_tasks` | Run before roles | Setup tasks |
| `post_tasks` | Run after roles | Cleanup tasks |
| `become` | Privilege escalation | `true` or `false` |
| `gather_facts` | Gather host facts | `true` or `false` |
| `remote_user` | SSH user | `ubuntu`, `root` |
| `environment` | Environment variables | `HTTP_PROXY: http://...` |

---

## Running Playbooks

### Basic Execution

```bash
# Run playbook with default inventory
ansible-playbook playbooks/sample_playbook.yml

# Run with specific inventory
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

# Run with verbose output
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -v
```

### Common Command-Line Options

```bash
# Verbosity levels
-v, -vv, -vvv, -vvvv       # Increase verbosity (4 levels)

# Inventory options
-i inventory/main.yml       # Use specific inventory
--inventory-type host_list  # Specify inventory type

# Variable options
-e '{"key":"value"}'       # Pass extra variables
--extra-vars @vars.json    # Load variables from file

# Execution options
--check                     # Dry-run mode
--diff                      # Show what would change
--syntax-check              # Check syntax only
-f 10                       # Set parallelism (10 forks)
--serial 5                  # Run on 5 hosts at a time

# Filtering options
--tags "tag1,tag2"          # Run only tasks with these tags
--skip-tags "tag1"          # Skip tasks with these tags
--start-at-task "Task Name" # Start from specific task

# SSH options
--private-key ~/key.pem     # SSH private key
--user ubuntu               # SSH user
--ask-pass                  # Prompt for SSH password

# Vault options
--ask-vault-pass            # Prompt for vault password
--vault-password-file file  # Use password file

# Debugging options
--step                      # Confirm each task before running
--syntax-check              # Check syntax only
--list-hosts                # List target hosts
--list-tasks                # List tasks to be executed
```

### Practical Examples

#### Example 1: Dry-Run Before Execution
```bash
# See what would change
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --check --diff

# If satisfied, run for real
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
```

#### Example 2: Run with Extra Variables
```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "sample_message='Production Deploy'" \
  -e "environment=production"
```

#### Example 3: Run Specific Tags
```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --tags "deploy,restart"
```

#### Example 4: Run with Increased Parallelism
```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -f 20  # Run on 20 hosts in parallel
```

#### Example 5: Debug Execution Step-by-Step
```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --step --start-at-task "Task name"
```

---

## Common Patterns

### Pattern 1: Conditional Execution

```yaml
tasks:
  - name: Install package on specific distribution
    package:
      name: httpd
      state: present
    when: ansible_distribution == "Fedora"
  
  - name: Configure only if variable is set
    template:
      src: config.j2
      dest: /etc/app.conf
    when: configure_app is defined and configure_app
```

### Pattern 2: Loops

```yaml
tasks:
  - name: Install multiple packages
    package:
      name: "{{ item }}"
      state: present
    loop:
      - curl
      - wget
      - git

  - name: Create users
    user:
      name: "{{ item.name }}"
      shell: "{{ item.shell }}"
      state: present
    loop:
      - { name: john, shell: /bin/bash }
      - { name: jane, shell: /bin/zsh }
```

### Pattern 3: Handlers and Notifications

```yaml
tasks:
  - name: Update configuration
    template:
      src: app.conf.j2
      dest: /etc/app/app.conf
    notify: Restart app service

handlers:
  - name: Restart app service
    service:
      name: app
      state: restarted
```

### Pattern 4: Blocks for Error Handling

```yaml
tasks:
  - name: Try to start service
    block:
      - name: Start service
        service:
          name: httpd
          state: started
    rescue:
      - name: Service failed to start
        debug:
          msg: "Service startup failed, trying alternative method"
    always:
      - name: Log action
        debug:
          msg: "Service startup attempt completed"
```

### Pattern 5: Register and Debug

```yaml
tasks:
  - name: Get system info
    command: uname -a
    register: system_info

  - name: Display system info
    debug:
      var: system_info.stdout_lines

  - name: Use registered result in condition
    debug:
      msg: "System is 64-bit"
    when: "'x86_64' in system_info.stdout"
```

### Pattern 6: Variable Templating

```yaml
tasks:
  - name: Use variables in templates
    debug:
      msg: |
        Server: {{ inventory_hostname }}
        Port: {{ app_port }}
        Environment: {{ environment | default('development') }}

  - name: Complex template
    set_fact:
      config_path: "/etc/{{ app_name }}/{{ environment }}/config.yml"

  - name: Use computed variable
    debug:
      var: config_path
```

---

## Creating Custom Playbooks

### Step 1: Create Playbook File

```bash
# Create new playbook
touch playbooks/my_custom_playbook.yml
```

### Step 2: Start with Basic Structure

```yaml
---
- name: My Custom Playbook
  hosts: all
  gather_facts: false
  
  vars:
    my_variable: "my_value"
  
  tasks:
    - name: First task
      debug:
        msg: "Hello from my custom playbook"
```

### Step 3: Add Tasks

```yaml
---
- name: Deploy Web Application
  hosts: webservers
  gather_facts: true
  become: true
  
  vars:
    app_name: myapp
    app_port: 8080
    app_user: appuser
  
  pre_tasks:
    - name: Update package cache
      package:
        name: "*"
        state: latest

  roles:
    - role: common
    - role: webserver

  tasks:
    - name: Copy application files
      copy:
        src: files/app/
        dest: "/opt/{{ app_name }}"
        owner: "{{ app_user }}"
        group: "{{ app_user }}"
        mode: '0755'
    
    - name: Start application
      service:
        name: "{{ app_name }}"
        state: started
        enabled: true
    
    - name: Verify application is running
      wait_for:
        host: localhost
        port: "{{ app_port }}"
        timeout: 30

  post_tasks:
    - name: Send notification
      debug:
        msg: "Application deployment completed"

  handlers:
    - name: Restart application
      service:
        name: "{{ app_name }}"
        state: restarted
```

### Step 4: Validate and Test

```bash
# Check syntax
ansible-playbook playbooks/my_custom_playbook.yml --syntax-check

# List tasks
ansible-playbook playbooks/my_custom_playbook.yml --list-tasks

# Dry-run
ansible-playbook -i inventory/main.yml playbooks/my_custom_playbook.yml \
  --check --diff

# Execute
ansible-playbook -i inventory/main.yml playbooks/my_custom_playbook.yml
```

---

## Best Practices

###  DO's

1. **Give every play a descriptive name**
   ```yaml
   - name: Configure web servers
   ```

2. **Give every task a clear action-verb name**
   ```yaml
   - name: Install Apache web server
   ```

3. **Use modules instead of shell commands**
   ```yaml
   # Good
   - package:
       name: curl
       state: present
   
   # Avoid
   - shell: "apt-get install curl"
   ```

4. **Use Fully Qualified Collection Names (FQCN)**
   ```yaml
   # Good
   - ansible.builtin.file:
       path: /tmp/file
       state: touch
   
   # Works but less explicit
   - file:
       path: /tmp/file
       state: touch
   ```

5. **Document complex logic with comments**
   ```yaml
   # This condition ensures the task only runs on production
   # servers that have the necessary certificates installed
   - name: Enable SSL
     template:
       src: ssl.conf.j2
       dest: /etc/httpd/conf/ssl.conf
     when: 
       - environment == 'production'
       - ssl_cert_path is defined
   ```

6. **Use handlers for service restarts**
   ```yaml
   - name: Update configuration
     template:
       src: app.conf.j2
       dest: /etc/app/config
     notify: Restart application
   
   handlers:
     - name: Restart application
       service:
         name: app
         state: restarted
   ```

###  DON'Ts

1. **Don't hardcode values that should be variables**
   ```yaml
   # Bad
   - service:
       name: httpd
       port: 80
   
   # Good
   - service:
       name: "{{ web_server_name }}"
       port: "{{ web_server_port }}"
   ```

2. **Don't use shell for simple operations**
   ```yaml
   # Bad
   - shell: "mkdir -p /app"
   
   # Good
   - file:
       path: /app
       state: directory
       mode: '0755'
   ```

3. **Don't ignore errors without good reason**
   ```yaml
   # Bad
   - command: /some/command
     ignore_errors: true
   
   # Better
   - command: /some/command
     failed_when: false
     when: optional_task
   ```

4. **Don't make plays too long**
   - Break into multiple logical plays
   - Consider creating a role

5. **Don't skip variable documentation**
   ```yaml
   # Always document what variables mean
   vars:
     # Port for HTTP service (default: 80)
     http_port: 80
     
     # Enable HTTPS enforcement
     enforce_https: true
   ```

---

## Playbook Debugging

### Enable Verbose Output

```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvvv
```

### Use Debug Module

```yaml
- name: Display variable value
  debug:
    var: my_variable

- name: Display custom message
  debug:
    msg: "The value is {{ my_variable }}"

- name: Display all variables for host
  debug:
    var: hostvars[inventory_hostname]
```

### Check Task Execution

```bash
# List all tasks without running
ansible-playbook playbooks/sample_playbook.yml --list-tasks

# Start from specific task
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --start-at-task "Task Name"

# Run with step confirmation
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --step
```

---

## Performance Optimization

### Tips for Faster Playbook Execution

```bash
# 1. Increase parallelism (forks)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -f 50

# 2. Skip gathering facts if not needed
# (set gather_facts: false in playbook)

# 3. Use serial for rolling updates
# (set serial: 5 in play)

# 4. Cache facts between runs
# (set ANSIBLE_CACHE_PLUGIN environment variables)

# 5. Use local connection for localhost
# (set ansible_connection: local in inventory)
```

---

## Next Steps

- **Learn About Roles:** See [Ansible Role Reference](./Ansible-Role-Reference)
- **Explore Advanced Topics:** Check [Advanced Topics](./Advanced-Topics)
- **Test Your Playbooks:** Read [Testing & Validation](./Testing-and-Validation)
- **Troubleshoot Issues:** Visit [FAQ & Troubleshooting](./FAQ-and-Troubleshooting)

---

**Previous Page:** [Configuration Guide](./Configuration)  
**Next Page:** [Ansible Role Reference](./Ansible-Role-Reference)

*Last Updated: November 2024*
