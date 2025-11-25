# Architecture Guide - Ansible Development Sandbox Playbook

## Overview

This document provides a comprehensive architectural overview of the **ans_dev_sandbox_playbook** project, including system design, component relationships, workflows, and data flows.

---

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Component Overview](#component-overview)
3. [Execution Flow](#execution-flow)
4. [Project Structure](#project-structure)
5. [Data Flow Diagrams](#data-flow-diagrams)
6. [Host Configuration](#host-configuration)
7. [Directory Architecture](#directory-architecture)

---

## System Architecture

### High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "Developer Workstation"
        User[" Developer"]
        Scripts[" Helper Scripts<br/>(Bash/Python)"]
        AnsibleBin["️ Ansible Engine<br/>(ansible-playbook)"]
    end
    
    subgraph "Project Repository"
        Inventory[" Inventory<br/>(hosts/groups)"]
        Playbooks[" Playbooks<br/>(.yml files)"]
        Roles[" Roles<br/>(Galaxy/GitHub)"]
        Defaults[" Defaults<br/>(variables)"]
        EnvVars["⚙️ Environment<br/>Variables"]
    end
    
    subgraph "Execution Targets"
        Localhost["️ Localhost<br/>(local connection)"]
        Container[" SSH Container<br/>(Docker/Podman)"]
    end
    
    subgraph "Vault System"
        Vault[" Ansible Vault<br/>(encrypted secrets)"]
        VaultHelper[" DECRYPT_VAULTED<br/>_ITEMS.py"]
    end
    
    User -->|triggers| Scripts
    Scripts -->|configures| AnsibleBin
    User -->|triggers| AnsibleBin
    
    AnsibleBin -->|reads| Inventory
    AnsibleBin -->|reads| Playbooks
    AnsibleBin -->|reads| Roles
    AnsibleBin -->|reads| Defaults
    AnsibleBin -->|reads| EnvVars
    AnsibleBin -->|reads| Vault
    
    AnsibleBin -->|executes on| Localhost
    AnsibleBin -->|executes on| Container
    
    VaultHelper -->|decrypts| Vault
    User -->|uses| VaultHelper

    style User fill:#e1f5ff
    style Scripts fill:#fff3e0
    style AnsibleBin fill:#f3e5f5
    style Inventory fill:#e8f5e9
    style Playbooks fill:#fce4ec
    style Roles fill:#ede7f6
    style Defaults fill:#e0f2f1
    style Config fill:#fff8e1
    style Vault fill:#ffebee
    style VaultHelper fill:#ffccbc
    style Localhost fill:#c8e6c9
    style Container fill:#b3e5fc
```

---

## Component Overview

### 1. Ansible Engine
**Role:** Core orchestration and automation execution  
**Entry Point:** `ansible-playbook` command  
**Configuration:** Controlled by environment variables set in `ACTIVATE_SANDBOX_ENV.bash`

### 2. Playbooks
**Purpose:** Define plays (tasks executed on hosts)  
**Location:** `playbooks/` directory  
**Example:** `sample_playbook.yml` applies `ans_dev_sandbox_role` to all hosts

### 3. Inventory
**Purpose:** Define hosts and groups that Ansible manages  
**Location:** `inventory/main.yml`  
**Components:**
- `localhost` — Local machine (using `local` connection)
- `ansible_target` — SSH-accessible container target
- `local` group — Contains both hosts

### 4. Roles
**Purpose:** Reusable, modular collections of tasks and variables  
**Primary Role:** `ans_dev_sandbox_role` (fetched from GitHub)  
**Location:** `roles/` (managed by ansible-galaxy)

### 5. Variables & Defaults
**Purpose:** Store configuration data  
**Sources:**
- `defaults/main.yml` — Playbook defaults
- Role defaults and vars
- Inventory variables
- Command-line variables (`-e` flag)

### 6. Vault System
**Purpose:** Securely store encrypted secrets  
**File:** Vault-encrypted YAML files  
**Helper:** `DECRYPT_VAULTED_ITEMS.py` — Assists with decryption

### 7. Helper Scripts
**Purpose:** Automate setup and execution  
- `ACTIVATE_SANDBOX_ENV.bash` — Environment setup
- `RUN_PLAYBOOK.bash` — Automated runner
- `DECRYPT_VAULTED_ITEMS.py` — Vault helper

### 8. Container Infrastructure
**Purpose:** Provide isolated SSH-accessible test targets  
**Technology:** Docker/Podman  
**Image:** Built from `containerfile`  
**Components:**
- OpenSSH server
- Python 3
- Git
- Basic utilities

---

## Execution Flow

### Standard Playbook Execution Flow

```mermaid
sequenceDiagram
    actor User
    participant CLI as Command Line
    participant Ansible as Ansible Engine
    participant Inventory as Inventory Reader
    participant Playbook as Playbook Parser
    participant Role as Role Handler
    participant Target as Target Host
    participant Vault as Vault Handler
    
    User ->> CLI: ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
    
    CLI ->> Ansible: Initialize execution
    Ansible ->> Inventory: Load hosts & groups
    Inventory ->> Ansible: Return host list
    
    Ansible ->> Vault: Load vault password
    Vault ->> Ansible: Decrypt secrets
    
    Ansible ->> Playbook: Parse playbook
    Playbook ->> Ansible: Return plays
    
    loop For Each Play
        Ansible ->> Ansible: Resolve variables (defaults + vars + cli)
        
        loop For Each Host in Group
            Ansible ->> Role: Include role tasks
            Role ->> Target: Execute tasks
            Target ->> Role: Return results
            Role ->> Ansible: Aggregate results
            
            alt Task Success
                Ansible ->> Ansible: Log success
            else Task Failure
                Ansible ->> Ansible: Handle failure
            end
        end
    end
    
    Ansible ->> Ansible: Generate report
    Ansible ->> CLI: Return status code
    CLI ->> User: Display results
```

---

## Project Structure

### Directory Tree

```
ans_dev_sandbox_playbook/
│
├── 📁 .github/                      # GitHub Actions workflows
│   └── workflows/
│       ├── molecule.yml               # Molecule test matrix
│       └── unit-tests.yml             # Unit test matrix
│
├── 📄 Configuration Files
│   ├── containerfile                  # Docker/Podman image def
│   ├── requirements.txt               # Python dependencies
│   └── .gitignore                     # Git ignore rules
│
├── 📁 inventory/                    # Ansible inventory
│   ├── main.yml                       # Host and group definitions
│   └── README.md                      # Inventory documentation
│
├── 📁 playbooks/                    # Ansible playbooks
│   ├── sample_playbook.yml            # Main playbook
│   └── README.md                      # Playbook docs
│
├── 📁 roles/                        # Ansible roles
│   └── requirements.yml               # Galaxy role requirements
│
├── 📁 defaults/                     # Default variables
│   ├── main.yml                       # Variable definitions
│   └── README.md                      # Variables documentation
│
├── 📁 molecule/                     # Molecule testing scenarios
│   ├── default/                       # Full test with idempotence
│   ├── localhost-only/                # Localhost-only tests
│   └── with-linting/                  # Linting scenario
│
├── 📁 tests/                        # Unit tests
│   ├── test_activate_sandbox_env.bash
│   └── test_run_playbook.bash
│
├── 🔧 Helper Scripts
│   ├── ACTIVATE_SANDBOX_ENV.bash      # Environment activator
│   ├── RUN_PLAYBOOK.bash              # Playbook runner
│   └── DECRYPT_VAULTED_ITEMS.py       # Vault decryption tool
│
├──  .ansible/
│   └── roles/
│       └── ans_dev_sandbox_role/      # The actual role (GitHub-hosted)
│
├──  .github/
│   └── .copilot-instructions.md       # AI assistant guidelines
│
├──  Documentation
│   ├── README.md                      # Main project README
│   └── LICENSE                        # MIT License
│
└──  .git/                           # Git repository metadata
```

---

## Data Flow Diagrams

### Variable Resolution Priority

Ansible resolves variables in this priority order (higher = overrides lower):

```mermaid
graph TD
    A["1️⃣ Command-line Variables<br/>(-e 'var=value')"]
    B["2️⃣ Play Variables<br/>(vars: block)"]
    C["3️⃣ Host/Group Variables<br/>(inventory)"]
    D["4️⃣ Role Variables<br/>(vars/main.yml)"]
    E["5️⃣ Role Defaults<br/>(defaults/main.yml)"]
    F["6️⃣ Facts from Target<br/>(gathered at runtime)"]
    
    A --> |overrides| B
    B --> |overrides| C
    C --> |overrides| D
    D --> |overrides| E
    E --> |overrides| F
    
    style A fill:#e74c3c,color:#fff
    style B fill:#e67e22,color:#fff
    style C fill:#f39c12,color:#fff
    style D fill:#f1c40f,color:#000
    style E fill:#2ecc71,color:#fff
    style F fill:#3498db,color:#fff
```

### Task Execution Flow for a Single Task

```mermaid
graph TD
    A["Start: Load Task"]
    B{"Check<br/>conditions?"}
    C{"Check<br/>tags?"}
    D["Resolve variables<br/>in task"]
    E["Check handler<br/>conditions"]
    F["Execute module"]
    G{"Task<br/>success?"}
    H["Register results"]
    I["Notify handlers"]
    J["Run handlers<br/>if needed"]
    K["Continue to<br/>next task"]
    L["Handle failure<br/>or skip"]
    
    A --> B
    B -->|when: false| L
    B -->|when: true| C
    C -->|tag not included| L
    C -->|tag included| D
    D --> E
    E --> F
    F --> G
    G -->|success| H
    H --> I
    I --> J
    J --> K
    G -->|failure| L
    
    style A fill:#e8f5e9
    style F fill:#f3e5f5
    style H fill:#fff3e0
    style K fill:#e8f5e9
    style L fill:#ffebee
```

---

## Host Configuration

### Inventory Structure

```yaml
# Structure: Define hosts and organize them into groups
all:
  hosts:
    # Host 1: Local connection (no SSH)
    localhost:
      ansible_connection: local
      ansible_python_interpreter: auto_silent
    
    # Host 2: Remote SSH connection
    ansible_target:
      ansible_host: 127.0.0.1
      ansible_port: 2222
      ansible_user: root
      ansible_python_interpreter: auto_silent
  
  children:
    # Group: All local hosts
    local:
      hosts:
        localhost: {}
        ansible_target: {}
```

### Connection Types

| Host | Connection Type | Authentication | Use Case |
|------|-----------------|-----------------|----------|
| `localhost` | `local` | N/A (local execution) | Testing, local tasks |
| `ansible_target` | `ssh` | SSH key pair | Remote host simulation |

---

## Directory Architecture

### Configuration Directory (`/`)
- **Purpose:** Project root and configuration
- **Key Files:**
  - `ACTIVATE_SANDBOX_ENV.bash` — Environment configuration
  - `containerfile` — Container build recipe
  - `requirements.txt` — Python dependencies
  - `.gitignore` — Git exclusions

**Note:** This project does not use `ansible.cfg`. All configuration is done via environment variables.

### Inventory Directory (`/inventory`)
- **Purpose:** Define hosts and groups
- **Files:**
  - `main.yml` — Host and group definitions
  - `README.md` — Usage documentation

### Playbooks Directory (`/playbooks`)
- **Purpose:** Store playbook definitions
- **Files:**
  - `sample_playbook.yml` — Example playbook
  - Can be expanded with additional playbooks

### Roles Directory (`/roles`)
- **Purpose:** Store roles locally or reference remote roles
- **Files:**
  - `requirements.yml` — Ansible-galaxy requirements
  - Downloaded roles are stored here by `ansible-galaxy install`

### Defaults Directory (`/defaults`)
- **Purpose:** Store default variables
- **Files:**
  - `main.yml` — Variable definitions
  - Shared across playbooks

### Ansible Role Directory (`/.ansible/roles/ans_dev_sandbox_role`)
- **Purpose:** Contains the actual role being used
- **Structure:**
  - `tasks/` — Task definitions
  - `defaults/` — Role defaults
  - `vars/` — Role variables
  - `meta/` — Galaxy metadata

### Helper Scripts Directory (`/`)
- **Purpose:** Automation and utilities
- **Files:**
  - `ACTIVATE_SANDBOX_ENV.bash` — Environment setup
  - `RUN_PLAYBOOK.bash` — Execution automation
  - `DECRYPT_VAULTED_ITEMS.py` — Vault helper

---

## Workflow Diagrams

### Complete End-to-End Workflow

```mermaid
graph TD
    A["Developer:<br/>Clone Repository"]
    B["Run:<br/>ACTIVATE_SANDBOX_ENV.bash"]
    C["Install:<br/>ansible-galaxy install"]
    D["Prepare:<br/>SSH keys & containers"]
    E["Configure:<br/>Set variables"]
    F["Run:<br/>ansible-playbook"]
    G["Playbook:<br/>Execute plays"]
    H["Role:<br/>Execute tasks"]
    I["Target:<br/>Execute commands"]
    J["Gather:<br/>Results"]
    K["Report:<br/>Display output"]
    L["Verify:<br/>Check success"]
    M["Done:<br/>Cleanup"]
    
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
    K --> L
    L -->|success| M
    L -->|failure| K
    
    style A fill:#bbdefb
    style B fill:#fff9c4
    style C fill:#c8e6c9
    style F fill:#f8bbd0
    style G fill:#ffd54f
    style H fill:#b19cd9
    style I fill:#80deea
    style M fill:#ffccbc
```

### Role Integration in Playbook

```mermaid
graph TD
    A["Playbook Loaded:<br/>sample_playbook.yml"]
    B["Parse play:<br/>Apply role to hosts"]
    C["Resolve role location<br/>from roles/"]
    D["Load role defaults<br/>(defaults/main.yml)"]
    E["Load role vars<br/>(vars/main.yml)"]
    F["Load role tasks<br/>(tasks/main.yml)"]
    G["Execute tasks on<br/>each host"]
    H["Return results<br/>to playbook"]
    I["Cleanup"]
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    
    style A fill:#ffe082
    style D fill:#a5d6a7
    style E fill:#a5d6a7
    style F fill:#b39ddb
    style G fill:#80deea
    style H fill:#ffab91
```

---

## Security Architecture

### Vault Integration

```mermaid
graph LR
    A["Vault File<br/>(encrypted)"]
    B["Vault Password<br/>(./vault-pw.txt)"]
    C["Ansible Vault<br/>Decryption"]
    D["Decrypted Vars<br/>(in memory)"]
    E["Task Execution<br/>with secrets"]
    
    A --> C
    B --> C
    C --> D
    D --> E
    
    style A fill:#ffebee
    style B fill:#ffd54f
    style C fill:#e1bee7
    style D fill:#c8e6c9
    style E fill:#b3e5fc
```

---

## Performance Considerations

### Parallelization
- **Default forks:** 5 (number of simultaneous task executions)
- **Adjustable:** `ansible-playbook -f 10` for more parallelism

### Caching
- **Fact caching:** Can be enabled to speed up repeated runs
- **Control:** Set via environment variables (e.g., `ANSIBLE_CACHE_PLUGIN`, `ANSIBLE_CACHE_PLUGIN_CONNECTION`)

### Network Efficiency
- **Local connection:** Fastest (no SSH overhead)
- **SSH connection:** Some latency for remote hosts
- **Container connection:** Low latency (local SSH)

---

## Extending the Architecture

### Adding New Components

**To add a new host:**
```yaml
# Add to inventory/main.yml
all:
  hosts:
    new_host:
      ansible_host: hostname
      ansible_user: username
```

**To add a new playbook:**
```bash
# Create playbook in playbooks/
touch playbooks/new_playbook.yml
```

**To add a new role:**
```yaml
# Update roles/requirements.yml
- src: https://github.com/user/role-name
  scm: git
  name: role-name
  version: main
```

---

## Next Steps

- **Learn Configuration:** See [Configuration Guide](./Configuration)
- **Understand Execution:** Check [Playbooks Documentation](./Playbooks)
- **Master Roles:** Read [Ansible Role Reference](./Ansible-Role-Reference)
- **Advanced Topics:** Explore [Advanced Topics](./Advanced-Topics)

---

**Previous Page:** [Getting Started](./Getting-Started)  
**Next Page:** [Configuration Guide](./Configuration)

*Last Updated: November 2024*
