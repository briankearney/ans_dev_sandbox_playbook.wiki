# Helper Scripts and CLI Reference

> **Comprehensive Guide to Automation Tools and Utilities**

This guide documents the Python CLI (`sandbox.py`) and vault utility (`DECRYPT_VAULTED_ITEMS.py`) that automate environment setup, workflow orchestration, and vault management.

---

##  Table of Contents

1. [Overview](#overview)
2. [sandbox.py CLI](#sandboxpy-cli)
3. [DECRYPT_VAULTED_ITEMS.py](#decrypt_vaulted_itemspy)
4. [Common Workflows](#common-workflows)
5. [Advanced Usage](#advanced-usage)
6. [Troubleshooting](#troubleshooting)

---

## Overview

### Design Philosophy

This project uses **environment-based configuration** instead of `ansible.cfg` for enterprise compliance:
-  Configuration via environment variables in `.env`
-  Session-scoped, auditable, isolated
-  No persistent configuration files
-  Explicit blocking of `ansible.cfg` in `.gitignore`

### Helper Tools Architecture

```mermaid
graph TB
    Dev[ Developer] -->|1. Setup| Activate[ sandbox.py activate]
    Dev -->|2. Execute| Run[ sandbox.py run]
    Dev -->|3. Inspect| Vault[ DECRYPT_VAULTED_ITEMS.py]
    
    Activate -->|creates| Venv[ .venv/]
    Activate -->|writes| Env[ .env]
    Activate -->|installs| Deps[ requirements.txt]
    
    Run -->|generates| Keys[ ssh_keys/]
    Run -->|builds| Container[ ansible_target]
    Run -->|runs| Playbook[ ansible-playbook]
    
    Vault -->|reads| VaultFile[ Encrypted vars]
    Vault -->|uses| VaultPW[ vault-pw.txt]
    Vault -->|outputs| Decrypted[ Plaintext]
    
    style Dev fill:#e1f5ff
    style Activate fill:#fff3e0
    style Run fill:#f3e5f5
    style Vault fill:#ffccbc
```

---

## sandbox.py CLI

### Command Structure

```bash
python sandbox.py <subcommand> [options]
```

**Subcommands:**
- `activate` — Environment preparation
- `run` — Workflow orchestration

### Python Version Requirements

- **Minimum:** Python 3.10.0
- **Maximum:** Python 3.14.x
- **Auto-selection:** CLI finds and uses the highest compatible version

---

## Subcommand: activate

### Purpose

Prepares the development environment by creating a virtual environment, installing dependencies, and writing environment configuration.

### Syntax

```bash
python sandbox.py activate [-v] [--log-file PATH]
```

### Options

| Flag | Description | Default |
|------|-------------|---------|
| `-v` | Increase verbosity (repeat for more) | WARNING level |
| `--log-file PATH` | Write logs to file | None (stderr only) |

### What It Does

```mermaid
sequenceDiagram
    participant User
    participant CLI as sandbox.py activate
    participant PySelect as Python Selector
    participant Venv as Virtual Environment
    participant Pip as pip install
    participant Env as .env Writer
    
    User->>CLI: python sandbox.py activate
    CLI->>PySelect: Find Python 3.10-3.14
    PySelect-->>CLI: /usr/bin/python3.12
    
    CLI->>Venv: Create .venv/
    Venv-->>CLI: Virtual environment ready
    
    CLI->>Pip: Install requirements.txt
    Pip->>Pip: Install ansible-dev-tools
    Pip->>Pip: Remove pytest-ansible (conflict)
    Pip-->>CLI: Dependencies installed
    
    CLI->>Env: Write ANSIBLE_* variables
    Env-->>User: Environment configured ✓
    
    Note over User: Run: source .venv/bin/activate
```

### Environment Variables Written

```bash
# Generated in .env by activate command
ANSIBLE_ROLES_PATH=roles
ANSIBLE_FILTER_PLUGINS=plugins
ANSIBLE_LIBRARY=library
ANSIBLE_VAULT_PASSWORD_FILE=/path/to/playbook/vault-pw.txt
ANSIBLE_CALLBACKS_ENABLED=profile_tasks
ANSIBLE_LOAD_CALLBACK_PLUGINS=true
ANSIBLE_LOG_PATH=./ansible.log
ANSIBLE_DISPLAY_ARGS_TO_STDOUT=false
ANSIBLE_CALLBACK_RESULT_FORMAT=yaml
PLAYBOOK_PATH=/path/to/playbook
```

### Python Selection Algorithm

```mermaid
flowchart TD
    Start([ Start Search]) --> Search[ Search Locations]
    
    Search --> Loc1[sys.executable*]
    Search --> Loc2[~/.local/share/uv/python]
    Search --> Loc3[/usr/bin/python3*]
    Search --> Loc4[/usr/local/bin/python3*]
    Search --> Loc5[/opt/*/bin/python3*]
    Search --> Loc6[which python3]
    
    Loc1 & Loc2 & Loc3 & Loc4 & Loc5 & Loc6 --> Filter{ Filter}
    
    Filter -->|< 3.10| Reject[]
    Filter -->|>= 3.15| Reject
    Filter -->|3.10-3.14| Accept[ Valid]
    
    Accept --> Compare{ Best?}
    Compare -->|Higher| Update[ Update Best]
    Compare -->|Lower| Skip[]
    
    Update --> More{ More?}
    Skip --> More
    Reject --> More
    
    More -->|Yes| Filter
    More -->|No| Select([ Selected])
    
    style Start fill:#e8f5e9
    style Accept fill:#c8e6c9
    style Reject fill:#ffebee
    style Select fill:#fff3e0
```

### Example Usage

```bash
# Standard activation
python sandbox.py activate

# Verbose output
python sandbox.py activate -vvv

# With log file
python sandbox.py activate --log-file setup.log

# After activation, enable the virtual environment
source .venv/bin/activate
```

### Postconditions

After successful activation:
-  `.venv/` directory created with virtual environment
-  All Python dependencies installed
-  `.env` file written with Ansible configuration
-  `pytest-ansible` removed (prevents conflicts with `pytest-testinfra`)
-  Ready to run `python sandbox.py run`

---

## Subcommand: run

### Purpose

Orchestrates the complete test workflow: generates SSH keys, builds/starts container, installs dependencies, and executes the playbook.

### Syntax

```bash
python sandbox.py run [options]
```

### Options

| Flag | Description | Default |
|------|-------------|---------|
| `-v` | Increase verbosity | WARNING |
| `--log-file PATH` | Write logs to file | None |
| `--container-runtime {podman,docker}` | Container runtime | `podman` |
| `--container-name NAME` | Container name | `ansible_target` |
| `--container-host-port PORT` | SSH port on host | `2222` |
| `--skip-container` | Skip container setup | False |
| `--limit HOSTS` | Limit playbook to hosts | `all` |

### Workflow Sequence

```mermaid
sequenceDiagram
    actor User
    participant Run as sandbox.py run
    participant Keys as SSH Key Gen
    participant Runtime as Podman/Docker
    participant Galaxy as ansible-galaxy
    participant Ansible as ansible-playbook
    participant Cleanup as Exit Handler
    
    User->>Run: python sandbox.py run
    
    Run->>Run: Load .env configuration
    Run->>Run: Apply CLI overrides (if any)
    
    Run->>Keys: Generate ssh_keys/ansible_target{,.pub}
    Keys-->>Run: ed25519 key pair created
    
    Run->>Runtime: Build image from containerfile
    Runtime-->>Run: ansible_target:latest
    
    Run->>Runtime: Start container (port 2222)
    Runtime-->>Run: Container ID + running
    
    Run->>Galaxy: Install ansible.posix
    Run->>Galaxy: Install community.general
    Galaxy-->>Run: Collections ready
    
    Run->>Run: Check roles/ directory
    alt roles/ empty && ../ans_dev_sandbox_role/ exists
        Run->>Run: Symlink ../ans_dev_sandbox_role/
    else
        Run->>Galaxy: ansible-galaxy install -r roles/requirements.yml
    end
    
    Run->>Ansible: ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
    Ansible-->>Run: Exit code
    
    Run->>Cleanup: Register trap handler
    Cleanup->>Runtime: Stop container
    Runtime-->>User: Workflow complete
```

### Container Lifecycle Management

```bash
# Container is started with these properties:
# - Name: ansible_target (or custom via --container-name)
# - Port: 2222:22 (or custom via --container-host-port)
# - Mount: ssh_keys/ as /root/.ssh/ (read-only)
# - Removal: Automatic on stop (--rm flag)

# On exit (success or failure):
# - Trap handler calls: podman stop <container_name>
# - Container auto-removes due to --rm flag
```

### SELinux Handling

```python
# Podman on SELinux systems
if container_runtime == "podman":
    mount_label = ":ro,Z"  # Z = private unshared label
else:
    mount_label = ":ro"    # Docker doesn't need SELinux labels
```

### Example Usage

```bash
# Standard full workflow
python sandbox.py run

# Localhost only (skip container)
python sandbox.py run --skip-container --limit localhost

# Use Docker instead of Podman
python sandbox.py run --container-runtime docker

# Custom SSH port
python sandbox.py run --container-host-port 2223

# Verbose debug output
python sandbox.py run -vvv

# Combined options
python sandbox.py run --container-runtime docker --container-host-port 3000 -vv
```

### CLI Override Warnings

When CLI flags override `.env` values, warnings are emitted:

```
WARNING: CLI override for container_runtime: docker (was: podman from .env)
WARNING: CLI override for container_host_port: 3000 (was: 2222 from .env)
```

This ensures explicit tracking of configuration changes.

---
