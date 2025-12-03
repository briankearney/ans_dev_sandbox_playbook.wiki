# Testing and Validation Guide

## Overview

This guide covers testing, validation, and verification practices for the **ans_dev_sandbox_playbook** project. Thorough testing ensures reliability, correctness, and maintainability of Ansible automation.

---

## Table of Contents

1. [Syntax Validation](#syntax-validation)
2. [Linting and Code Quality](#linting-and-code-quality)
3. [Molecule Testing](#molecule-testing)
4. [Unit Testing](#unit-testing)
5. [Dry-Run Testing](#dry-run-testing)
6. [Integration Testing](#integration-testing)
7. [GitHub Actions CI/CD](#github-actions-cicd)
8. [Debugging Techniques](#debugging-techniques)
9. [Test Scenarios](#test-scenarios)

---

## Syntax Validation

### Playbook Syntax Check

```bash
# Quick syntax validation
ansible-playbook playbooks/sample_playbook.yml --syntax-check

# Expected output on success:
# playbook: playbooks/sample_playbook.yml

# Output on syntax error:
# ERROR! Syntax Error while loading YAML
# expected <document start>, but found '<stream end>'
```

**When to use:**
- Before committing to version control
- In CI/CD pipelines
- After editing playbooks

### Inventory Syntax Check

```bash
# Validate inventory file
ansible-inventory -i inventory/main.yml --list

# Verify in YAML format
ansible-inventory -i inventory/main.yml --list --yaml

# Display graphical structure
ansible-inventory -i inventory/main.yml --graph
```

### YAML Syntax Validation

```bash
# Install yamllint (if not present)
pip install yamllint

# Validate all YAML files
yamllint defaults/main.yml inventory/main.yml playbooks/

# Check specific file
yamllint playbooks/sample_playbook.yml

# Sample output:
# playbooks/sample_playbook.yml
#   16:12 warning  too many spaces inside braces (braces)
#   17:1  error    trailing spaces (trailing-spaces)
```

**Configuration file:** `.yamllint` or `~/.config/yamllint/config`

```yaml
---
rules:
  braces:
    min-spaces-inside: 0
    max-spaces-inside: 0
  brackets:
    min-spaces-inside: 0
    max-spaces-inside: 0
  colons:
    max-spaces-after: 1
  commas:
    max-spaces-after: 1
  indentation:
    spaces: 2
  line-length:
    max: 120
  trailing-spaces: enable
```

---

## Linting and Code Quality

### Ansible-Lint

Professional-grade linting for Ansible code.

#### Installation

```bash
pip install ansible-lint
```

#### Basic Usage

```bash
# Lint entire role
ansible-lint .ansible/roles/ans_dev_sandbox_role/

# Lint specific file
ansible-lint playbooks/sample_playbook.yml

# Generate report
ansible-lint -p playbooks/sample_playbook.yml > lint_report.txt

# List all rules
ansible-lint --list-rules
```

#### Common Rules

| Rule ID | Rule Name | Description |
|---------|-----------|-------------|
| 301 | no-relative-imports | Don't use relative paths for imports |
| 302 | undefined-var-used | Variable is undefined |
| 303 | undefined-var-in-filter | Variable undefined in filter |
| 401 | mostly-empty-file | File contains mostly empty content |
| 405 | invalid-become-user | invalid become_user |
| 504 | syntax-error | Syntax error in YAML/Jinja2 |
| 602 | name-too-long | Task name exceeds 80 characters |
| 701 | meta-no-tags | meta file doesn't have tags |
| 705 | meta-incorrect-version | incorrect version in meta |

#### Configuration

Create `.ansible-lint` in project root:

```yaml
---
skip_rules:
  # Skip specific rules
  - '602'  # name-too-long (if names are intentionally long)
  - '401'  # mostly-empty-file
exclude_paths:
  - .git
  - .venv
  - __pycache__
```

### Code Quality Workflow

```bash
# 1. Check syntax
ansible-playbook playbooks/sample_playbook.yml --syntax-check

# 2. Lint YAML
yamllint playbooks/sample_playbook.yml

# 3. Lint Ansible
ansible-lint playbooks/sample_playbook.yml

# 4. If all pass, continue to testing
echo "All validation passed!"
```

---

## Molecule Testing

### Overview

**Molecule** is a testing framework designed to aid in the development and testing of Ansible roles and playbooks. This project includes three Molecule scenarios for comprehensive testing.

**Key Benefits:**
- Automated testing workflows
- Idempotence verification
- Multi-scenario testing
- CI/CD integration
- Repeatable test environments

### Prerequisites

```bash
# Activate sandbox environment (installs Molecule automatically)
source ACTIVATE_SANDBOX_ENV.bash

# Verify Molecule installation
molecule --version
```

### Test Scenarios

#### 1. Default Scenario (`molecule/default/`)

**Purpose:** Full test sequence with idempotence checking

**Test Phases:**
1. `dependency` — Install role dependencies via ansible-galaxy
2. `syntax` — Validate playbook syntax
3. `create` — Create test environment
4. `prepare` — Set up test prerequisites
5. `converge` — Execute the playbook
6. `idempotence` — Verify playbook is idempotent (no changes on second run)
7. `verify` — Run verification tasks
8. `cleanup` — Clean up test artifacts
9. `destroy` — Destroy test environment

**Usage:**
```bash
# Run full test sequence
molecule test -s default

# Run specific steps for debugging
molecule converge -s default         # Just run playbook
molecule verify -s default           # Just verify
molecule idempotence -s default      # Just check idempotence
```

**What it tests:**
- Role installation from GitHub
- Playbook execution
- Variable handling
- Idempotence (critical for Ansible best practices)
- System state validation

#### 2. Localhost-Only Scenario (`molecule/localhost-only/`)

**Purpose:** Validate localhost connection configuration

**Test Focus:**
- `ansible_connection: local` configuration
- `ansible_python_interpreter: auto_silent` detection
- Fact gathering on localhost
- Connection type validation

**Usage:**
```bash
molecule test -s localhost-only
```

#### 3. With-Linting Scenario (`molecule/with-linting/`)

**Purpose:** Testing scenario with linting validation

**Note:** Molecule ≥25 removed built-in lint command, so linting is now run separately.

**Usage:**
```bash
# Run the scenario
molecule test -s with-linting

# Run linting separately
yamllint .
ansible-lint playbooks/ molecule/
```

### Molecule Workflow

```mermaid
graph LR
    A[molecule test] --> B[dependency]
    B --> C[syntax]
    C --> D[create]
    D --> E[prepare]
    E --> F[converge]
    F --> G[idempotence]
    G --> H[verify]
    H --> I[cleanup]
    I --> J[destroy]
    
    style A fill:#e1f5ff
    style F fill:#c8e6c9
    style G fill:#fff3e0
    style H fill:#f3e5f5
    style J fill:#ffebee
```

### Step-by-Step Testing

For debugging and development, run Molecule steps individually:

```bash
# 1. Install dependencies
molecule dependency

# 2. Check syntax
molecule syntax

# 3. Create test environment
molecule create

# 4. Prepare environment
molecule prepare

# 5. Run the playbook
molecule converge

# 6. Check if playbook is idempotent
molecule idempotence

# 7. Run verification tests
molecule verify

# 8. View test environment
molecule list

# 9. Destroy when done
molecule destroy
```

### Configuration Files

#### molecule.yml

Defines the scenario configuration:

```yaml
---
dependency:
  name: galaxy
  options:
    requirements-file: roles/requirements.yml
driver:
  name: delegated
platforms:
  - name: instance
provisioner:
  name: ansible
  playbooks:
    converge: converge.yml
    prepare: prepare.yml
    verify: verify.yml
verifier:
  name: ansible
```

#### converge.yml

The playbook that Molecule executes:

```yaml
---
- name: Converge
  hosts: all
  gather_facts: false
  tasks:
    - name: Include playbook
      ansible.builtin.import_playbook: ../../playbooks/sample_playbook.yml
```

### Pytest-Testinfra Verifier

The project uses **pytest-testinfra** as the Molecule verifier instead of Ansible-based verification. This provides more flexible and powerful testing capabilities with Python.

#### Configuration

**molecule.yml verifier section:**
```yaml
verifier:
  name: testinfra
  options:
    v: 1  # Verbose output
  directory: ../default  # Location of test files
```

**pytest.ini configuration:**
```ini
[pytest]
testpaths = molecule
python_files = test_*.py
python_classes = Test*
python_functions = test_*

# Note: pytest-ansible is uninstalled to avoid plugin conflicts
# Both pytest-ansible and pytest-testinfra register --inventory option
```

#### Test File Structure

Test files follow pytest naming conventions:

```
molecule/
├── default/
│   ├── test_default.py          # Testinfra tests for default scenario
│   ├── converge.yml
│   └── molecule.yml
└── localhost-only/
    ├── test_localhost.py        # Testinfra tests for localhost scenario
    ├── converge.yml
    └── molecule.yml
```

#### Example Testinfra Test

```python
"""Testinfra verification tests for default scenario."""

import pytest


def test_python_interpreter_available(host):
    """Verify Python interpreter is available on target."""
    cmd = host.run("python3 --version")
    assert cmd.rc == 0
    assert "Python 3" in cmd.stdout


def test_ansible_is_functional(host):
    """Verify Ansible can execute commands."""
    cmd = host.run("ansible --version")
    assert cmd.rc == 0
    assert "ansible" in cmd.stdout.lower()


@pytest.mark.parametrize("path", ["/tmp", "/var/tmp"])
def test_temporary_directories_writable(host, path):
    """Verify temporary directories are writable."""
    test_file = f"{path}/test_write_{host.backend.get_hostname()}"
    cmd = host.run(f"touch {test_file} && rm {test_file}")
    assert cmd.rc == 0
```

#### Running Testinfra Tests

```bash
# Via Molecule (recommended)
molecule verify -s default

# Directly with pytest (for development)
pytest molecule/default/test_default.py -v

# With coverage
pytest molecule/default/test_default.py --cov

# Specific test
pytest molecule/default/test_default.py::test_python_interpreter_available -v
```

#### Plugin Conflict Resolution

**Issue:** The `pytest-ansible` and `pytest-testinfra` plugins conflict because both register the `--inventory` / `--ansible-inventory` argument.

**Solution:** The `ACTIVATE_SANDBOX_ENV.bash` script automatically uninstalls `pytest-ansible` after installing `ansible-dev-tools` since:
- We only need `pytest-testinfra` for Molecule verification
- `pytest-ansible` is not used in our test scenarios
- Removing it has no impact on Ansible functionality

**Manual verification:**
```bash
# Verify pytest-ansible is not installed
pip list | grep pytest-ansible  # Should return nothing

# Verify pytest-testinfra is installed
pip list | grep pytest-testinfra  # Should show version

# Test pytest works without conflicts
pytest --version  # Should succeed without errors
```

**If you encounter the conflict:**
```bash
# Error message you might see:
# argparse.ArgumentError: argument --inventory/--ansible-inventory: 
# conflicting option string: --ansible-inventory

# Fix it:
pip uninstall -y pytest-ansible
molecule verify -s default  # Should now work
```

See [FAQ and Troubleshooting](./FAQ-and-Troubleshooting#issue-molecule-verify-fails-with-argparseerror) for more details.

---

### Molecule in CI/CD

The project includes automated Molecule testing via GitHub Actions:

```bash
# See workflow configuration
cat .github/workflows/molecule.yml

# Matrix testing across:
# - Python 3.10–3.14
# - All three scenarios (default, localhost-only, with-linting)
```

### Troubleshooting Molecule

**Issue:** `molecule: command not found`
```bash
# Solution: Activate environment
source ACTIVATE_SANDBOX_ENV.bash
molecule --version
```

**Issue:** Role not found during dependency phase
```bash
# Solution: Check roles/requirements.yml
cat roles/requirements.yml

# Force role installation
ansible-galaxy install -r roles/requirements.yml --roles-path roles --force
```

**Issue:** Idempotence test fails
```bash
# Solution: Check for non-idempotent tasks
# Tasks should not change on second run
# Common causes:
# - command/shell without changed_when
# - Missing creates parameter on file tasks
# - Time-based or random values
```

### Best Practices

1. **Always test idempotence** - Run `molecule test` not just `molecule converge`
2. **Use verify.yml** - Add assertions to verify expected state
3. **Test multiple scenarios** - Don't rely on just one scenario
4. **Run locally before pushing** - Catch issues before CI/CD
5. **Keep scenarios simple** - Each scenario should test one aspect

---

## Unit Testing

### Bash Script Tests

The project includes comprehensive unit tests for helper scripts.

#### test_activate_sandbox_env.bash

**Tests:**
- Python version selection (newest < 3.14)
- Directory resolution with symlinks
- Virtual environment creation
- Environment variable configuration

**Usage:**
```bash
bash tests/test_activate_sandbox_env.bash

# Expected output:
# ✓ Test 1: Python version selection
# ✓ Test 2: Directory resolution
# ✓ Test 3: Environment setup
# All tests passed!
```

#### test_run_playbook.bash

**Tests:**
- Playbook execution workflow
- Container management
- SSH key generation
- Error handling

**Usage:**
```bash
bash tests/test_run_playbook.bash
```

### Python Unit Tests

#### test_DECRYPT_VAULTED_ITEMS.py

**Tests:**
- Vault content extraction from YAML files
- Vault decryption (mocked)
- Base64 decoding functionality
- Output formatting with/without syntax highlighting

**Usage:**
```bash
# Run all tests
python3 -m unittest test_DECRYPT_VAULTED_ITEMS.py

# Run with verbose output
python3 -m unittest -v test_DECRYPT_VAULTED_ITEMS.py

# Expected output:
# test_base64_decode ... ok
# test_extract_vault_content ... ok
# test_vault_decrypt ... ok
# ----------------------------------------------------------------------
# Ran 3 tests in 0.012s
# OK
```

---

## Dry-Run Testing

### Check Mode (Dry-Run)

Preview changes without applying them:

```bash
# Standard playbook run
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --check --diff

# Flags explained:
# --check      Don't make changes
# --diff       Show what would change
```

**Output example:**
```
PLAY [Apply ans_dev_sandbox_role to localhost]

TASK [Include Clone Task]
ok: [localhost]

TASK [Create Temporary Directory]
ok: [localhost] => changed=false

TASK [Clone GitHub Repository]
ok: [localhost] => changed=false
```

### Check Mode Limitations

Some modules work differently or not at all in check mode:

```yaml
# Modules that register accurate results in check mode:
- ansible.builtin.copy
- ansible.builtin.file
- ansible.builtin.template
- ansible.builtin.service
- ansible.builtin.package

# Modules that may not work in check mode:
- ansible.builtin.command  # Can't verify if it would actually run
- ansible.builtin.shell    # Can't verify if it would actually run
- custom modules           # Depends on implementation
```

### Pre-Check Strategy

```yaml
# In playbook, add validation task
- name: Validate configuration before applying
  block:
    - name: Check template syntax
      template:
        src: config.j2
        dest: /tmp/test_config
        validate: 'nginx -t -c %s'  # Validate nginx syntax
  rescue:
    - name: Validation failed
      fail:
        msg: "Configuration validation failed"
```

---

## GitHub Actions CI/CD

### Overview

The project includes automated testing via GitHub Actions with two workflows that run on every push and pull request.

### Workflow 1: Molecule Tests

**File:** `.github/workflows/molecule.yml`

**Purpose:** Run Molecule tests across multiple Python versions and scenarios

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop`  
- Manual workflow dispatch

**Test Matrix:**
```yaml
python-version: ["3.10", "3.11", "3.12", "3.13", "3.14"]
scenario: [default, localhost-only, with-linting]
```

**Total Test Combinations:** 15 (5 Python versions × 3 scenarios)

**Workflow Steps:**
1. Checkout repository code
2. Set up Python (specified version)
3. Install dependencies from `requirements.txt`
4. Create vault password file
5. Display versions (Python, Ansible, Molecule)
6. Run Molecule test for specified scenario
7. Upload test logs on failure

**View Results:**
```bash
# Check status badges in README.md
# Visit: https://github.com/briankearney/ans_dev_sandbox_playbook/actions
```

**Sample Configuration:**
```yaml
name: Molecule Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  workflow_dispatch:

jobs:
  molecule:
    name: Molecule Test - ${{ matrix.scenario }} (Python ${{ matrix.python-version }})
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.10", "3.11", "3.12", "3.13", "3.14"]
        scenario: [default, localhost-only, with-linting]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Run Molecule tests
        run: molecule test -s ${{ matrix.scenario }}
```

### Workflow 2: Unit Tests

**File:** `.github/workflows/unit-tests.yml`

**Purpose:** Run unit tests for Bash and Python helper scripts

**Jobs:**

#### Job 1: Bash Script Tests
- Tests `ACTIVATE_SANDBOX_ENV.bash`
- Tests `RUN_PLAYBOOK.bash`
- Runs across Python 3.10–3.14

#### Job 2: Python Script Tests
- Tests `DECRYPT_VAULTED_ITEMS.py`
- Unit tests with Python's unittest framework
- Runs across Python 3.10, 3.11, 3.12

**Total Test Combinations:** 10 (5 Python versions × 2 test suites)

**Sample Configuration:**
```yaml
name: Unit Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  bash-tests:
    name: Bash Script Tests (Python ${{ matrix.python-version }})
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12", "3.13", "3.14"]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      
      - name: Run Bash tests
        run: |
          bash tests/test_activate_sandbox_env.bash
          bash tests/test_run_playbook.bash
  
  python-tests:
    name: Python Unit Tests (Python ${{ matrix.python-version }})
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12", "3.13", "3.14"]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Run Python unit tests
        run: python3 -m unittest -v test_DECRYPT_VAULTED_ITEMS.py
```

### CI/CD Best Practices

1. **Matrix Testing**
  - Tests across Python 3.10–3.14
   - Ensures compatibility with multiple Python versions
   - Catches version-specific issues early

2. **Fail-Fast Strategy**
   - Set to `false` to run all matrix combinations
   - Provides complete picture of test failures
   - Don't stop on first failure

3. **Caching**
   - Pip cache enabled for faster workflow runs
   - Reduces workflow execution time
   - Saves GitHub Actions minutes

4. **Artifact Upload**
   - Test logs uploaded on failure
   - Helps debug CI/CD issues
   - Retained for 90 days by default

### Viewing CI/CD Results

```bash
# 1. Visit GitHub Actions tab
https://github.com/briankearney/ans_dev_sandbox_playbook/actions

# 2. Check README badges for quick status
# Badges show: passing, failing, or unknown

# 3. Click on specific workflow run for details

# 4. Download artifacts if tests failed
```

### Running Locally Before Push

```bash
# Run the same tests locally before pushing

# 1. Activate environment
source ACTIVATE_SANDBOX_ENV.bash

# 2. Run Molecule tests
molecule test -s default
molecule test -s localhost-only
molecule test -s with-linting

# 3. Run unit tests
bash tests/test_activate_sandbox_env.bash
bash tests/test_run_playbook.bash
python3 -m unittest -v test_DECRYPT_VAULTED_ITEMS.py

# 4. Run linting
yamllint .
ansible-lint playbooks/ molecule/
```

---

## Integration Testing

### Full Test Run

```bash
# 1. Build everything from scratch (most thorough test)
./RUN_PLAYBOOK.bash

# 2. Or manual steps
source ACTIVATE_SANDBOX_ENV.bash
ansible-galaxy install -r roles/requirements.yml --roles-path ./roles
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -v

# 3. Verify results
echo $?  # Check exit code (0 = success)
grep -i error ansible.log  # Check for errors in log
```

### Test Multiple Scenarios

```bash
# Test 1: Run with default variables
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

# Test 2: Run with custom repository
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "git_repo_url=https://github.com/other/repo"

# Test 3: Run with check mode
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --check

# Test 4: Run verbose with debugging
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvvv

# Test 5: Run in production mode (if applicable)
ansible-playbook -i inventory/production/ playbooks/sample_playbook.yml
```

### Container Target Testing

```bash
# Test 1: Build and run container
./RUN_PLAYBOOK.bash

# Test 2: SSH to container to verify
ssh -i ssh_keys/ansible_target -p 2222 root@localhost

# Test 3: Check running processes
ssh -i ssh_keys/ansible_target -p 2222 root@localhost "ps aux"

# Test 4: Verify cloned repository
ssh -i ssh_keys/ansible_target -p 2222 root@localhost \
  "find /tmp -name 'ans_dev_sandbox_role' -type d"

# Test 5: Cleanup
docker stop ansible_target  # or: podman stop
```

### Test Coverage Matrix

| Test | Scenario | Command | Expected Result |
|------|----------|---------|-----------------|
| Syntax | YAML validity | `--syntax-check` | No errors |
| Lint | Code quality | `ansible-lint` | 0 violations |
| Dry-Run | Changes preview | `--check --diff` | No errors, preview changes |
| Full Run | Full execution | No flags | Success, proper output |
| Role Test | Role in isolation | Include role in playbook | Role executes correctly |
| Container | Isolated target | `./RUN_PLAYBOOK.bash` | Container setup and playbook runs |
| Variables | Variable resolution | Different `-e` values | Correct values used |
| Vault | Secret handling | `--ask-vault-pass` | Secrets decrypted correctly |

---

## Debugging Techniques

### Verbose Output Levels

```bash
# Standard output (limited info)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

# Verbose (show task details)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -v

# Very verbose (show Ansible internals)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vv

# Very very verbose (show connection details)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvv

# Maximum verbosity (debug everything)
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -vvvv
```

### Debug Module

```yaml
# Display variable value
- debug:
    var: my_variable

# Display custom message
- debug:
    msg: "Value is {{ my_variable }}"

# Display all variables (verbose output)
- debug:
    var: hostvars[inventory_hostname]
    verbosity: 2

# Conditional debug
- debug:
    msg: "Debug message"
    verbosity: 1
  when: debug_mode is defined
```

### Task Execution Control

```bash
# Start from specific task
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --start-at-task "Task Name"

# Step through tasks with confirmation
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --step

# Run only specific tags
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --tags "debug,test"

# Skip specific tags
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  --skip-tags "production"
```

### Debugging Playbook Variables

```yaml
# Display all available variables
- debug:
    var: vars

# Display all facts
- debug:
    var: ansible_facts

# Display group variables
- debug:
    var: group_vars

# Display host variables
- debug:
    var: hostvars[inventory_hostname]

# Search for variable by name
- debug:
    msg: "{{ lookup('vars', 'my_variable') }}"
```

### Logging and Output

```bash
# Enable detailed logging
export ANSIBLE_DEBUG=True

# Set log file (already set by ACTIVATE_SANDBOX_ENV.bash)
export ANSIBLE_LOG_PATH=./ansible.log

# View logs
tail -f ansible.log

# Save full output
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml > playbook_output.log 2>&1
```

---

## Test Scenarios

### Scenario 1: Basic Playbook Test

**Objective:** Verify playbook runs without errors

```bash
#!/bin/bash
set -e

echo "Running basic playbook test..."
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml

if [ $? -eq 0 ]; then
    echo " Playbook test passed"
else
    echo " Playbook test failed"
    exit 1
fi
```

### Scenario 2: Variable Override Test

**Objective:** Verify variables can be overridden from command line

```bash
#!/bin/bash
set -e

echo "Testing variable override..."

# Test 1: Custom repository
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "git_repo_url=https://github.com/test/repo" \
  --check

# Test 2: Verify repository was used
REPO_URL=$(ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "git_repo_url=https://github.com/test/repo" \
  -e 'ansible_verbosity=2' \
  --check 2>&1 | grep git_repo_url)

if [[ $REPO_URL == *"test/repo"* ]]; then
    echo " Variable override test passed"
else
    echo " Variable override test failed"
    exit 1
fi
```

### Scenario 3: Role Execution Test

**Objective:** Verify role executes all tasks correctly

```bash
#!/bin/bash
set -e

echo "Testing role execution..."

# Run playbook and capture output
OUTPUT=$(ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml -v 2>&1)

# Check for required task names
REQUIRED_TASKS=(
    "Create Temporary Directory"
    "Clone GitHub Repository"
    "List Cloned Files"
    "Display Files Found"
)

for task in "${REQUIRED_TASKS[@]}"; do
    if echo "$OUTPUT" | grep -q "$task"; then
        echo " Found task: $task"
    else
        echo " Missing task: $task"
        exit 1
    fi
done

echo " All required tasks executed"
```

### Scenario 4: Error Handling Test

**Objective:** Verify errors are handled gracefully

```bash
#!/bin/bash

echo "Testing error handling..."

# Test 1: Invalid inventory
ansible-playbook -i /nonexistent/inventory.yml playbooks/sample_playbook.yml 2>&1 | \
    grep -q "Unable to parse" && echo " Handles invalid inventory" || exit 1

# Test 2: Syntax error
echo "- name: Bad play" > /tmp/bad.yml  # Missing required fields
ansible-playbook /tmp/bad.yml --syntax-check 2>&1 | \
    grep -q "ERROR" && echo " Detects syntax errors" || exit 1

# Test 3: Missing role
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "missing_role_test=true" 2>&1 | \
    grep -i "error\|failed" | wc -l > /dev/null && \
    echo " Handles missing resources" || exit 1
```

### Scenario 5: Container Integration Test

**Objective:** Verify container-based execution works

```bash
#!/bin/bash
set -e

echo "Testing container integration..."

# Test 1: Build container
docker build -f containerfile -t ansible_target:test . || \
    podman build -f containerfile -t ansible_target:test .
echo " Container builds successfully"

# Test 2: Run container
CONTAINER_ID=$(docker run -d -p 2223:22 ansible_target:test || \
               podman run -d -p 2223:22 ansible_target:test)
echo " Container starts successfully: $CONTAINER_ID"

# Test 3: Wait for SSH
sleep 5
if nc -z localhost 2223; then
    echo " Container SSH port is open"
else
    echo " SSH port not responding"
    exit 1
fi

# Test 4: Cleanup
docker stop $CONTAINER_ID || podman stop $CONTAINER_ID
echo " Container cleanup successful"
```

---

## Automated Testing (CI/CD)

### GitHub Actions Example

Create `.github/workflows/test.yml`:

```yaml
name: Ansible Playbook Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install Ansible
        run: pip install ansible ansible-lint yamllint
      
      - name: Syntax check
        run: ansible-playbook playbooks/sample_playbook.yml --syntax-check
      
      - name: Lint YAML
        run: yamllint defaults/ inventory/ playbooks/
      
      - name: Lint Ansible
        run: ansible-lint playbooks/
      
      - name: Dry-run playbook
        run: ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml --check
```

---

## Test Checklist

Before committing or deploying:

- [ ] Syntax check passes
- [ ] YAML linting passes
- [ ] Ansible linting passes
- [ ] Dry-run shows expected changes
- [ ] Full playbook run succeeds
- [ ] Variable overrides work
- [ ] Vault decryption works (if using Vault)
- [ ] Role tasks execute correctly
- [ ] Container target works (if using)
- [ ] Error handling functions
- [ ] Documentation updated
- [ ] No hardcoded secrets
- [ ] All variables documented
- [ ] Code follows conventions

---

## Next Steps

- **Troubleshoot Issues:** See [FAQ & Troubleshooting](./FAQ-and-Troubleshooting)
- **Reference Files:** Check [File Reference](./File-Reference)
- **Review Architecture:** Read [Architecture Guide](./Architecture)

---

**Previous Page:** [Advanced Topics](./Advanced-Topics)  
**Next Page:** [FAQ & Troubleshooting](./FAQ-and-Troubleshooting)

*Last Updated: November 2024*
