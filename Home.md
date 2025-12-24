# Ansible Development Sandbox Playbook Wiki

> **Enterprise-Grade Ansible Playbook Development & Testing Framework**

Welcome to the comprehensive documentation for **ans_dev_sandbox_playbook** — a production-ready Ansible development sandbox designed for testing the GitHub-hosted `briankearney/ans_dev_sandbox_role`. This wiki provides complete guidance for setup, architecture, testing, and advanced workflows.

---

##  Quick Navigation

### Essential Guides
| Guide | Description | Audience |
|-------|-------------|----------|
| **[Getting Started](./Getting-Started)** | Installation, setup, and first playbook run | New Users |
| **[Architecture](./Architecture)** | System design, workflows, diagrams | Developers |
| **[Configuration](./Configuration)** | Environment variables, inventory, settings | All Users |
| **[Testing & Validation](./Testing-and-Validation)** | Molecule, unit tests, linting, CI/CD | QA & DevOps |

### Reference Documentation
| Resource | Description | Use Case |
|----------|-------------|----------|
| **[Helper Scripts](./Helper-Scripts)** | `sandbox.py` CLI and vault utilities | Automation |
| **[File Reference](./File-Reference)** | Complete file-by-file documentation | Deep Dive |
| **[Playbooks](./Playbooks)** | Playbook structure and execution | Playbook Development |
| **[Ansible Role Reference](./Ansible-Role-Reference)** | External role integration details | Role Development |

### Advanced Resources
| Topic | Content | Target Users |
|-------|---------|--------------|
| **[Advanced Topics](./Advanced-Topics)** | Vault, containers, best practices | Advanced Users |
| **[FAQ & Troubleshooting](./FAQ-and-Troubleshooting)** | Common issues and solutions | Problem Solvers |
| **[Documentation Summary](./DOCUMENTATION-SUMMARY)** | All docs in one place | Quick Reference |

---

##  Project Overview

**ans_dev_sandbox_playbook** is an enterprise-compliant Ansible development sandbox that demonstrates modern infrastructure-as-code practices for testing and developing Ansible roles and playbooks.

###  Key Features

 **Environment-Based Configuration** — No `ansible.cfg`; all settings via environment variables  
 **Dual-Target Architecture** — Tests against both `localhost` and containerized SSH targets  
 **Automated Testing** — Molecule scenarios with pytest-testinfra verification  
 **Security First** — Ansible Vault integration with demo encryption  
 **Container-Ready** — Podman/Docker support with SELinux compatibility  
 **Python CLI Automation** — `sandbox.py` handles venv, dependencies, and workflows  
 **CI/CD Integrated** — GitHub Actions for automated testing  
 **Developer-Friendly** — Comprehensive documentation and helper utilities

###  Architecture Highlights

```mermaid
graph LR
    A[Developer] -->|python sandbox.py activate| B[Virtual Environment]
    B -->|source .venv/bin/activate| C[Activated Shell]
    C -->|python sandbox.py run| D[Workflow Orchestration]
    D -->|builds| E[Container Target]
    D -->|generates| F[SSH Keys]
    D -->|runs| G[ansible-playbook]
    G -->|executes on| H[localhost]
    G -->|executes on| E
    
    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#e8f5e9
    style D fill:#f3e5f5
    style E fill:#b3e5fc
    style F fill:#ffccbc
    style G fill:#fce4ec
    style H fill:#c8e6c9
```

---

##  Quick Start (30 Seconds)

Get up and running with three simple commands:

```bash
# 1. Clone and navigate
git clone https://github.com/briankearney/ans_dev_sandbox_playbook.git
cd ans_dev_sandbox_playbook

# 2. Activate environment (creates .venv, installs deps, writes .env)
python sandbox.py activate
source .venv/bin/activate

# 3. Run full workflow (container + localhost)
python sandbox.py run
```

**What Just Happened?**
1. Created isolated Python virtualenv with all dependencies
2. Configured Ansible environment variables in `.env`
3. Built containerized SSH target (Fedora-based)
4. Generated ephemeral SSH keys
5. Installed role dependencies and collections
6. Executed playbook against both localhost and container
7. Cleaned up container on exit

---

##  Learning Paths

### Path 1: Complete Beginner
1. Read [Getting Started](./Getting-Started) for installation
2. Follow Quick Start above
3. Read [Playbooks](./Playbooks) to understand structure
4. Explore [Configuration](./Configuration) for customization

### Path 2: Experienced Ansible User
1. Review [Architecture](./Architecture) for system design
2. Check [Helper Scripts](./Helper-Scripts) for CLI details
3. Study [Testing & Validation](./Testing-and-Validation) for test patterns
4. Dive into [Advanced Topics](./Advanced-Topics) for complex scenarios

### Path 3: DevOps/CI Engineer
1. Start with [Testing & Validation](./Testing-and-Validation)
2. Review GitHub Actions workflows in `.github/workflows/`
3. Study Molecule scenarios in [Testing Guide](./Testing-and-Validation)
4. Reference [FAQ & Troubleshooting](./FAQ-and-Troubleshooting) for CI issues

---

##  Project Structure Reference

```
ans_dev_sandbox_playbook/
├──  .github/                    # GitHub Actions CI/CD workflows
│   └── workflows/
│       ├── molecule.yml           # Molecule test matrix
│       └── unit-tests.yml         # Python unit test runner
├──  defaults/                   # Default playbook variables
│   ├── main.yml                   # Variable definitions
│   └── README.md                  # Defaults documentation
├──  docs/                       # Additional documentation
│   └── TROUBLESHOOTING.md         # Common issues and solutions
├──  inventory/                  # Ansible inventory files
│   ├── main.yml                   # Host and group definitions
│   └── README.md                  # Inventory documentation
├──  molecule/                   # Molecule testing scenarios
│   ├── default/                   # Full test with idempotence
│   ├── localhost-only/            # Localhost connection tests
│   ├── with-linting/              # Scenario with linting
│   └── README.md                  # Testing documentation
├──  playbooks/                  # Ansible playbooks
│   ├── sample_playbook.yml        # Example playbook using role
│   └── README.md                  # Playbook documentation
├──  roles/                      # Ansible roles directory
│   └── requirements.yml           # Role dependencies (ansible-galaxy)
├──  tests/                      # Python unit tests
│   ├── test_sandbox.py            # Tests for sandbox.py CLI
│   └── test_DECRYPT_VAULTED_ITEMS.py  # Tests for vault helper
├──  sandbox.py                  # Main CLI (activate/run subcommands)
├──  DECRYPT_VAULTED_ITEMS.py    # Vault decryption utility
├──  containerfile               # Docker/Podman build definition
├──  requirements.txt            # Python dependencies
├──  constraints.txt             # Python version constraints
├──  pytest.ini                  # Pytest configuration
├──  .ansible-lint               # Ansible-lint configuration
├──  .yamllint                   # YAML linting rules
├──  .gitignore                  # Git ignore patterns
├──  LICENSE                     # MIT License
└──  README.md                   # Project README

 No ansible.cfg — Configuration via environment variables only
```

**Key Directories:**
- **`.github/workflows/`** — Automated CI/CD pipelines
- **`inventory/`** — Defines `localhost` and `ansible_target` hosts
- **`molecule/`** — Three test scenarios for comprehensive validation
- **`playbooks/`** — Sample playbook demonstrating role usage
- **`roles/`** — External role installation via requirements.yml
- **`tests/`** — Python unit tests for helper scripts

---

##  Core Workflows

### Workflow 1: Environment Setup

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant CLI as sandbox.py activate
    participant Python as Python Selector
    participant Venv as Virtual Environment
    participant Pip as pip install
    participant Env as .env File
    
    Dev->>CLI: python sandbox.py activate
    CLI->>Python: Find Python 3.10-3.14
    Python-->>CLI: Selected Python path
    CLI->>Venv: Create .venv/
    CLI->>Pip: Install requirements.txt
    Pip-->>CLI: Dependencies installed
    CLI->>Env: Write ANSIBLE_* vars to .env
    Env-->>Dev: Environment ready
    Note over Dev: Run: source .venv/bin/activate
```

### Workflow 2: Full Test Execution

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Run as sandbox.py run
    participant Keys as SSH Key Generator
    participant Container as Podman/Docker
    participant Galaxy as ansible-galaxy
    participant Play as ansible-playbook
    participant Targets as Hosts (localhost + container)
    
    Dev->>Run: python sandbox.py run
    Run->>Keys: Generate ssh_keys/
    Run->>Container: Build & start ansible_target
    Container-->>Run: SSH ready on port 2222
    Run->>Galaxy: Install role + collections
    Galaxy-->>Run: Dependencies ready
    Run->>Play: Execute playbook
    Play->>Targets: Run tasks on all hosts
    Targets-->>Play: Task results
    Play-->>Run: Playbook complete
    Run->>Container: Stop container (cleanup)
    Container-->>Dev: Workflow complete
```

---

##  Use Cases & Examples

### Use Case 1: Local Development
**Scenario:** Test Ansible role on your laptop without modifying system

```bash
python sandbox.py activate
source .venv/bin/activate
python sandbox.py run --skip-container --limit localhost
```

**Result:** Role executed only on localhost using local connection

### Use Case 2: Container Testing
**Scenario:** Test against clean Fedora SSH target

```bash
python sandbox.py run
# or with custom port
python sandbox.py run --container-host-port 2223
```

**Result:** Playbook runs on both localhost and containerized target

### Use Case 3: CI/CD Pipeline
**Scenario:** Automated testing in GitHub Actions

```yaml
# .github/workflows/molecule.yml
- name: Run Molecule tests
  run: |
    python sandbox.py activate
    source .venv/bin/activate
    molecule test -s default
```

**Result:** Automated testing on every push/PR

### Use Case 4: Vault Development
**Scenario:** Work with encrypted variables

```bash
# Decrypt and inspect vault content
python3 DECRYPT_VAULTED_ITEMS.py --file vars/secrets.yml --vault-id prod

# Decode base64 encoded vault content
python3 DECRYPT_VAULTED_ITEMS.py --file vars/secrets.yml --vault-id prod --decode --color
```

**Result:** Safely inspect encrypted values during development

---

##  Documentation Index

### Core Documentation
| Document | Purpose | Location |
|----------|---------|----------|
| **README.md** | Project overview and quick start | [Root](https://github.com/briankearney/ans_dev_sandbox_playbook) |
| **This Wiki** | Comprehensive documentation hub | [Wiki Home](https://github.com/briankearney/ans_dev_sandbox_playbook/wiki) |
| **TROUBLESHOOTING.md** | Common issues and solutions | [docs/](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/main/docs/TROUBLESHOOTING.md) |

### Per-Directory READMEs
| Directory | README Purpose |
|-----------|----------------|
| `defaults/` | Explain default variables |
| `inventory/` | Document inventory structure |
| `molecule/` | Testing scenario details |
| `playbooks/` | Playbook usage patterns |
| `tests/` | Unit test documentation |

---

##  Security & Compliance Notes

### Environment-Based Configuration
This project **deliberately avoids `ansible.cfg`** for enterprise compliance:
-  All configuration via environment variables in `.env`
-  Session-scoped, auditable, isolated
-  No persistent configuration files
-  Explicit blocking in `.gitignore`

### Demo Credentials
 **For Development Only:**
- Vault password: `vault-pw.txt` (demo password: `password`)
- SSH keys: `ssh_keys/` (ephemeral, auto-generated)
- Container: Root access without password (test only)

 **Production Usage:** Replace demo credentials with secure secrets management

---

##  Contributing & Support

### Getting Help
1. Check [FAQ & Troubleshooting](./FAQ-and-Troubleshooting)
2. Review [GitHub Issues](https://github.com/briankearney/ans_dev_sandbox_playbook/issues)
3. Read per-directory README files
4. Check Ansible and Molecule documentation

### Reporting Issues
When reporting issues, include:
- Output from `ansible --version`
- Python version: `python3 --version`
- Container runtime: `podman --version` or `docker --version`
- Complete error messages
- Steps to reproduce

### Development Workflow
1. Fork the repository
2. Create a feature branch
3. Make changes and test locally
4. Run linting: `yamllint .` and `ansible-lint playbooks/`
5. Run tests: `molecule test -s default`
6. Submit pull request

---

##  External Resources

### Ansible Documentation
- [Ansible Docs](https://docs.ansible.com/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
- [Ansible Galaxy](https://galaxy.ansible.com/)

### Testing Tools
- [Molecule](https://ansible.readthedocs.io/projects/molecule/)
- [pytest-testinfra](https://testinfra.readthedocs.io/)
- [ansible-lint](https://ansible-lint.readthedocs.io/)

### Container Platforms
- [Podman Documentation](https://docs.podman.io/)
- [Docker Documentation](https://docs.docker.com/)

---

##  Wiki Pages Summary

| Page | Description | Updated |
|------|-------------|---------|
| **Home** (this page) | Wiki overview and navigation |  |
| [Getting Started](./Getting-Started) | Installation and setup guide |  |
| [Architecture](./Architecture) | System design and diagrams |  |
| [Configuration](./Configuration) | Settings and customization |  |
| [Helper Scripts](./Helper-Scripts) | CLI and utility documentation |  |
| [Playbooks](./Playbooks) | Playbook usage patterns |  |
| [Ansible Role Reference](./Ansible-Role-Reference) | External role details |  |
| [Testing & Validation](./Testing-and-Validation) | Testing guide |  |
| [Advanced Topics](./Advanced-Topics) | Advanced workflows |  |
| [FAQ & Troubleshooting](./FAQ-and-Troubleshooting) | Problem solving |  |
| [File Reference](./File-Reference) | File-by-file documentation |  |

---

**Last Updated:** December 23, 2025  
**Version:** 2.0  
**Maintainer:** Brian Kearney ([@briankearney](https://github.com/briankearney))


|----------|-------|
| **First time setup** | [Getting Started](./Getting-Started) |
| **Modifying playbooks** | [Playbooks](./Playbooks) |
| **Changing variables** | [Configuration Guide](./Configuration) |
| **Adding new hosts** | [Inventory](./Configuration#inventory-structure) |
| **Using secrets/vaults** | [Advanced Topics](./Advanced-Topics#ansible-vault-management) |
| **Running with Docker** | [Advanced Topics](./Advanced-Topics#docker-and-podman-targets) |
| **Extending the role** | [Ansible Role Reference](./Ansible-Role-Reference) |
| **Running tests** | [Testing & Validation](./Testing-and-Validation) |
| **Troubleshooting issues** | [FAQ & Troubleshooting](./FAQ-and-Troubleshooting) |

---

##  Prerequisites

Before you begin, ensure you have:

- **Ansible** 2.9+ (recommended: 2.14+)
- **Python** 3.10+
- **Git** for version control
- **Docker** or **Podman** (optional, for containerized targets)
- **Bash** shell
- Basic understanding of YAML and Ansible concepts

---

##  Key Concepts

### What is an Ansible Playbook?
An Ansible playbook is a YAML file that defines a set of tasks to be executed on remote hosts or locally. It's the primary way to organize and run Ansible automation.

### What is an Ansible Role?
A role is a reusable collection of tasks, handlers, variables, templates, and files organized in a standard directory structure. This playbook demonstrates using a GitHub-hosted role called `ans_dev_sandbox_role`.

### Inventory
The inventory defines which hosts Ansible will manage. This playbook includes both localhost and a containerized SSH target.

### Variables & Vault
Variables store configuration data. Sensitive variables can be encrypted using Ansible Vault for secure storage.

---

##  Documentation Standards

All documentation in this wiki follows these conventions:
- **Clear structure** with logical hierarchy (H1 → H6)
- **Practical examples** for every concept
- **Mermaid diagrams** for visual workflows and architecture
- **Code snippets** with proper syntax highlighting
- **Cross-references** between related topics

---

##  Related Resources

- [Official Ansible Documentation](https://docs.ansible.com/)
- [Ansible Community](https://www.ansible.com/community)
- [Ansible Galaxy](https://galaxy.ansible.com/) — Role marketplace
- [Docker Documentation](https://docs.docker.com/)
- [Podman Documentation](https://podman.io/docs)
- [GitHub Workflows & CI/CD](https://docs.github.com/en/actions)

---

##  Tips for Success

1. **Start with the Getting Started guide** — It covers the essentials
2. **Read inline comments** — YAML files include helpful context
3. **Use the helper CLI** — `python sandbox.py activate|run` streamline setup
4. **Experiment locally** — Use `--check --diff` flags for dry-runs
5. **Study the examples** — The sample playbook demonstrates best practices
6. **Validate your work** — Use `ansible-lint` and `yamllint` tools
7. **Check the FAQ** — Common issues are documented in [Troubleshooting](./FAQ-and-Troubleshooting)

---

##  Support & Community

-  **Issues** — Report problems on the GitHub repository
-  **Contributing** — Fork, develop, and submit pull requests
-  **Questions** — Consult the [FAQ](./FAQ-and-Troubleshooting) or official Ansible docs
-  **Community** — Join the Ansible community forums and channels

---

##  License

This project is licensed under the **MIT License** — see the `LICENSE` file in the repository.

---

**Last Updated:** November 2024  
**Documentation Version:** 1.0  
**Compatible With:** ansible-core >= 2.14, Python >= 3.10 (< 3.14)

---

*Happy automating! *
