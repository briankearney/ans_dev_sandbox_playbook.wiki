# Testing and Validation Guide

## Overview

This guide covers testing, validation, and verification practices for the **ans_dev_sandbox_playbook** project. Thorough testing ensures reliability, correctness, and maintainability of Ansible automation.

---

## Table of Contents

1. [Syntax Validation](#syntax-validation)
2. [Linting and Code Quality](#linting-and-code-quality)
3. [Dry-Run Testing](#dry-run-testing)
4. [Integration Testing](#integration-testing)
5. [Debugging Techniques](#debugging-techniques)
6. [Test Scenarios](#test-scenarios)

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
ansible-inventory -i inventory/main.yml --yaml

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
ansible-lint -f parsable playbooks/sample_playbook.yml > lint_report.txt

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

# Set log file
export ANSIBLE_LOG_PATH=./debug.log

# Or in ansible.cfg
[defaults]
log_path = ./ansible.log
debug = true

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
    echo "✓ Playbook test passed"
else
    echo "✗ Playbook test failed"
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
    echo "✓ Variable override test passed"
else
    echo "✗ Variable override test failed"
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
        echo "✓ Found task: $task"
    else
        echo "✗ Missing task: $task"
        exit 1
    fi
done

echo "✓ All required tasks executed"
```

### Scenario 4: Error Handling Test

**Objective:** Verify errors are handled gracefully

```bash
#!/bin/bash

echo "Testing error handling..."

# Test 1: Invalid inventory
ansible-playbook -i /nonexistent/inventory.yml playbooks/sample_playbook.yml 2>&1 | \
    grep -q "Unable to parse" && echo "✓ Handles invalid inventory" || exit 1

# Test 2: Syntax error
echo "- name: Bad play" > /tmp/bad.yml  # Missing required fields
ansible-playbook /tmp/bad.yml --syntax-check 2>&1 | \
    grep -q "ERROR" && echo "✓ Detects syntax errors" || exit 1

# Test 3: Missing role
ansible-playbook -i inventory/main.yml playbooks/sample_playbook.yml \
  -e "missing_role_test=true" 2>&1 | \
    grep -i "error\|failed" | wc -l > /dev/null && \
    echo "✓ Handles missing resources" || exit 1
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
echo "✓ Container builds successfully"

# Test 2: Run container
CONTAINER_ID=$(docker run -d -p 2223:22 ansible_target:test || \
               podman run -d -p 2223:22 ansible_target:test)
echo "✓ Container starts successfully: $CONTAINER_ID"

# Test 3: Wait for SSH
sleep 5
if nc -z localhost 2223; then
    echo "✓ Container SSH port is open"
else
    echo "✗ SSH port not responding"
    exit 1
fi

# Test 4: Cleanup
docker stop $CONTAINER_ID || podman stop $CONTAINER_ID
echo "✓ Container cleanup successful"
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
