# Ansible Development Sandbox Playbook Wiki

Welcome to the **Ansible Development Sandbox Playbook** documentation hub. This wiki provides comprehensive, SEO-optimized guides for understanding, setting up, and extending this demonstration Ansible playbook project.

##  Documentation Overview

### Quick Navigation
- **[Getting Started](./Getting-Started)** — Quickstart guide with prerequisites and basic setup
- **[Architecture](./Architecture)** — Core system design, workflows, and component relationships
- **[Configuration Guide](./Configuration)** — Inventory, variables, defaults, and customization
- **[Playbooks](./Playbooks)** — Playbook structure, execution, and usage patterns
- **[Ansible Role Reference](./Ansible-Role-Reference)** — The `ans_dev_sandbox_role` deep dive
- **[Helper Scripts](./Helper-Scripts)** — Environment activation, playbook runner, and decryption tools
- **[Advanced Topics](./Advanced-Topics)** — Vault management, Docker containerization, and best practices
- **[Testing & Validation](./Testing-and-Validation)** — Linting, syntax checking, and dry-runs
- **[FAQ & Troubleshooting](./FAQ-and-Troubleshooting)** — Common issues and solutions
- **[File Reference](./File-Reference)** — Detailed explanation of each project file

---

##  Project Overview

**ans_dev_sandbox_playbook** is a demonstration Ansible playbook that showcases industry best practices for:
- Structuring Ansible projects for scalability
- Managing infrastructure as code (IaC)
- Secure variable handling with Ansible Vault
- Role development and integration
- Automated testing and validation
- Environment configuration and reproducibility

### Key Features

 **Well-Organized Structure** — Standard Ansible directory layout following community conventions  
 **Role Integration** — Demonstrates importing and using GitHub-hosted roles  
 **Security Best Practices** — Built-in support for Ansible Vault encryption  
 **Docker/Podman Support** — Containerized Ansible target for safe testing  
 **Helper Scripts** — Bash and Python utilities for common operations  
 **Comprehensive Documentation** — Extensive inline comments and per-directory READMEs  
 **Development-Ready** — Virtual environment setup and quick-start scripts  

---

##  Quick Start (30 seconds)

```bash
# Clone and navigate to the playbook directory
git clone https://github.com/briankearney/ans_dev_sandbox_playbook.git
cd ans_dev_sandbox_playbook

# Activate the sandbox environment
source ACTIVATE_SANDBOX_ENV.bash

# Install roles from requirements
ansible-galaxy install -r roles/requirements.yml --roles-path ./roles

# Run the sample playbook
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml
```

For detailed setup instructions, see the **[Getting Started](./Getting-Started)** guide.

---

##  Project Structure at a Glance

```
ans_dev_sandbox_playbook/
├── .github/                   # GitHub Actions CI/CD workflows
│   └── workflows/             # Automated testing workflows
├── defaults/                  # Default playbook variables
│   ├── main.yml               # Variable definitions
│   └── README.md              # Defaults documentation
├── inventory/                 # Ansible inventory
│   ├── main.yml               # Host and group definitions
│   └── README.md              # Inventory documentation
├── molecule/                  # Molecule testing scenarios
│   ├── default/               # Full test sequence with idempotence
│   ├── localhost-only/        # Localhost connection tests
│   └── with-linting/          # Linting scenario
├── playbooks/                 # Ansible playbooks
│   ├── sample_playbook.yml    # Example playbook using the role
│   └── README.md              # Playbook documentation
├── roles/                     # Ansible roles directory
│   └── requirements.yml       # Role dependencies (ansible-galaxy)
├── tests/                     # Unit tests for helper scripts
├── ACTIVATE_SANDBOX_ENV.bash  # Environment setup script
├── RUN_PLAYBOOK.bash          # Automated playbook runner
├── DECRYPT_VAULTED_ITEMS.py   # Vault decryption helper
├── containerfile              # Docker/Podman build definition
├── requirements.txt           # Python dependencies
└── README.md                  # Project README

Note: No ansible.cfg file — all configuration via environment variables
```

---

##  Typical Use Cases

| Use Case | Guide |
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
- **SEO-optimized** headings and sections for search engine visibility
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
3. **Use the helper scripts** — `ACTIVATE_SANDBOX_ENV.bash` and `RUN_PLAYBOOK.bash` streamline setup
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
