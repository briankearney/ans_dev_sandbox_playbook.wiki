# Ansible Role Reference - ans_dev_sandbox_role

## Overview

The **ans_dev_sandbox_role** is a demonstration Ansible role showcasing best practices for role development, Git operations, vault management, and modular task design. This role is used by the playbook to demonstrate a complete automation workflow.

---

## Table of Contents

1. [Role Overview](#role-overview)
2. [Role Structure](#role-structure)
3. [File-by-File Summary](#file-by-file-summary)
4. [Tasks Explanation](#tasks-explanation)
5. [Variables and Vault](#variables-and-vault)
6. [Using the Role](#using-the-role)
7. [Extending the Role](#extending-the-role)
8. [Role Execution Flow](#role-execution-flow)

---

## Role Overview

### What is ans_dev_sandbox_role?

**ans_dev_sandbox_role** is a reusable Ansible role that demonstrates:
- Standard role directory structure
- Task organization and include_tasks patterns
- Git repository cloning via Ansible
- Temporary file management
- Vault-encrypted variables
- File discovery and reporting

### Purpose

This role serves as an **educational example** showing:
- How to organize tasks in a maintainable structure
- How to handle Git operations in automation
- How to use Ansible Vault for secrets
- How to work with temporary files
- How to report on task results

### GitHub Source

```
Repository: https://github.com/briankearney/ans_dev_sandbox_role
Branch: main
Maintained by: Brian Kearney
License: MIT
```

---

## Role Structure

### Complete Directory Layout

```
ans_dev_sandbox_role/
│
├── 📝 Documentation
│   ├── README.md                 # Role documentation
│   └── LICENSE                   # MIT License
│
├── 📁 tasks/                     # Task definitions (execution layer)
│   ├── main.yml                  # Main task entry point
│   ├── git_clone.yml             # Git cloning task (included)
│   └── README.md                 # Task documentation
│
├── 📁 defaults/                  # Default variables (lowest priority)
│   ├── main.yml                  # Default variable values
│   └── README.md                 # Defaults documentation
│
├── 📁 vars/                      # Role variables (higher priority)
│   ├── main.yml                  # Role-specific variables
│   └── README.md                 # Variables documentation
│
├── 📁 meta/                      # Galaxy metadata
│   ├── main.yml                  # Role metadata, dependencies, platforms
│   └── README.md                 # Metadata documentation
│
├── 📁 .github/                   # GitHub metadata
│   └── .copilot-instructions.md  # Development guidelines
│
├── 🔧 Helper Scripts
│   ├── ACTIVATE_SANDBOX_ENV.bash # Environment setup
│   ├── DECRYPT_VAULTED_ITEMS.py  # Vault decryption helper
│   └── (Role-level scripts)
│
└── 📁 .git/                      # Git repository metadata
```

---

## File-by-File Summary

### 1. `tasks/main.yml`

**Purpose:** Primary task entry point for the role

**Content:**
```yaml
---
- name: Include Clone Task
  ansible.builtin.include_tasks:
    file: git_clone.yml
```

**Explanation:**
- This is the file Ansible executes when the role is included
- Uses `include_tasks` to load additional task files
- Demonstrates the pattern of breaking tasks into logical modules
- Paths are relative to the tasks/ directory

**When it's used:** Always, when the role is applied to a host

---

### 2. `tasks/git_clone.yml`

**Purpose:** Perform Git repository cloning and file discovery

**Content (summarized):**
```yaml
---
# Task 1: Create temporary directory
- name: Create Temporary Directory
  ansible.builtin.tempfile:
    state: directory
    suffix: _ansible_sandbox
  register: temp_dir_results

# Task 2: Clone repository from GitHub
- name: Clone GitHub Repository
  ansible.builtin.git:
    repo: "{{ git_repo_url }}"
    dest: "{{ temp_dir_results.path }}/"
    version: "{{ git_repo_version }}"
  register: git_clone_results

# Task 3: Find all files in cloned directory
- name: List Cloned Files
  ansible.builtin.find:
    paths: "{{ temp_dir_results.path }}"
    recurse: true
  register: find_results

# Task 4: Display results
- name: Display Files Found in Repository
  ansible.builtin.debug:
    msg: |
      Repository cloned successfully...
      Total files: {{ find_results.files | length }}
```

**Key Concepts:**
- **Task 1 - Tempfile**: Creates a secure temporary directory
  - Uses `ansible.builtin.tempfile` module
  - Stores path in `temp_dir_results` variable
  - Automatic cleanup via `state: directory`

- **Task 2 - Git Clone**: Clones a repository
  - Uses `ansible.builtin.git` module
  - Requires: repo URL, destination path, version (branch/tag)
  - Sets environment variables to suppress prompts
  - Registers results in `git_clone_results`

- **Task 3 - File Discovery**: Finds all files recursively
  - Uses `ansible.builtin.find` module
  - Scans temporary directory
  - Returns list of files in `find_results.files`

- **Task 4 - Display**: Shows results to user
  - Uses `ansible.builtin.debug` module
  - Displays repository path and file count
  - Demonstrates Jinja2 filtering (map, length, to_nice_yaml)

**When it's executed:** When the role is applied, via include_tasks from main.yml

---

### 3. `defaults/main.yml`

**Purpose:** Provide default variable values (lowest priority)

**Content:**
```yaml
---
# Simple username variable with default value
ans_dev_sandbox_role_some_username: "{{ some_username | default('UserName') }}"

# Sample vault-protected password variable
ans_dev_sandbox_role_some_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  [encrypted content...]

# Git repository configuration
git_repo_url: "https://github.com/briankearney/ans_dev_sandbox_role"
git_repo_version: "main"
```

**Key Points:**
- These are the **lowest priority** variables
- Can be overridden by playbook variables, inventory, or command-line
- **Naming convention**: Prefix with role name (`ans_dev_sandbox_role_`)
  - Makes it clear which role owns the variable
  - Prevents conflicts with other roles/playbooks

- **Vault variable**: Password field is encrypted
  - Uses `!vault` tag for Ansible Vault
  - Can be decrypted with `DECRYPT_VAULTED_ITEMS.py` script
  - In playbooks, referenced like any other variable

**Variables Explained:**

| Variable | Default | Purpose |
|----------|---------|---------|
| `ans_dev_sandbox_role_some_username` | `UserName` | Example username variable |
| `ans_dev_sandbox_role_some_password` | (encrypted) | Example secret/vault variable |
| `git_repo_url` | `https://github.com/briankearney/ans_dev_sandbox_role` | Repository to clone |
| `git_repo_version` | `main` | Git branch/tag to checkout |

---

### 4. `vars/main.yml`

**Purpose:** Store role-internal variables (higher priority than defaults)

**Content:**
```yaml
---
# Role-specific internal variables
# These override defaults and should not be user-overridden
```

**Explanation:**
- This file is typically left empty or minimal in this role
- Used for role-internal variables that shouldn't be overridden
- Higher priority than `defaults/main.yml`
- Lower priority than playbook/inventory/CLI variables

---

### 5. `meta/main.yml`

**Purpose:** Galaxy metadata and role dependencies

**Content:**
```yaml
---
galaxy_info:
  author: "Brian Kearney"
  description: "Ansible role providing a development sandbox and demo tasks for testing/CI."
  role_name: ans_dev_sandbox_role
  namespace: mcindi
  company: "McIndi Solutions"
  license: "MIT"
  min_ansible_version: "2.9"
  platforms:
    - name: EL          # Enterprise Linux (RHEL, CentOS)
    - name: Fedora
    - name: Ubuntu
    - name: Debian
    - name: GenericLinux
  galaxy_tags:
    - "ansible"
    - "sandbox"
    - "development"
    - "ci"
    - "demo"

dependencies: []  # No role dependencies
```

**Key Fields:**
- **author**: Role creator
- **description**: What the role does (used for Galaxy search)
- **role_name**: Internal name for Galaxy
- **namespace**: Galaxy namespace (organization)
- **license**: License type (MIT, Apache 2.0, etc.)
- **min_ansible_version**: Minimum Ansible version required
- **platforms**: Operating systems the role supports
- **galaxy_tags**: Search tags for Ansible Galaxy
- **dependencies**: Other roles this role requires (empty here)

**Purpose of Metadata:**
- Published to Ansible Galaxy
- Helps other developers find and understand roles
- Specifies compatibility and requirements

---

### 6. `README.md`

**Purpose:** Documentation for the role

**Content:**
- Overview of the role's purpose
- Quick start instructions
- Variable documentation
- Example usage in playbooks
- Directory structure explanation

**Key Sections:**
- Overview — What the role does
- Prerequisites — Required software/versions
- Quick start — How to use the role
- Variables — Description of configurable variables
- Structure — Explanation of directories
- Contributing — How to contribute improvements

---

## Tasks Explanation

### Complete Task Execution Flow

```mermaid
graph TD
    A["Role Included<br/>in Playbook"]
    B["tasks/main.yml<br/>Executed"]
    C["include_tasks:<br/>git_clone.yml"]
    D["Task: Create<br/>Temp Directory"]
    E["Register:<br/>temp_dir_results"]
    F["Task: Clone<br/>Repository"]
    G["Register:<br/>git_clone_results"]
    H["Task: Find<br/>Files"]
    I["Register:<br/>find_results"]
    J["Task: Display<br/>Results"]
    K["Role<br/>Complete"]
    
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
    
    style A fill:#fff9c4
    style D fill:#c8e6c9
    style F fill:#b3e5fc
    style H fill:#f8bbd0
    style J fill:#d1c4e9
    style K fill:#ffccbc
```

### Task 1: Create Temporary Directory

**Module:** `ansible.builtin.tempfile`

**Parameters:**
```yaml
state: directory           # Create a directory (not a file)
suffix: _ansible_sandbox   # Add suffix to directory name
```

**Behavior:**
- Creates a unique temporary directory in `/tmp` or equivalent
- Directory name format: `/tmp/tmp<random>_ansible_sandbox`
- Returns path in `temp_dir_results.path`
- Automatically cleaned up after playbook execution

**Output Example:**
```
temp_dir_results: {
    "path": "/tmp/tmpabcd1234_ansible_sandbox",
    "changed": true
}
```

---

### Task 2: Clone GitHub Repository

**Module:** `ansible.builtin.git`

**Parameters:**
```yaml
repo: "{{ git_repo_url }}"        # URL of repository
dest: "{{ temp_dir_results.path }}" # Destination directory
version: "{{ git_repo_version }}"   # Branch or tag to checkout
environment:                       # Environment variables
  GIT_TERMINAL_PROMPT: "false"    # Don't prompt for input
  GIT_ASKPASS: /bin/true          # Suppress password prompts
```

**Behavior:**
- Clones Git repository to specified destination
- Checks out specified branch/tag
- Idempotent: Running twice with same parameters won't re-clone
- Returns clone results in `git_clone_results`
- Sets environment variables to prevent interactive prompts

**Output Example:**
```
git_clone_results: {
    "changed": true,
    "cloned": true,
    "head_branch": "main",
    "remote_url": "https://github.com/briankearney/ans_dev_sandbox_role"
}
```

---

### Task 3: Find Files in Repository

**Module:** `ansible.builtin.find`

**Parameters:**
```yaml
paths: "{{ temp_dir_results.path }}"  # Directory to search
recurse: true                          # Search subdirectories
```

**Behavior:**
- Recursively finds all files in directory
- Returns list of files with full paths
- Stores results in `find_results.files` list
- Each file is a dict with properties (path, size, modified time, etc.)

**Output Example:**
```
find_results: {
    "files": [
        {"path": "/tmp/tmpXXX/.git/config", "size": 123},
        {"path": "/tmp/tmpXXX/README.md", "size": 5234},
        ...
    ],
    "examined": 42,
    "matched": 40
}
```

---

### Task 4: Display Results

**Module:** `ansible.builtin.debug`

**Parameters:**
```yaml
msg: |                                    # Multi-line message
  Repository cloned successfully to: {{ temp_dir_results.path }}
  Total files found: {{ find_results.files | length }}
  File list:
  {{ find_results.files | map(attribute='path') | list | to_nice_yaml }}
```

**Explanation:**
- `{{ find_results.files | length }}` — Count files
- `| map(attribute='path')` — Extract path from each file dict
- `| list` — Convert to list
- `| to_nice_yaml` — Format as YAML

**Conditional Execution:**
```yaml
when: find_results.files is defined and find_results.files | length > 0
```
- Only display if files were found

---

## Variables and Vault

### Variable Hierarchy in this Role

```
                              Priority
                              (Higher = Overrides Lower)
┌─────────────────────────────────────────┐
│ 1. Playbook Variables (vars:)           │ Highest
│ 2. Inventory Variables                  │
│ 3. Command-line Variables (-e)          │
│ 4. Role Variables (vars/main.yml)       │
│ 5. Role Defaults (defaults/main.yml)    │ Lowest
└─────────────────────────────────────────┘
```

### Key Variables in this Role

| Variable | Location | Purpose | Default | Overridable |
|----------|----------|---------|---------|-------------|
| `git_repo_url` | defaults/main.yml | Repository URL | GitHub sandbox role | Yes |
| `git_repo_version` | defaults/main.yml | Branch/tag | `main` | Yes |
| `ans_dev_sandbox_role_some_username` | defaults/main.yml | Example username | `UserName` | Yes |
| `ans_dev_sandbox_role_some_password` | defaults/main.yml | Vault secret | (encrypted) | Yes |

### Vault-Protected Variables

The `ans_dev_sandbox_role_some_password` variable is encrypted using Ansible Vault:

**Encrypted Format:**
```yaml
ans_dev_sandbox_role_some_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  39623765303836663961306533383933386432353630653465663063643738636562646464626162
  3161646464666436303631666431373261643931346364660a333636633264613433353966626463
  [... more encrypted content ...]
```

**How to Use:**
```bash
# Run playbook with vault password
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --ask-vault-pass

# Or use vault password file
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --vault-password-file ./vault-pw.txt

# Decrypt and view
ansible-vault view defaults/main.yml
```

**Reference in Tasks:**
```yaml
# Use vault variable like any other variable
- name: Use vault password
  debug:
    msg: "Password is: {{ ans_dev_sandbox_role_some_password }}"
```

---

## Using the Role

### In a Playbook

```yaml
---
- name: Apply ans_dev_sandbox_role
  hosts: all
  roles:
    - role: ans_dev_sandbox_role
```

### With Role Variables

```yaml
---
- name: Apply role with custom variables
  hosts: all
  roles:
    - role: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/your-org/your-repo.git"
        git_repo_version: "develop"
```

### From Command Line

```bash
# Use default variables
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

# Override repository
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "git_repo_url=https://github.com/other-user/repo.git" \
  -e "git_repo_version=v1.0"
```

### Capture Role Results

```yaml
---
- name: Use role results
  hosts: all
  tasks:
    - name: Include role
      include_role:
        name: ans_dev_sandbox_role
      register: role_results
    
    - name: Use role output
      debug:
        msg: "Role created temp directory at: {{ role_results }}"
```

---

## Extending the Role

### Adding New Tasks

**Create new task file:** `tasks/new_functionality.yml`

```yaml
---
- name: New task in role
  debug:
    msg: "This is a new task"
```

**Include in main.yml:**

```yaml
---
- name: Include Clone Task
  ansible.builtin.include_tasks:
    file: git_clone.yml

- name: Include New Task
  ansible.builtin.include_tasks:
    file: new_functionality.yml
```

### Adding New Variables

**Add to defaults/main.yml:**

```yaml
# New feature setting
enable_feature_x: true
feature_x_config: "/etc/feature-x.conf"
```

**Use in tasks:**

```yaml
- name: Configure Feature X
  template:
    src: feature-x.j2
    dest: "{{ feature_x_config }}"
  when: enable_feature_x
```

### Creating Task Blocks

Group related tasks for better organization:

```yaml
- name: Database Setup Block
  block:
    - name: Create database
      postgresql_db:
        name: mydb
    
    - name: Create user
      postgresql_user:
        name: myuser
  rescue:
    - name: Rollback on error
      debug:
        msg: "Database setup failed, rolling back..."
```

---

## Role Execution Flow

### Complete Execution Diagram

```mermaid
sequenceDiagram
    participant Playbook as Playbook<br/>(sample_playbook.yml)
    participant Role as Role Handler
    participant Tasks as tasks/main.yml
    participant Git as tasks/git_clone.yml
    participant Tempfile as Tempfile Module
    participant Git_Mod as Git Module
    participant Find_Mod as Find Module
    participant Debug as Debug Module
    
    Playbook ->> Role: Include role
    Role ->> Tasks: Execute main.yml
    Tasks ->> Git: include_tasks git_clone.yml
    
    Git ->> Tempfile: Create temporary directory
    Tempfile -->> Git: Return temp_dir_results
    
    Git ->> Git_Mod: Clone repository
    Git_Mod -->> Git: Return git_clone_results
    
    Git ->> Find_Mod: Find all files
    Find_Mod -->> Git: Return find_results
    
    Git ->> Debug: Display results
    Debug -->> Git: Show output
    
    Git -->> Tasks: Complete
    Tasks -->> Role: Complete
    Role -->> Playbook: Complete
```

### Step-by-Step Execution

1. **Playbook loads roles section**
   - Finds `ans_dev_sandbox_role` in `./roles/`

2. **Role initialization**
   - Loads `defaults/main.yml` (sets variable defaults)
   - Loads `vars/main.yml` (role-internal variables)

3. **Execute tasks/main.yml**
   - Reads main.yml
   - Finds `include_tasks: git_clone.yml`

4. **Execute tasks/git_clone.yml**
   - Task 1: Create temp directory
   - Task 2: Clone repository
   - Task 3: Find files
   - Task 4: Display results

5. **Register results**
   - `temp_dir_results` available to playbook
   - `git_clone_results` available to playbook
   - `find_results` available to playbook

6. **Playbook post-tasks**
   - Use registered results
   - Clean up if needed

---

## Debugging Role Execution

### Enable Verbose Output

```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvvv
```

### List Role Tasks

```bash
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --list-tasks | grep ans_dev_sandbox_role
```

### Check Role Variables

```yaml
# In a task after role execution
- name: Display all role variables
  debug:
    var: hostvars[inventory_hostname]
    verbosity: 2
```

### Validate Role Syntax

```bash
# Check for YAML syntax errors
ansible-playbook playbooks/sample_playbook.yml --syntax-check

# Lint role files
ansible-lint .ansible/roles/ans_dev_sandbox_role/
```

---

## Next Steps

- **Explore Helper Scripts:** See [Helper Scripts Documentation](./Helper-Scripts)
- **Learn Advanced Topics:** Check [Advanced Topics](./Advanced-Topics)
- **Test the Role:** Read [Testing & Validation](./Testing-and-Validation)
- **Understand Architecture:** Review [Architecture Guide](./Architecture)

---

**Previous Page:** [Playbooks Documentation](./Playbooks)  
**Next Page:** [Helper Scripts](./Helper-Scripts)

*Last Updated: November 2024*
