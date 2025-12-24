# Helper Scripts and CLI Reference

> **Comprehensive Guide to Automation Tools and Utilities**

This guide documents the Python CLI (`sandbox.py`) and vault utility (`DECRYPT_VAULTED_ITEMS.py`) that automate environment setup, workflow orchestration, and vault management.

---

##  Table of Contents

1. [Overview](#overview)
2. [sandbox.py CLI](#sandboxpy-cli)
   - [activate Subcommand](#subcommand-activate)
   - [run Subcommand](#subcommand-run)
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

---

## DECRYPT_VAULTED_ITEMS.py

### Purpose

Utility for inspecting and decrypting Ansible vault-encrypted YAML variables with optional base64 decoding and syntax highlighting.

### Syntax

```bash
python3 DECRYPT_VAULTED_ITEMS.py --file FILE --vault-id ID [options]
```

### Options

| Flag | Short | Description | Required |
|------|-------|-------------|----------|
| `--file PATH` | `-f` | YAML file with vault content |  Yes |
| `--vault-id ID` | `-i` | Vault ID to decrypt |  Yes |
| `--decode` | `-d` | Base64 decode decrypted content | No |
| `--color` | `-c` | Syntax highlight output | No |

### Example Usage

#### Basic Decryption

```bash
python3 DECRYPT_VAULTED_ITEMS.py --file vars/secrets.yml --vault-id dev
```

#### With Base64 Decoding

```bash
python3 DECRYPT_VAULTED_ITEMS.py --file vars/secrets.yml --vault-id dev --decode
```

#### With Syntax Highlighting

```bash
python3 DECRYPT_VAULTED_ITEMS.py --file vars/secrets.yml --vault-id dev --color
```

#### All Options Combined

```bash
python3 DECRYPT_VAULTED_ITEMS.py \
  --file vars/secrets.yml \
  --vault-id prod \
  --decode \
  --color
```

---

## Common Workflows

### Workflow 1: Initial Setup

```bash
# 1. Clone repository
git clone https://github.com/briankearney/ans_dev_sandbox_playbook.git
cd ans_dev_sandbox_playbook

# 2. Activate environment
python sandbox.py activate
source .venv/bin/activate

# 3. Run full workflow
python sandbox.py run
```

### Workflow 2: Localhost-Only Development

```bash
# 1. Activate (if not already active)
python sandbox.py activate
source .venv/bin/activate

# 2. Run against localhost only
python sandbox.py run --skip-container --limit localhost
```

### Workflow 3: Container Testing

```bash
# 1. Activate environment
python sandbox.py activate
source .venv/bin/activate

# 2. Run with container on custom port
python sandbox.py run --container-host-port 3000

# 3. Verify container is running
podman ps | grep ansible_target

# 4. Connect manually if needed
ssh -i ssh_keys/ansible_target root@127.0.0.1 -p 3000
```

---

## Advanced Usage

### Custom Python Interpreter

```bash
# Force specific Python version
/usr/bin/python3.12 sandbox.py activate
```

### Parallel Container Testing

```bash
# Terminal 1: Container on port 2222
python sandbox.py run --container-name target1 --container-host-port 2222

# Terminal 2: Container on port 2223
python sandbox.py run --container-name target2 --container-host-port 2223
```

### Environment Variable Overrides

```bash
# Override vault password file
export ANSIBLE_VAULT_PASSWORD_FILE=/path/to/custom/vault-pw.txt
python sandbox.py run

# Override roles path
export ANSIBLE_ROLES_PATH=/custom/roles/path
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
```

---

## Troubleshooting

### Issue: Python Version Not Found

**Symptom:**
```
ERROR: No suitable Python version found (need 3.10-3.14)
```

**Solution:**
```bash
# Install compatible Python version
# macOS
brew install python@3.12

# Ubuntu/Debian
sudo apt install python3.12

# RHEL/Fedora
sudo dnf install python3.12
```

### Issue: Container Runtime Not Found

**Symptom:**
```
ERROR: Neither podman nor docker found
```

**Solution:**
```bash
# Install Podman (preferred)
# macOS
brew install podman
podman machine init
podman machine start

# Ubuntu/Debian
sudo apt install podman
```

### Issue: SSH Connection Refused

**Symptom:**
```
FAILED! => {"changed": false, "msg": "Failed to connect to the host via ssh: Connection refused"}
```

**Solutions:**
```bash
# 1. Verify container is running
podman ps | grep ansible_target

# 2. Check SSH port mapping
podman port ansible_target

# 3. Test SSH manually
ssh -i ssh_keys/ansible_target root@127.0.0.1 -p 2222 -v

# 4. Rebuild container
python sandbox.py run --container-runtime podman
```

---

## Related Documentation

- [Getting Started](./Getting-Started) — Initial setup guide
- [Architecture](./Architecture) — System design and workflows
- [Configuration](./Configuration) — Environment variables and settings
- [Testing & Validation](./Testing-and-Validation) — Testing strategies
- [FAQ & Troubleshooting](./FAQ-and-Troubleshooting) — Common issues

---

**Navigation:**
- **Previous:** [Configuration Guide](./Configuration)
- **Next:** [Testing & Validation](./Testing-and-Validation)
- **Home:** [Wiki Home](./Home)

**Last Updated:** December 23, 2025  
**Version:** 2.0  
**Maintainer:** Brian Kearney ([@briankearney](https://github.com/briankearney))
