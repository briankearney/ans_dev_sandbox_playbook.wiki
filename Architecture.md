# Architecture Guide - Ansible Development Sandbox Playbook

> **Comprehensive System Design, Workflows, and Component Relationships**

This document provides an in-depth architectural overview of **ans_dev_sandbox_playbook**, including system design patterns, execution flows, data pipelines, and integration points.

---

##  Table of Contents

1. [System Architecture](#system-architecture)
2. [Component Overview](#component-overview)
3. [Execution Flow](#execution-flow)
4. [Container Architecture](#container-architecture)
5. [Python CLI Architecture](#python-cli-architecture)
6. [Data Flow Diagrams](#data-flow-diagrams)
7. [Security Architecture](#security-architecture)
8. [Testing Architecture](#testing-architecture)
9. [Directory Structure](#directory-structure)

---

## System Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Developer Workstation"
        Dev[ Developer]
        CLI[ sandbox.py CLI]
        Ansible[ Ansible Engine]
        Venv[ Virtual Environment]
    end
    
    subgraph "Project Repository"
        Inventory[ Inventory]
        Playbooks[ Playbooks]
        Roles[ Roles]
        Defaults[ Defaults]
        EnvVars[ .env Config]
        Tests[ Tests]
    end
    
    subgraph "Execution Targets"
        Localhost[ Localhost<br/>connection: local]
        Container[ ansible_target<br/>SSH:2222]
    end
    
    subgraph "External Resources"
        GitHub[ GitHub Role<br/>ans_dev_sandbox_role]
        Galaxy[ Ansible Galaxy<br/>Collections]
    end
    
    subgraph "Security Layer"
        Vault[ Ansible Vault]
        VaultPW[ vault-pw.txt]
        SSHKeys[ SSH Keys]
    end
    
    Dev -->|activate| CLI
    CLI -->|creates| Venv
    CLI -->|writes| EnvVars
    Dev -->|run| CLI
    CLI -->|orchestrates| Ansible
    
    Ansible -->|reads| Inventory
    Ansible -->|reads| Playbooks
    Ansible -->|reads| Roles
    Ansible -->|reads| Defaults
    Ansible -->|uses| EnvVars
    Ansible -->|decrypts| Vault
    Vault -->|requires| VaultPW
    
    Ansible -->|executes on| Localhost
    Ansible -->|SSH via| Container
    Container -->|auth| SSHKeys
    
    CLI -->|installs from| GitHub
    CLI -->|installs from| Galaxy
    
    Tests -->|validates| CLI
    Tests -->|validates| Playbooks

    style Dev fill:#e1f5ff
    style CLI fill:#fff3e0
    style Ansible fill:#f3e5f5
    style Localhost fill:#c8e6c9
    style Container fill:#b3e5fc
    style Vault fill:#ffebee
    style GitHub fill:#ede7f6
```

---

## Component Overview

### 1.  Python CLI (`sandbox.py`)

**Purpose:** Unified automation interface for all workflows  
**Subcommands:**
- `activate` — Environment setup (venv + .env)
- `run` — Full workflow orchestration

**Key Features:**
- Auto-selects Python 3.10-3.14
- Creates isolated virtualenv
- Writes environment variables to `.env`
- Orchestrates container lifecycle
- Manages dependencies

**Architecture Pattern:**
```python
# Command pattern with subcommand dispatch
CLI Entry Point
├── activate subcommand
│   ├── Python version selection
│   ├── Virtualenv creation
│   ├── Dependency installation
│   └── .env generation
└── run subcommand
    ├── SSH key generation
    ├── Container orchestration
    ├── Role/collection installation
    ├── Playbook execution
    └── Cleanup handlers
```

### 2.  Ansible Engine

**Role:** Core automation execution platform  
**Entry Point:** `ansible-playbook` command  
**Configuration Method:** Environment variables (no `ansible.cfg`)

**Critical Environment Variables:**
```bash
ANSIBLE_ROLES_PATH=roles
ANSIBLE_VAULT_PASSWORD_FILE=$PWD/vault-pw.txt
ANSIBLE_CALLBACKS_ENABLED=profile_tasks
ANSIBLE_LOG_PATH=./ansible.log
ANSIBLE_DISPLAY_ARGS_TO_STDOUT=false
ANSIBLE_PYTHON_INTERPRETER=auto_silent
```

### 3.  Inventory System

**Purpose:** Define managed hosts and groups  
**Location:** `inventory/main.yml`

**Structure:**
```yaml
all:                    # Root group
  hosts:
    localhost:          # Local execution
      ansible_connection: local
    ansible_target:     # Container target
      ansible_host: 127.0.0.1
      ansible_port: 2222
      ansible_user: root
  children:
    local:              # Logical grouping
      hosts:
        localhost: {}
        ansible_target: {}
```

### 4.  Role System

**Primary Role:** `briankearney/ans_dev_sandbox_role` (GitHub-hosted)  
**Installation:** Via `roles/requirements.yml`  
**Development Pattern:** Symlink to sibling directory during development

**Role Installation Flow:**
```mermaid
sequenceDiagram
    participant CLI as sandbox.py run
    participant Check as Directory Check
    participant Symlink as Symlink Creator
    participant Galaxy as ansible-galaxy
    participant Role as Role Directory
    
    CLI->>Check: Check roles/ empty?
    alt roles/ is empty
        Check->>Check: Check ../ans_dev_sandbox_role/ exists?
        alt Sibling exists
            Check->>Symlink: Create symlink
            Symlink->>Role: roles/ans_dev_sandbox_role -> ../ans_dev_sandbox_role
        else No sibling
            Check->>Galaxy: ansible-galaxy install
            Galaxy->>Role: Download from GitHub
        end
    else roles/ has content
        Check->>CLI: Use existing role
    end
```

### 5.  Security Components

**Ansible Vault:**
- Encrypts sensitive variables
- Demo password: `password` (in `vault-pw.txt`)
- Vault ID support for multiple environments

**SSH Keys:**
- Ephemeral ed25519 key pairs
- Generated per run in `ssh_keys/`
- Auto-injected into container

**Git Exclusions:**
```gitignore
vault-pw.txt      # Vault password
ssh_keys/         # SSH keys
.env              # Environment config
.venv/            # Virtual environment
ansible.cfg       # Explicitly blocked
```

---

## Execution Flow

### Full Workflow Execution Sequence

```mermaid
sequenceDiagram
    actor Dev as  Developer
    participant Activate as sandbox.py activate
    participant Run as sandbox.py run
    participant Keys as SSH Key Gen
    participant Runtime as Podman/Docker
    participant Galaxy as ansible-galaxy
    participant Ansible as ansible-playbook
    participant Localhost as  localhost
    participant Container as  ansible_target
    
    Dev->>Activate: python sandbox.py activate
    Activate->>Activate: Find Python 3.10-3.14
    Activate->>Activate: Create .venv/
    Activate->>Activate: pip install -r requirements.txt
    Activate->>Activate: Remove pytest-ansible (conflict fix)
    Activate->>Activate: Write .env with ANSIBLE_* vars
    Activate-->>Dev: Environment ready ✓
    
    Note over Dev: source .venv/bin/activate
    
    Dev->>Run: python sandbox.py run
    Run->>Keys: Generate ssh_keys/ansible_target{,.pub}
    Keys-->>Run: ed25519 key pair created
    
    Run->>Runtime: Build image from containerfile
    Runtime-->>Run: ansible_target:latest built
    
    Run->>Runtime: Run container (port 2222)
    Runtime-->>Run: Container started
    
    Run->>Galaxy: Install ansible.posix
    Run->>Galaxy: Install community.general
    Galaxy-->>Run: Collections installed
    
    Run->>Galaxy: Install/symlink ans_dev_sandbox_role
    Galaxy-->>Run: Role ready
    
    Run->>Ansible: ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
    
    Ansible->>Localhost: Execute tasks (connection: local)
    Localhost-->>Ansible: Task results
    
    Ansible->>Container: Execute tasks (SSH port 2222)
    Container-->>Ansible: Task results
    
    Ansible-->>Run: Playbook complete (exit code)
    
    Run->>Runtime: Stop container
    Runtime-->>Run: Container stopped
    
    Run-->>Dev: Workflow complete ✓
```

### Task Execution Flow

```mermaid
flowchart TD
    Start([ Load Playbook]) --> ParsePlay[ Parse Play Definition]
    ParsePlay --> ResolveHosts[ Resolve Target Hosts]
    ResolveHosts --> GatherFacts{ Gather Facts?}
    
    GatherFacts -->|Yes| CollectFacts[ Collect System Info]
    GatherFacts -->|No| LoadVars[ Load Variables]
    CollectFacts --> LoadVars
    
    LoadVars --> ResolveVars[ Resolve Variable Precedence]
    ResolveVars --> LoadRole[ Load Role]
    LoadRole --> LoopTasks{ More Tasks?}
    
    LoopTasks -->|Yes| CheckCondition{ Check 'when'?}
    LoopTasks -->|No| RunHandlers[ Run Handlers]
    
    CheckCondition -->|False| SkipTask[ Skip Task]
    CheckCondition -->|True| CheckTags{ Check Tags?}
    
    CheckTags -->|No Match| SkipTask
    CheckTags -->|Match| ExecTask[ Execute Task]
    
    ExecTask --> TaskResult{ Task Result?}
    
    TaskResult -->|Success| Register[ Register Results]
    TaskResult -->|Changed| NotifyHandler[ Notify Handler]
    TaskResult -->|Failed| CheckIgnore{ ignore_errors?}
    
    CheckIgnore -->|Yes| Register
    CheckIgnore -->|No| Fail([ Playbook Failed])
    
    Register --> LoopTasks
    NotifyHandler --> Register
    SkipTask --> LoopTasks
    
    RunHandlers --> End([ Playbook Complete])
    
    style Start fill:#e8f5e9
    style End fill:#e8f5e9
    style Fail fill:#ffebee
    style ExecTask fill:#f3e5f5
    style Register fill:#fff3e0
```

---

## Container Architecture

### Containerfile Anatomy

```dockerfile
# Base image: Latest Fedora (could be pinned for reproducibility)
FROM fedora:latest

# Bash with pipefail for safer RUN chains
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Metadata labels (OCI standard)
LABEL org.opencontainers.image.title="ans_dev_sandbox_ssh_target"
LABEL org.opencontainers.image.description="Fedora SSH target for Ansible testing"
LABEL org.opencontainers.image.licenses="MIT"

# Install packages (single layer for efficiency)
RUN dnf -y update && \
    dnf -y install --setopt=install_weak_deps=False --nodocs \
        openssh-server openssh-clients python3 git procps && \
    ssh-keygen -A && \
    dnf clean all && \
    rm -rf /var/cache/dnf /var/cache/yum /tmp/*

# Expose SSH port (standard port 22 inside container)
EXPOSE 22

# Health check using pgrep
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD pgrep -x sshd >/dev/null || exit 1

# Run sshd in foreground (debug mode for logging)
CMD ["/usr/sbin/sshd", "-dD"]
```

### Container Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ImageBuild: podman build
    ImageBuild --> ImageReady: ansible_target:latest
    
    ImageReady --> ContainerStart: podman run
    ContainerStart --> ContainerRunning: Port 2222 mapped
    
    ContainerRunning --> SSHReady: sshd listening
    SSHReady --> Provisioning: Ansible connects
    
    Provisioning --> TaskExecution: Running tasks
    TaskExecution --> TaskComplete: All tasks done
    
    TaskComplete --> ContainerStop: podman stop
    ContainerStop --> [*]: Cleanup complete
    
    ContainerRunning --> HealthCheck: Periodic check
    HealthCheck --> ContainerRunning: sshd OK
    HealthCheck --> ContainerFailed: sshd dead
    ContainerFailed --> [*]: Error exit
```

### Container Networking

```mermaid
graph LR
    subgraph "Host System"
        Ansible[ Ansible<br/>localhost]
        HostPort[ Port 2222]
    end
    
    subgraph "Container Network Bridge"
        Bridge[ Container Bridge]
    end
    
    subgraph "Container: ansible_target"
        SSHD[ sshd<br/>Port 22]
        Python[ Python 3]
        Shell[ Bash Shell]
    end
    
    Ansible -->|SSH connect| HostPort
    HostPort -->|Port forward| Bridge
    Bridge -->|Route to container| SSHD
    SSHD -->|Exec commands| Python
    SSHD -->|Exec commands| Shell
    
    style Ansible fill:#f3e5f5
    style HostPort fill:#b3e5fc
    style SSHD fill:#ffccbc
    style Python fill:#c8e6c9
```

### SELinux Considerations (Podman)

When using Podman on SELinux-enabled systems:

```python
# sandbox.py handles SELinux labels automatically
if container_runtime == "podman":
    mount_options = "ro,Z"  # Z = private unshared label
else:
    mount_options = "ro"  # Docker doesn't need :Z
```

**Mount Security:**
- `:Z` — Private unshared label (most secure)
- `:z` — Shared label (multiple containers)
- No label — May fail on SELinux systems

---

## Python CLI Architecture

### Module Structure

```
sandbox.py (1017 lines)
├── Imports & Constants (lines 1-75)
│   ├── Standard library imports
│   ├── Type hints
│   └── Default configurations
│
├── Logging Configuration (lines 76-100)
│   └── configure_logging()
│
├── Environment Management (lines 101-180)
│   ├── load_env_file()
│   ├── write_env_file()
│   └── set_env_vars()
│
├── Python Selection Logic (lines 181-300)
│   ├── _python_version()
│   ├── find_python_candidates()
│   └── select_python()
│
├── Activation Workflow (lines 301-500)
│   └── activate_command()
│       ├── Select Python interpreter
│       ├── Create virtual environment
│       ├── Install requirements
│       ├── Remove pytest-ansible
│       └── Write .env configuration
│
├── Run Workflow (lines 501-900)
│   └── run_command()
│       ├── Generate SSH keys
│       ├── Build container image
│       ├── Start container
│       ├── Install collections
│       ├── Install/symlink role
│       ├── Execute playbook
│       └── Cleanup handlers
│
└── Main Entry Point (lines 901-1017)
    └── main()
        ├── Argument parsing
        ├── Subcommand dispatch
        └── Error handling
```

### Python Version Selection Algorithm

```mermaid
flowchart TD
    Start([ Find Python]) --> SearchGlobs[ Search Glob Patterns]
    SearchGlobs --> Patterns{ Check Locations}
    
    Patterns -->|1| CurrentPython[sys.executable*]
    Patterns -->|2| UvPython[~/.local/share/uv/python]
    Patterns -->|3| Usr[/usr/bin/python3*]
    Patterns -->|4| UsrLocal[/usr/local/bin/python3*]
    Patterns -->|5| Opt[/opt/*/bin/python3*]
    Patterns -->|6| PathPython[which python3]
    
    CurrentPython --> Collect[ Collect Candidates]
    UvPython --> Collect
    Usr --> Collect
    UsrLocal --> Collect
    Opt --> Collect
    PathPython --> Collect
    
    Collect --> Filter{ Filter Criteria}
    
    Filter -->|Version < 3.10| Reject[ Reject]
    Filter -->|Version >= 3.15| Reject
    Filter -->|3.10 <= Version < 3.15| Accept[ Accept]
    
    Accept --> Compare{ Compare Versions}
    Compare -->|Higher Version| UpdateBest[ Update Best]
    Compare -->|Lower Version| Skip[ Skip]
    
    UpdateBest --> MoreCandidates{ More?}
    Skip --> MoreCandidates
    Reject --> MoreCandidates
    
    MoreCandidates -->|Yes| Filter
    MoreCandidates -->|No| SelectBest[ Select Best]
    
    SelectBest --> End([ Python Selected])
    
    style Start fill:#e8f5e9
    style End fill:#e8f5e9
    style Accept fill:#c8e6c9
    style Reject fill:#ffebee
    style SelectBest fill:#fff3e0
```
│       ├── molecule.yml               # Molecule test matrix
│       └── unit-tests.yml             # Unit test matrix
│
├──  Configuration Files
│   ├── containerfile                  # Docker/Podman image def
│   ├── requirements.txt               # Python dependencies
│   └── .gitignore                     # Git ignore rules
│
├──  inventory/                    # Ansible inventory
│   ├── main.yml                       # Host and group definitions
│   └── README.md                      # Inventory documentation
│
├──  playbooks/                    # Ansible playbooks
│   ├── sample_playbook.yml            # Main playbook
│   └── README.md                      # Playbook docs
│
├──  roles/                        # Ansible roles
│   └── requirements.yml               # Galaxy role requirements
│
├──  defaults/                     # Default variables
│   ├── main.yml                       # Variable definitions
│   └── README.md                      # Variables documentation
│
├──  molecule/                     # Molecule testing scenarios
│   ├── default/                       # Full test with idempotence
│   ├── localhost-only/                # Localhost-only tests
│   └── with-linting/                  # Linting scenario
│
├──  tests/                        # Unit tests
│   ├── tests/test_sandbox.py
│   └── tests/test_sandbox.py
│
├──  Helper Scripts
│   ├── sandbox.py activate      # Environment activator
│   ├── sandbox.py run              # Playbook runner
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

Ansible resolves variables using this precedence (higher numbers win):

```mermaid
graph TB
    CLI[" Priority 10<br/>Command-line (-e key=value)"]
    PlayVars[" Priority 9<br/>Play vars: block"]
    IncludeVars[" Priority 8<br/>include_vars/set_fact"]
    RoleVars[" Priority 7<br/>Role vars/main.yml"]
    BlockVars[" Priority 6<br/>Block vars"]
    TaskVars[" Priority 5<br/>Task vars"]
    HostVars[" Priority 4<br/>Host vars (inventory)"]
    GroupVars[" Priority 3<br/>Group vars (inventory)"]
    RoleDefaults[" Priority 2<br/>Role defaults/main.yml"]
    PlayDefaults[" Priority 1<br/>defaults/main.yml"]
    
    CLI -.->|overrides| PlayVars
    PlayVars -.->|overrides| IncludeVars
    IncludeVars -.->|overrides| RoleVars
    RoleVars -.->|overrides| BlockVars
    BlockVars -.->|overrides| TaskVars
    TaskVars -.->|overrides| HostVars
    HostVars -.->|overrides| GroupVars
    GroupVars -.->|overrides| RoleDefaults
    RoleDefaults -.->|overrides| PlayDefaults
    
    style CLI fill:#e74c3c,color:#fff
    style PlayVars fill:#e67e22,color:#fff
    style RoleVars fill:#f39c12
    style HostVars fill:#2ecc71,color:#fff
    style RoleDefaults fill:#3498db,color:#fff
    style PlayDefaults fill:#9b59b6,color:#fff
```

### Configuration Data Flow

```mermaid
flowchart LR
    subgraph "Activation Phase"
        A1[sandbox.py activate] -->|creates| A2[.venv/]
        A1 -->|installs| A3[requirements.txt]
        A1 -->|writes| A4[.env]
    end
    
    subgraph "Runtime Phase"
        R1[sandbox.py run] -->|reads| A4
        R1 -->|exports| R2[ANSIBLE_* env vars]
        R2 -->|used by| R3[ansible-playbook]
    end
    
    subgraph "Execution Phase"
        R3 -->|reads| E1[inventory/main.yml]
        R3 -->|reads| E2[playbooks/*.yml]
        R3 -->|reads| E3[defaults/main.yml]
        R3 -->|reads| E4[roles/*/vars/*.yml]
        R3 -->|decrypts| E5[vault encrypted vars]
        
        E1 -->|defines| E6[Target Hosts]
        E2 -->|includes| E7[Roles]
        E3 & E4 & E5 -->|merged into| E8[Variable Context]
        
        E6 & E7 & E8 -->|feeds| E9[Task Execution]
    end
    
    style A1 fill:#fff3e0
    style A4 fill:#e8f5e9
    style R1 fill:#fff3e0
    style R3 fill:#f3e5f5
    style E9 fill:#b3e5fc
```

### SSH Key and Container Data Flow

```mermaid
sequenceDiagram
    participant Run as sandbox.py run
    participant KeyGen as ssh-keygen
    participant KeyDir as ssh_keys/
    participant Container as Build Process
    participant Mount as Volume Mount
    participant SSHD as Container sshd
    participant Ansible as ansible-playbook
    
    Run->>KeyGen: Generate ed25519 key pair
    KeyGen->>KeyDir: Write ansible_target (private)
    KeyGen->>KeyDir: Write ansible_target.pub (public)
    
    Run->>Container: Build from containerfile
    Container->>Container: Install openssh-server
    Container->>Container: Run ssh-keygen -A (host keys)
    
    Run->>Mount: Mount ssh_keys/ read-only
    Note over Mount: Podman: :ro,Z (SELinux)<br/>Docker: :ro
    
    Run->>SSHD: Start container (port 2222)
    SSHD->>SSHD: Read authorized_keys from mount
    
    Run->>Ansible: Execute playbook
    Ansible->>SSHD: SSH connect with private key
    SSHD->>SSHD: Verify against public key
    SSHD-->>Ansible: Authentication success
    
    Ansible->>SSHD: Execute tasks
    SSHD-->>Ansible: Return results
    
    Run->>Container: Stop container
    Note over KeyDir: Keys remain for reuse<br/>(until next run)
```

---

## Security Architecture

### Vault Encryption Flow

```mermaid
flowchart TD
    Start([ Encrypted Vault File]) --> Read[ Ansible Reads File]
    Read --> Check{ Find !vault Tag?}
    
    Check -->|No| PlainVar[ Plain Variable]
    Check -->|Yes| LoadPW[ Load vault-pw.txt]
    
    LoadPW --> Decrypt[ Decrypt Block]
    Decrypt --> Success{ Success?}
    
    Success -->|Yes| Memory[ Store in Memory]
    Success -->|No| Error([ Decryption Error])
    
    Memory --> Use[ Use in Tasks]
    PlainVar --> Use
    
    Use --> Complete([ Task Complete])
    
    Note1[Never written<br/>to disk in<br/>plaintext]
    Note2[Cleared from<br/>memory after<br/>playbook ends]
    
    Memory -.- Note1
    Complete -.- Note2
    
    style Start fill:#ffebee
    style LoadPW fill:#fff3e0
    style Memory fill:#e8f5e9
    style Error fill:#ffcdd2
    style Complete fill:#c8e6c9
```

### Authentication Flow (Container SSH)

```mermaid
sequenceDiagram
    actor Ansible as  Ansible
    participant Client as SSH Client
    participant Server as  Container SSHD
    participant AuthKeys as authorized_keys
    participant Shell as  Shell
    
    Ansible->>Client: Connect to 127.0.0.1:2222
    Client->>Server: SSH connection request
    Server-->>Client: Server host key
    
    Client->>Server: Public key auth (ansible_target)
    Server->>AuthKeys: Lookup public key
    AuthKeys-->>Server: Key found
    Server->>Server: Verify signature
    Server-->>Client: Auth success
    
    Client->>Shell: Open session
    Shell-->>Client: Shell ready
    
    Ansible->>Client: ansible.builtin.command: echo test
    Client->>Shell: Execute: echo test
    Shell-->>Client: Output: test
    Client-->>Ansible: Task result: success
    
    Ansible->>Client: Close connection
    Client->>Server: Disconnect
```

### Secret Management Best Practices

```mermaid
mindmap
    root(( Secret<br/>Management))
        Demo Environment
            vault-pw.txt (git-ignored)
            Password: "password"
            SSH keys ephemeral
            Auto-generated per run
        Development Best Practices
            Never commit secrets
            Use .gitignore
            Rotate keys regularly
            Separate vault IDs per env
        Production Recommendations
            External secret manager
                HashiCorp Vault
                AWS Secrets Manager
                Azure Key Vault
            Environment variables
            CI/CD secret injection
            Encrypted at rest
        Vault ID Strategy
            dev: Development
            staging: Staging
            prod: Production
            Separate passwords per ID
```

---

## Testing Architecture

### Molecule Test Framework

```mermaid
graph TB
    subgraph "Molecule Scenarios"
        Default[" default<br/>Full test + idempotence"]
        Localhost[" localhost-only<br/>Local connection only"]
        Linting[" with-linting<br/>Lint scenario name<br/>(linting run externally)"]
    end
    
    subgraph "Test Stages"
        Dependency[ dependency<br/>Install roles]
        Syntax[ syntax<br/>Validate YAML]
        Create[ create<br/>Setup environment]
        Prepare[ prepare<br/>Pre-tasks]
        Converge[ converge<br/>Run playbook]
        Idempotence[ idempotence<br/>Verify no changes]
        Verify[ verify<br/>Run tests]
        Cleanup[ cleanup<br/>Remove artifacts]
        Destroy[ destroy<br/>Teardown]
    end
    
    subgraph "Test Tools"
        Testinfra[pytest-testinfra<br/>System state tests]
        PytestUnit[pytest<br/>Unit tests]
        AnsibleLint[ansible-lint<br/>Best practices]
        YAMLLint[yamllint<br/>YAML validation]
    end
    
    Default --> Dependency
    Localhost --> Dependency
    Linting --> Dependency
    
    Dependency --> Syntax --> Create --> Prepare --> Converge
    Converge --> Idempotence --> Verify --> Cleanup --> Destroy
    
    Verify --> Testinfra
    Verify --> PytestUnit
    
    style Default fill:#e8f5e9
    style Localhost fill:#fff3e0
    style Linting fill:#f3e5f5
    style Converge fill:#b3e5fc
    style Idempotence fill:#ffccbc
    style Verify fill:#c8e6c9
```

### CI/CD Pipeline Architecture

```mermaid
flowchart TD
    Trigger[ GitHub Event<br/>Push/PR] --> GHA[ GitHub Actions]
    
    GHA --> Matrix{ Test Matrix}
    
    Matrix -->|Job 1| Mol1[ Molecule: default]
    Matrix -->|Job 2| Mol2[ Molecule: localhost-only]
    Matrix -->|Job 3| Mol3[ Molecule: with-linting]
    Matrix -->|Job 4| Unit[ Python Unit Tests]
    Matrix -->|Job 5| Lint1[ yamllint]
    Matrix -->|Job 6| Lint2[ ansible-lint]
    
    Mol1 --> || Results
    Mol2 --> || Results
    Mol3 --> || Results
    Unit --> || Results
    Lint1 --> || Results
    Lint2 --> || Results
    
    Mol1 --> || Failure
    Mol2 --> || Failure
    Mol3 --> || Failure
    Unit --> || Failure
    Lint1 --> || Failure
    Lint2 --> || Failure
    
    Results[ Aggregate Results]
    Failure[ Report Failure]
    
    Results --> Badge[ Update Badge]
    Failure --> Badge
    
    Badge --> Notify[ Notify Developer]
    
    style Trigger fill:#e1f5ff
    style GHA fill:#fff3e0
    style Results fill:#c8e6c9
    style Failure fill:#ffebee
    style Badge fill:#ede7f6
```

### Test Coverage Map

```mermaid
mindmap
    root(( Test<br/>Coverage))
        Unit Tests
            sandbox.py
                activate command
                run command
                Python selection
                Env management
            DECRYPT_VAULTED_ITEMS.py
                Argument parsing
                Vault decryption
                Base64 decoding
                Output formatting
        Integration Tests
            Molecule default
                Full workflow
                Idempotence check
                Multi-host execution
            Molecule localhost-only
                Local connection
                Python interpreter
            Molecule with-linting
                Naming retained
                Lint separately
        Linting
            yamllint
                YAML syntax
                Document structure
                Line length
            ansible-lint
                Best practices
                FQCN usage
                Task naming
        System Tests
            pytest-testinfra
                Package installation
                Service status
                File permissions
                Command execution
```

---

## Directory Structure

### Project Layout Overview

```
ans_dev_sandbox_playbook/
│
├──  .github/                         # CI/CD and GitHub configuration
│   ├── workflows/
│   │   ├── molecule.yml                # Molecule test matrix (3 scenarios)
│   │   └── unit-tests.yml              # Python unit test runner
│   └── copilot-instructions.md         # GitHub Copilot guidelines
│
├──  defaults/                        # Default playbook variables
│   ├── main.yml                        # Variable definitions
│   └── README.md                       # Defaults documentation
│
├──  docs/                            # Additional documentation
│   └── TROUBLESHOOTING.md              # Common issues and solutions
│
├──  inventory/                       # Ansible inventory
│   ├── main.yml                        # Host/group definitions
│   └── README.md                       # Inventory documentation
│
├──  molecule/                        # Molecule testing scenarios
│   ├── default/                        # Full test + idempotence
│   │   ├── molecule.yml                # Scenario configuration
│   │   ├── converge.yml                # Test playbook
│   │   ├── prepare.yml                 # Setup tasks
│   │   ├── cleanup.yml                 # Teardown tasks
│   │   ├── test_default.py             # pytest-testinfra tests
│   │   └── verify_legacy.yml           # Legacy verification
│   ├── localhost-only/                 # Localhost connection tests
│   │   └── [similar structure]
│   ├── with-linting/                   # Linting scenario
│   │   └── [similar structure]
│   └── README.md                       # Testing documentation
│
├──  playbooks/                       # Ansible playbooks
│   ├── sample_playbook.yml             # Example playbook
│   └── README.md                       # Playbook documentation
│
├──  roles/                           # Ansible roles directory
│   └── requirements.yml                # Galaxy role dependencies
│   # During development may contain:
│   # └── ans_dev_sandbox_role/ -> symlink to ../ans_dev_sandbox_role/
│
├──  tests/                           # Python unit tests
│   ├── test_sandbox.py                 # Tests for sandbox.py
│   ├── test_DECRYPT_VAULTED_ITEMS.py   # Tests for vault helper
│   └── README.md                       # Test documentation
│
├──  wiki/                            # GitHub wiki (soft-linked)
│   ├── Home.md                         # Wiki landing page
│   ├── Architecture.md                 # This document
│   ├── Getting-Started.md              # Setup guide
│   └── [other wiki pages]
│
├──  sandbox.py                       # Main CLI (activate/run)
├──  DECRYPT_VAULTED_ITEMS.py         # Vault decryption utility
├──  containerfile                    # Docker/Podman build definition
├──  requirements.txt                 # Python dependencies
├──  constraints.txt                  # Python version constraints
├──  pytest.ini                       # Pytest configuration
├──  .ansible-lint                    # Ansible-lint rules
├──  .yamllint                        # YAML linting rules
├──  .gitignore                       # Git ignore patterns
├──  LICENSE                          # MIT License
└──  README.md                        # Project README

Generated at runtime (git-ignored):
├──  .venv/                           # Python virtual environment
├──  ssh_keys/                        # Ephemeral SSH keys
│   ├── ansible_target                  # Private key (ed25519)
│   └── ansible_target.pub              # Public key
├──  .env                             # Environment variables
├──  vault-pw.txt                     # Vault password (demo)
└──  ansible.log                      # Ansible execution log

 Explicitly blocked:
└──  ansible.cfg                      # Not used (env vars only)
```

### Directory Responsibilities

| Directory | Purpose | Key Files | Updated By |
|-----------|---------|-----------|------------|
| `.github/workflows/` | CI/CD automation | `molecule.yml`, `unit-tests.yml` | Manual |
| `defaults/` | Default variables | `main.yml` | Manual |
| `inventory/` | Host definitions | `main.yml` | Manual |
| `molecule/` | Test scenarios | `molecule.yml`, `*.py` | Manual |
| `playbooks/` | Playbook files | `sample_playbook.yml` | Manual |
| `roles/` | Role storage | `requirements.yml` | ansible-galaxy |
| `tests/` | Unit tests | `test_*.py` | Manual |
| `.venv/` | Virtual environment | Python packages | sandbox.py activate |
| `ssh_keys/` | SSH authentication | Key pairs | sandbox.py run |

---

## Configuration Management

### Environment Variable Strategy

```mermaid
graph LR
    subgraph "Configuration Sources"
        Code[ sandbox.py<br/>ANSIBLE_ENV_DEFAULTS]
        EnvFile[ .env file]
        CLIOverride[ CLI flags]
    end
    
    subgraph "Runtime Environment"
        Export[ export ANSIBLE_*]
        Ansible[ ansible-playbook]
    end
    
    Code -->|writes| EnvFile
    EnvFile -->|loads| Export
    CLIOverride -->|overrides with warning| Export
    Export -->|configures| Ansible
    
    style Code fill:#fff3e0
    style EnvFile fill:#e8f5e9
    style CLIOverride fill:#ffccbc
    style Ansible fill:#f3e5f5
```

### Key Environment Variables

```bash
# Paths
ANSIBLE_ROLES_PATH=roles
ANSIBLE_FILTER_PLUGINS=plugins
ANSIBLE_LIBRARY=library

# Vault
ANSIBLE_VAULT_PASSWORD_FILE=$PWD/vault-pw.txt

# Logging & Output
ANSIBLE_LOG_PATH=./ansible.log
ANSIBLE_DISPLAY_ARGS_TO_STDOUT=false
ANSIBLE_CALLBACK_RESULT_FORMAT=yaml

# Callbacks & Plugins
ANSIBLE_CALLBACKS_ENABLED=profile_tasks
ANSIBLE_LOAD_CALLBACK_PLUGINS=true

# Python
ANSIBLE_PYTHON_INTERPRETER=auto_silent
```

---

## Performance & Scaling Considerations

### Execution Parallelism

```mermaid
graph TB
    Playbook[ Playbook Start] --> Hosts{ Target Hosts}
    
    Hosts -->|Fork 1| Host1[ localhost]
    Hosts -->|Fork 2| Host2[ ansible_target]
    Hosts -->|Fork N| HostN[ host N]
    
    Host1 --> Tasks1[ Execute Tasks]
    Host2 --> Tasks2[ Execute Tasks]
    HostN --> TasksN[ Execute Tasks]
    
    Tasks1 --> Gather[ Gather Results]
    Tasks2 --> Gather
    TasksN --> Gather
    
    Gather --> Report[ Generate Report]
    
    Note1[Default: 5 forks<br/>Control: -f flag or<br/>ANSIBLE_FORKS env var]
    
    Playbook -.- Note1
    
    style Playbook fill:#e8f5e9
    style Gather fill:#fff3e0
    style Report fill:#b3e5fc
```

**Performance Tuning:**
- Increase forks for more parallelism: `ansible-playbook -f 20`
- Enable SSH pipelining: `ANSIBLE_PIPELINING=true`
- Use connection caching: `ANSIBLE_SSH_CONTROL_PATH=/tmp/ansible-ssh-%%h-%%p-%%r`

### Resource Requirements

| Component | CPU | Memory | Disk | Network |
|-----------|-----|--------|------|---------|
| Virtual Environment | Low | ~500MB | ~2GB | Initial download |
| Container (Podman/Docker) | Low | ~256MB | ~500MB | Build only |
| Ansible Execution | Low-Med | ~100MB | Logs | SSH bandwidth |
| Molecule Tests | Med | ~1GB | ~3GB | Collection downloads |

---

## Extension Points

### Adding Custom Modules

```python
# Create: library/my_module.py
#!/usr/bin/python
from ansible.module_utils.basic import AnsibleModule

def main():
    module = AnsibleModule(
        argument_spec=dict(
            param=dict(type='str', required=True)
        )
    )
    result = {"changed": False, "result": module.params['param']}
    module.exit_json(**result)

if __name__ == '__main__':
    main()
```

### Adding Custom Filters

```python
# Create: plugins/my_filter.py
class FilterModule:
    def filters(self):
        return {'my_filter': self.my_filter}
    
    def my_filter(self, value):
        return value.upper()
```

### Adding New Test Scenarios

```bash
# Create new molecule scenario
cd molecule/
mkdir my-scenario
cp default/molecule.yml my-scenario/
# Customize molecule.yml, create converge.yml, etc.
molecule test -s my-scenario
```

---

## Related Documentation

### Core Guides
- [Getting Started](./Getting-Started) — Installation and setup
- [Configuration Guide](./Configuration) — Detailed configuration reference
- [Helper Scripts](./Helper-Scripts) — CLI and utility documentation
- [Testing & Validation](./Testing-and-Validation) — Comprehensive testing guide

### Advanced Topics
- [Playbooks](./Playbooks) — Playbook structure and patterns
- [Ansible Role Reference](./Ansible-Role-Reference) — External role details
- [Advanced Topics](./Advanced-Topics) — Vault, containers, best practices
- [FAQ & Troubleshooting](./FAQ-and-Troubleshooting) — Common issues

---

## Architecture Diagrams Summary

This document includes:
1.  High-Level System Architecture
2.  Component Overview with Sequence Diagrams
3.  Full Workflow Execution Flow
4.  Container Architecture and Lifecycle
5.  Python CLI Architecture
6.  Data Flow and Variable Precedence
7.  Security Architecture (Vault, SSH, Secrets)
8.  Testing Architecture (Molecule, CI/CD)
9.  Directory Structure and Layout
10.  Configuration Management Strategy

---

**Navigation:**
- **Previous:** [Getting Started](./Getting-Started)
- **Next:** [Configuration Guide](./Configuration)
- **Home:** [Wiki Home](./Home)

**Last Updated:** December 23, 2025  
**Version:** 2.0  
**Maintainer:** Brian Kearney ([@briankearney](https://github.com/briankearney))
