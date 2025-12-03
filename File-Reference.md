# File Reference Guide

## Overview

This guide provides a detailed reference for every file in the **ans_dev_sandbox_playbook** project, explaining their purpose, content, and usage.

---

## Table of Contents

1. [Project Root Files](#project-root-files)
2. [Inventory Directory](#inventory-directory)
3. [Playbooks Directory](#playbooks-directory)
4. [Roles Directory](#roles-directory)
5. [Defaults Directory](#defaults-directory)
6. [Molecule Directory](#molecule-directory)
7. [Tests Directory](#tests-directory)
8. [GitHub Directory](#github-directory)
9. [Helper Scripts](#helper-scripts)
10. [Hidden/Config Files](#hiddenconfig-files)

---

## Project Root Files

### Configuration Philosophy

**Important:** This project does **not** include an `ansible.cfg` file by design. All Ansible configuration is managed through environment variables set by `ACTIVATE_SANDBOX_ENV.bash`. See [Configuration Guide](./Configuration) for details.

---

### containerfile

**Purpose:** Container image definition for Docker/Podman SSH target

**Location:** `ans_dev_sandbox_playbook/containerfile`

**Type:** Container build recipe (Dockerfile syntax)

**Key Sections:**
```dockerfile
FROM fedora:latest                 # Base image
RUN dnf install -y ...             # Install packages
EXPOSE 22                           # Publish port
HEALTHCHECK ...                    # Health check
CMD ["/usr/sbin/sshd", "-dD"]      # Container entry point
```

**Installed Packages:**
- openssh-server
- openssh-clients
- python3
- git
- procps

**Usage:**
- Provides containerized SSH target for testing
- Used by `RUN_PLAYBOOK.bash`
- Automatically built by Docker/Podman

**When to modify:**
- Adding tools needed in target environment
- Customizing image configuration
- Installing additional packages

**Related:** [Advanced Topics - Container Targets](./Advanced-Topics#docker-and-podman-targets)

---

### .gitignore

**Purpose:** Specifies which files Git should ignore

**Location:** `ans_dev_sandbox_playbook/.gitignore`

**Type:** Git configuration (pattern list)

**Typical Contents:**
```
.venv/                    # Virtual environment
*.pyc                     # Python compiled files
__pycache__/              # Python cache
.ansible.log              # Ansible log
vault-pw.txt              # Vault password (MUST be ignored!)
ssh_keys/                 # SSH keys (MUST be ignored!)
```

**Critical Files to Ignore:**
- Vault passwords
- SSH keys
- Temporary logs
- Virtual environments

**Usage:**
- Automatically used by Git
- Prevents accidental commit of sensitive data

**When to modify:**
- Adding new file types to ignore
- Excluding additional directories

---

### LICENSE

**Purpose:** Legal licensing information

**Location:** `ans_dev_sandbox_playbook/LICENSE`

**Type:** Legal document

**License:** MIT

**Content:** Full MIT license text

**Usage:**
- Specifies terms of use
- Required for open-source projects
- Typically included in distributions

---

### README.md

**Purpose:** Project overview and quick start guide

**Location:** `ans_dev_sandbox_playbook/README.md`

**Type:** Markdown documentation

**Key Sections:**
- Project description
- Quick start
- Prerequisites
- File descriptions

**Usage:**
- GitHub displays on repository main page
- First resource for new users
- Quick reference

**When to modify:**
- Updating project information
- Changing quick start instructions
- Adding new features

---

## Inventory Directory

### inventory/main.yml

**Purpose:** Define hosts and groups that Ansible manages

**Location:** `ans_dev_sandbox_playbook/inventory/main.yml`

**Type:** Ansible inventory (YAML)

**Structure:**
```yaml
all:                                    # Root group
  hosts:
    localhost:                          # Host 1
      ansible_connection: local
      ansible_python_interpreter: auto_silent
    
    ansible_target:                     # Host 2
      ansible_host: 127.0.0.1
      ansible_port: 2222
      ansible_python_interpreter: auto_silent
      ansible_user: root
  
  children:
    local:                              # Group
      hosts:
        localhost: {}
        ansible_target: {}
```

**Key Variables:**
- `ansible_connection` — How to connect (local, ssh)
- `ansible_host` — IP or hostname
- `ansible_port` — SSH port
- `ansible_user` — SSH username
- `ansible_python_interpreter` — Python path on target

**Usage:**
- Specifies which hosts Ansible manages
- Used by all playbooks in project
- Referenced with `-i` flag

**When to modify:**
- Adding new hosts
- Changing connection details
- Modifying host groups

**Related:** [Configuration - Inventory Structure](./Configuration#inventory-structure)

---

### inventory/README.md

**Purpose:** Documentation for the inventory directory

**Location:** `ans_dev_sandbox_playbook/inventory/README.md`

**Type:** Markdown documentation

**Content:** Explanation of inventory structure and usage

**Usage:**
- Quick reference for inventory files
- Documentation within project

---

## Playbooks Directory

### playbooks/sample_playbook.yml

**Purpose:** Main demonstration playbook that applies the role

**Location:** `ans_dev_sandbox_playbook/playbooks/sample_playbook.yml`

**Type:** Ansible playbook (YAML)

**Structure:**
```yaml
---
- name: Apply ans_dev_sandbox_role to localhost
  hosts: all
  gather_facts: false
  
  vars:
    sample_message: "Hello from sample playbook"
  
  roles:
    - role: ans_dev_sandbox_role
  
  post_tasks:
    # Cleanup task
```

**Key Elements:**
- **Play name** — Descriptive title
- **Hosts** — Target hosts (all = all groups)
- **Gather facts** — false for speed
- **Variables** — Play-level variables
- **Roles** — Include the role
- **Post-tasks** — Cleanup tasks

**Execution Flow:**
1. Load play definition
2. Resolve target hosts
3. Apply variables
4. Execute role tasks
5. Run post-tasks
6. Complete

**Usage:**
- Run with: `ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml`
- Demonstrates best practices
- Starting point for customization

**When to modify:**
- Changing target hosts
- Adding/removing roles
- Adjusting variables

**Related:** [Playbooks Documentation](./Playbooks)

---

### playbooks/README.md

**Purpose:** Documentation for playbooks directory

**Location:** `ans_dev_sandbox_playbook/playbooks/README.md`

**Type:** Markdown documentation

**Content:**
- Explanation of each playbook
- How to run playbooks
- How to create new playbooks

**Usage:**
- Quick reference for playbooks
- Documentation within project

---

## Roles Directory

### roles/requirements.yml

**Purpose:** Specify role dependencies for ansible-galaxy

**Location:** `ans_dev_sandbox_playbook/roles/requirements.yml`

**Type:** Ansible Galaxy requirements (YAML)

**Structure:**
```yaml
---
- src: https://github.com/briankearney/ans_dev_sandbox_role
  scm: git                             # Source control: git
  name: ans_dev_sandbox_role           # Local name
  version: main                        # Branch/tag to use
```

**Key Fields:**
- `src` — Where to find the role (GitHub URL)
- `scm` — Source control type (git)
- `name` — Local name in roles/
- `version` — Git branch or tag

**Installation Command:**
```bash
ansible-galaxy install -r roles/requirements.yml --roles-path ./roles
```

**Result:** Downloads role to `roles/ans_dev_sandbox_role/`

**Usage:**
- Specifies external role dependencies
- Allows reproducible role installation
- Version control for dependencies

**When to modify:**
- Adding new roles
- Changing role versions
- Updating role sources

**Related:** [Ansible Role Reference](./Ansible-Role-Reference), [Getting Started](./Getting-Started#step-3-install-role-dependencies)

---

## Defaults Directory

### defaults/main.yml

**Purpose:** Define default variables for playbook

**Location:** `ans_dev_sandbox_playbook/defaults/main.yml`

**Type:** Ansible variables (YAML)

**Content:**
```yaml
---
# Sample plain text variable
sample_message: "Hello from sample playbook"
```

**Key Points:**
- Variables defined here can be overridden
- Used by playbooks and roles
- Lowest priority in variable hierarchy
- Can be extended with more variables

**Usage:**
- Set playbook-wide defaults
- Can be overridden via `-e` flag
- Accessible in all tasks

**When to modify:**
- Changing default message
- Adding new variables
- Adjusting default behavior

**Related:** [Configuration - Variables and Defaults](./Configuration#variables-and-defaults)

---

### defaults/README.md

**Purpose:** Documentation for defaults directory

**Location:** `ans_dev_sandbox_playbook/defaults/README.md`

**Type:** Markdown documentation

**Content:** Explanation of default variables

**Usage:** Quick reference for defaults

---

## Molecule Directory

### Overview

**Purpose:** Automated testing infrastructure using Molecule

**Location:** `ans_dev_sandbox_playbook/molecule/`

**Type:** Testing framework configuration

### molecule/README.md

**Purpose:** Comprehensive Molecule testing documentation

**Content:**
- Overview of testing scenarios
- Prerequisites and setup
- Usage instructions for each scenario
- Step-by-step testing guide

### Scenarios

#### molecule/default/
**Purpose:** Full test sequence with idempotence checking

**Files:**
- `molecule.yml` — Scenario configuration
- `converge.yml` — Playbook execution
- `verify.yml` — Post-execution validation
- `prepare.yml` — Pre-execution setup
- `cleanup.yml` — Post-test cleanup

**Usage:**
```bash
molecule test -s default
```

#### molecule/localhost-only/
**Purpose:** Test localhost connection configuration

**Usage:**
```bash
molecule test -s localhost-only
```

#### molecule/with-linting/
**Purpose:** Linting scenario (linting now run externally for Molecule ≥25)

**Usage:**
```bash
molecule test -s with-linting
yamllint .
ansible-lint playbooks/ molecule/
```

**Related:** [Testing and Validation](./Testing-and-Validation#molecule-testing)

---

## Tests Directory

### Overview

**Purpose:** Unit tests for helper scripts

**Location:** `ans_dev_sandbox_playbook/tests/`

**Type:** Bash unit test scripts

### tests/test_activate_sandbox_env.bash

**Purpose:** Unit tests for `ACTIVATE_SANDBOX_ENV.bash`

**Tests:**
- Python version selection (newest < 3.14)
- Directory resolution
- Virtual environment creation
- Environment variable configuration

**Usage:**
```bash
bash tests/test_activate_sandbox_env.bash
```

### tests/test_run_playbook.bash

**Purpose:** Unit tests for `RUN_PLAYBOOK.bash`

**Tests:**
- Playbook execution workflow
- Container management
- SSH key generation
- Error handling

**Usage:**
```bash
bash tests/test_run_playbook.bash
```

### tests/README.md

**Purpose:** Testing documentation and usage guide

---

## GitHub Directory

### Overview

**Purpose:** GitHub-specific configuration and CI/CD workflows

**Location:** `ans_dev_sandbox_playbook/.github/`

**Type:** GitHub Actions workflows and configuration

### .github/workflows/molecule.yml

**Purpose:** Automated Molecule testing across Python versions

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop`
- Manual workflow dispatch

**Matrix:**
- Python versions: 3.10, 3.11, 3.12, 3.13, 3.14
- Scenarios: default, localhost-only, with-linting

**Steps:**
1. Checkout code
2. Set up Python
3. Install dependencies from requirements.txt
4. Create vault password file
5. Run Molecule tests

**Usage:** Runs automatically on push/PR

### .github/workflows/unit-tests.yml

**Purpose:** Automated unit testing for helper scripts

**Jobs:**
1. **bash-tests** — Tests for Bash scripts
2. **python-tests** — Tests for Python utilities (DECRYPT_VAULTED_ITEMS.py)

**Matrix:**
- Python versions: 3.10, 3.11, 3.12, 3.13, 3.14

**Steps:**
- Run `test_activate_sandbox_env.bash`
- Run `test_run_playbook.bash`
- Run Python unit tests with unittest

**Usage:** Runs automatically on push/PR

### .github/.copilot-instructions.md

**Purpose:** Development guidelines for GitHub Copilot

**Content:** Project-specific coding standards and conventions

**Related:** [Architecture - CI/CD](./Architecture#continuous-integration)

---

## Helper Scripts

### ACTIVATE_SANDBOX_ENV.bash

**Purpose:** Set up development environment for running Ansible

**Location:** `ans_dev_sandbox_playbook/ACTIVATE_SANDBOX_ENV.bash`

**Type:** Bash shell script

**Key Functions:**
1. Deactivates existing virtual environments
2. Locates script directory
3. Exports Ansible environment variables
4. Activates or creates Python virtual environment
5. Finds suitable Python version

**Environment Variables Set:**
```bash
ANSIBLE_LOG_PATH=./ansible.log
ANSIBLE_ROLES_PATH=roles
ANSIBLE_VAULT_PASSWORD_FILE=./vault-pw.txt
# ... and more
```

**Usage:**
```bash
source ACTIVATE_SANDBOX_ENV.bash
```

**Must use `source`**, not `./`, to apply changes to current shell

**When to use:**
- Every time you open a new terminal
- Before running playbooks
- To activate virtual environment

**Related:** [Helper Scripts - ACTIVATE_SANDBOX_ENV.bash](./Helper-Scripts#activate_sandbox_envbash)

---

### RUN_PLAYBOOK.bash

**Purpose:** Automate complete setup and playbook execution

**Location:** `ans_dev_sandbox_playbook/RUN_PLAYBOOK.bash`

**Type:** Bash shell script

**Key Functions:**
1. Detects tools (Ansible, Docker/Podman)
2. Sets up SSH keys
3. Builds and runs container
4. Installs Vault password file
5. Installs roles from requirements
6. Installs required collections
7. Executes playbook

**Execution Flow:**
```
Detect tools → SSH setup → Container setup → 
Vault setup → Role install → Collection install → 
Playbook execution → Cleanup
```

**Usage:**
```bash
chmod +x RUN_PLAYBOOK.bash
./RUN_PLAYBOOK.bash
```

**When to use:**
- First time setup
- Complete automation from scratch
- Testing with container target

**Output:** Playbook execution results

**Related:** [Helper Scripts - RUN_PLAYBOOK.bash](./Helper-Scripts#run_playbookbash)

---

### DECRYPT_VAULTED_ITEMS.py

**Purpose:** Decrypt and manage Ansible Vault-encrypted variables

**Location:** `ans_dev_sandbox_playbook/DECRYPT_VAULTED_ITEMS.py`

**Type:** Python 3 script

**Key Functions:**
- Decrypt vault files
- Display encrypted content
- Edit encrypted files
- Manage vault passwords

**Usage:**
```bash
chmod +x DECRYPT_VAULTED_ITEMS.py
./DECRYPT_VAULTED_ITEMS.py --help
./DECRYPT_VAULTED_ITEMS.py --vault-file defaults/main.yml
```

**When to use:**
- Viewing encrypted variables
- Managing vault passwords
- Auditing encrypted content

**Related:** [Advanced Topics - Ansible Vault Management](./Advanced-Topics#ansible-vault-management)

---

## Hidden/Config Files

### .github/.copilot-instructions.md

**Purpose:** AI assistant guidelines for development

**Location:** `ans_dev_sandbox_playbook/.github/.copilot-instructions.md`

**Type:** Markdown configuration

**Content:**
- Ansible conventions and best practices
- Code style guidelines
- Secret management patterns
- Linting tools

**Usage:**
- Used by GitHub Copilot for code suggestions
- Reference for developers
- Style guide

**Key Sections:**
- General instructions
- Secret management
- Style guidelines
- Linting recommendations

**When to modify:**
- Updating project conventions
- Adding new guidelines
- Changing coding standards

---

### .git/

**Purpose:** Git repository metadata

**Location:** `ans_dev_sandbox_playbook/.git/`

**Type:** Git repository directory

**Content:**
- Version control history
- Commits
- Branches
- Remote information

**Usage:**
- Automatically managed by Git
- Stores project history
- Enables version control

**When to modify:**
- Generally: Don't modify directly
- Use Git commands instead

---

### .venv/

**Purpose:** Python virtual environment directory

**Location:** `ans_dev_sandbox_playbook/.venv/`

**Type:** Python environment directory

**Content:**
- Python executable
- Installed packages
- Environment configuration

**Created by:**
```bash
python3 -m venv .venv
```

**Usage:**
- Activated by `ACTIVATE_SANDBOX_ENV.bash`
- Isolates Python environment
- Prevents package conflicts

**When to use:**
- Already created by setup script
- Automatically activated

---

## Directory Structure Reference

```
ans_dev_sandbox_playbook/
│
├──  Configuration & Documentation
│   ├── README.md                      # Project README
│   ├── LICENSE                        # MIT License
│   ├── requirements.txt               # Python dependencies
│   ├── containerfile                  # Container definition
│   └── .gitignore                     # Git ignore rules
│
├──  .github/                       # GitHub Actions & config
│   ├── workflows/
│   │   ├── molecule.yml               # Molecule test workflow
│   │   └── unit-tests.yml             # Unit test workflow
│   └── .copilot-instructions.md       # Dev guidelines
│
├──  inventory/
│   ├── main.yml                       # Inventory definition
│   └── README.md                      # Inventory docs
│
├──  playbooks/
│   ├── sample_playbook.yml            # Main playbook
│   └── README.md                      # Playbooks docs
│
├──  roles/
│   └── requirements.yml               # Role dependencies
│
├──  defaults/
│   ├── main.yml                       # Default variables
│   └── README.md                      # Defaults docs
│
├──  molecule/                      # Molecule testing scenarios
│   ├── default/                       # Full test with idempotence
│   ├── localhost-only/                # Localhost tests
│   └── with-linting/                  # Linting scenario
│
├──  tests/                         # Unit tests
│   ├── test_activate_sandbox_env.bash
│   └── test_run_playbook.bash
│
├──  Helper Scripts
│   ├── ACTIVATE_SANDBOX_ENV.bash      # Environment setup
│   ├── RUN_PLAYBOOK.bash              # Automated runner
│   ├── DECRYPT_VAULTED_ITEMS.py       # Vault helper
│   └── test_DECRYPT_VAULTED_ITEMS.py  # Python unit tests
│
├──  .ansible/                      # Runtime (not in repo)
│   └── roles/
│       └── ans_dev_sandbox_role/      # The actual role
│
└──  .git/                          # Git metadata

Note: No ansible.cfg file — all configuration via environment variables
```

---

## File Size and Performance Considerations

| File | Size | Impact |
|------|------|--------|
| requirements.txt | ~300B | Minimal |
| containerfile | ~1KB | Minimal |
| inventory/main.yml | ~600B | Minimal |
| sample_playbook.yml | ~500B | Minimal |
| defaults/main.yml | ~100B | Minimal |
| roles/requirements.yml | ~300B | Minimal |
| .venv/ | ~100MB+ | Large (virtual env) |
| .git/ | ~1MB+ | Depends on history |

---

## File Modification Checklist

Before committing changes:

| File | Check |
|------|-------|
| Playbooks | [ ] Syntax valid [ ] Tested [ ] No secrets |
| Inventory | [ ] Valid YAML [ ] IPs correct [ ] Comments clear |
| Variables | [ ] Valid YAML [ ] Documented [ ] No hardcoded secrets |
| containerfile | [ ] Builds [ ] SSH works [ ] Minimal layers |
| Scripts | [ ] Executable [ ] Tested [ ] Comments added |
| Vault files | [ ] Encrypted [ ] Not in .gitignore [ ] Properly formatted |
| Molecule scenarios | [ ] All tests pass [ ] Idempotence verified |

---

## Backup and Recovery

### Important Files to Backup

```bash
# Backup script
tar czf backup_$(date +%Y%m%d).tar.gz \
  requirements.txt \
  defaults/main.yml \
  inventory/main.yml \
  playbooks/ \
  roles/requirements.yml \
  molecule/ \
  tests/ \
  *.bash \
  *.py
```

### Do Not Backup

- `.venv/` — Recreate with `ACTIVATE_SANDBOX_ENV.bash`
- `.git/` — Already version controlled
- `ansible.log` — Temporary log file
- SSH keys — Store separately in vault
- Vault password — Store in secure location

---

## Next Steps

- **Explore Architecture:** See [Architecture Guide](./Architecture)
- **Review Configuration:** Check [Configuration Guide](./Configuration)
- **Reference Scripts:** Read [Helper Scripts](./Helper-Scripts)

---

**Previous Page:** [FAQ & Troubleshooting](./FAQ-and-Troubleshooting)

*Last Updated: November 2024*
