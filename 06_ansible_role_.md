# Chapter 6: Ansible Role

In [Chapter 5: Ansible Playbook](05_ansible_playbook_.md), you learned that a playbook is like a recipe book, containing a series of instructions (plays and tasks) for Ansible to execute on your target machines. You might have noticed a special section in our `sample_playbook.yml` that looked like this:

```yaml
  roles:
    - role: ans_dev_sandbox_role
```

This simple line is incredibly powerful! It's how our playbook includes an **Ansible Role**.

Imagine you're building a complex LEGO castle. You could try to build every single wall, tower, and arch from scratch, piece by piece, every time. Or, wouldn't it be much easier if you had pre-designed, self-contained sections—like a "Wall Section Module" or a "Drawbridge Kit"—that you could just snap into your main castle design?

This "pre-designed, self-contained section" is exactly what an **Ansible Role** is for your automation projects!

## What Problem Does It Solve?

As your automation tasks grow, playbooks can become long and complex. You might find yourself writing the same set of tasks (e.g., "install a web server," "configure SSH," "set up firewall rules") in multiple playbooks, or even needing to repeat them for different parts of the same playbook. This leads to:

*   **Repetition:** Copy-pasting tasks is inefficient and error-prone.
*   **Disorganization:** Long playbooks become hard to read, maintain, and understand.
*   **Difficulty in Sharing:** It's tough to share just a part of your automation with others.

An **Ansible Role** solves these problems by providing:

1.  **Reusability:** Package a set of related tasks, variables, and other files into a single, reusable unit.
2.  **Organization:** Structure your automation logic in a clear, standardized directory layout.
3.  **Shareability:** Easily share complex automation with other team members or even the entire Ansible community.

In our `ans_dev_sandbox_playbook` project, we consume an external role called `ans_dev_sandbox_role`. This role contains the tasks we want to apply to our `localhost` and `ansible_target` container, demonstrating how to incorporate pre-built, external automation into your projects.

## Key Concepts

Let's break down the main ideas behind an Ansible Role.

### 1. What is an Ansible Role?

An Ansible Role is a self-contained, structured directory that bundles together all the necessary content (tasks, variables, templates, files, handlers, etc.) to achieve a specific goal. It's like a mini-project within your larger Ansible project.

*   **Analogy:** Think of a well-organized recipe for a specific dish, like "Chicken Stir-Fry." It doesn't just list ingredients; it includes steps for preparing the chicken, chopping vegetables, making the sauce, and cooking everything. All these related instructions are together, making it a complete, independent unit.
*   **Why it's important:** Roles allow you to break down complex automation into smaller, manageable, and reusable pieces. When your playbook "calls" a role, Ansible knows to execute everything defined within that role.

### 2. Standard Role Structure (Simplified)

Ansible roles follow a specific directory structure. This standardization helps everyone understand where to find different parts of the role. While a role can have many subdirectories, here are the most common ones:

| Directory       | Purpose                                                    | Analogy                                   |
| :-------------- | :--------------------------------------------------------- | :---------------------------------------- |
| `tasks/`        | Contains the main automation steps (Ansible tasks).        | The "Instructions" section of your recipe. |
| `vars/`         | Defines variables specific to this role.                   | "Specific Ingredient Amounts."            |
| `defaults/`     | Sets default values for variables that can be overridden.  | "Recommended Ingredient Amounts."         |
| `handlers/`     | Actions to be triggered by tasks (e.g., restart a service). | "Things to do AFTER cooking."             |
| `templates/`    | Files with placeholders that Ansible fills in.             | "Pre-printed recipe cards."               |
| `files/`        | Static files to be copied to target machines.              | "Pre-packaged ingredients."               |

*   **Why it's important:** When you look at an Ansible role, you immediately know where to find its tasks, variables, or files, making it much easier to understand and use.

### 3. Consuming (Using) a Role in a Playbook

To use an Ansible Role, you simply reference it in the `roles:` section of your [Ansible Playbook](05_ansible_playbook_.md). Ansible will then find the role (either locally or download it) and execute its main tasks.

*   **Analogy:** Your main castle blueprint (playbook) says: "At this spot, insert the 'Tower Kit' (role)." You don't need to know every single LEGO brick inside the Tower Kit; you just know to use the kit.
*   **Why it's important:** This keeps your playbooks clean and focused on *what* roles to apply, rather than *how* each role works internally.

## How to Use Ansible Roles in This Project

In `ans_dev_sandbox_playbook`, using an Ansible Role involves two main steps:

1.  **Defining the Role Source:** Telling Ansible *where* to get the role (if it's not local). This is done in `roles/requirements.yml`.
2.  **Calling the Role in a Playbook:** Including the role in your `playbooks/sample_playbook.yml`.

### Step 1: Defining Role Sources (`roles/requirements.yml`)

Our project uses an external role hosted on GitHub: `briankearney/ans_dev_sandbox_role`. We tell Ansible how to find and install this role using a `requirements.yml` file.

```yaml
# File: roles/requirements.yml
---
- src: https://github.com/briankearney/ans_dev_sandbox_role
  scm: git
  name: ans_dev_sandbox_role
  version: main
...
```

*   **Explanation:**
    *   `- src: https://github.com/briankearney/ans_dev_sandbox_role`: This is the URL where the role's source code can be found.
    *   `scm: git`: Specifies that the source control management system is Git.
    *   `name: ans_dev_sandbox_role`: This is the local name you'll use to refer to the role in your playbooks.
    *   `version: main`: Tells Ansible to download the `main` branch of the Git repository.

The `RUN_PLAYBOOK.bash` script then uses `ansible-galaxy install -r roles/requirements.yml` to download this role into the `roles/` directory of our project, making it available for our playbooks.

### Step 2: Calling the Role in the Playbook (`playbooks/sample_playbook.yml`)

Once the role is installed, you can include it in your playbook. Our `playbooks/sample_playbook.yml` does this directly:

```yaml
# File: playbooks/sample_playbook.yml (simplified)
---
- name: Apply ans_dev_sandbox_role to localhost
  hosts: all
  gather_facts: false

  vars:
    sample_message: "Hello from sample playbook"

  roles: # This is where you include roles
    - role: ans_dev_sandbox_role # Referencing the role by its 'name'

  # ... other parts of the playbook ...
```

*   **Explanation:**
    *   `roles:`: This is the section where you list the roles you want to include in this play.
    *   `- role: ans_dev_sandbox_role`: This line instructs Ansible to execute the tasks (and any other components) defined within the `ans_dev_sandbox_role`. Ansible looks for a directory named `ans_dev_sandbox_role` in the paths specified by `ANSIBLE_ROLES_PATH` (which is set to `./roles` by `ACTIVATE_SANDBOX_ENV.bash`).

### Running the Project

To see the `ans_dev_sandbox_role` in action, you simply run the main wrapper script:

1.  **Ensure your sandbox environment is active:**
    ```bash
    source ACTIVATE_SANDBOX_ENV.bash
    ```
2.  **Run the wrapper script from the project root:**
    ```bash
    ./RUN_PLAYBOOK.bash
    ```

When `RUN_PLAYBOOK.bash` executes, it will first install the `ans_dev_sandbox_role` (if it's not already there) and then run `playbooks/sample_playbook.yml`. You'll see output from the role's tasks, like the debug message:

```
# (Output from RUN_PLAYBOOK.bash, simplified to show playbook part)
Installing ansible.posix collection...
...
Running playbook...

PLAY [Apply ans_dev_sandbox_role to localhost] *********************************

TASK [ans_dev_sandbox_role : Debug sample_message] *****************************
ok: [localhost] => {
    "msg": "Hello from sample playbook"
}
ok: [ansible_target] => {
    "msg": "Hello from sample playbook"
}
# ... more tasks from the playbook or role ...
```

*   **Explanation:** Notice the `TASK [ans_dev_sandbox_role : Debug sample_message]` line. The `ans_dev_sandbox_role :` part indicates that this task is coming from our included role, not directly from the main playbook. It executes the debug message on both our `localhost` and `ansible_target` hosts.

## Under the Hood: How Roles Are Integrated

Let's trace how the `ans_dev_sandbox_role` is handled, from installation to execution, when you run `RUN_PLAYBOOK.bash`.

### Step-by-Step Walkthrough

```mermaid
sequenceDiagram
    participant User
    participant Wrapper as RUN_PLAYBOOK.bash
    participant AnsibleGalaxy as ansible-galaxy
    participant GitRepo as GitHub.com/ans_dev_sandbox_role
    participant LocalRolesDir as roles/ans_dev_sandbox_role
    participant Ansible as Ansible Engine
    participant Playbook as playbooks/sample_playbook.yml
    participant Targets as localhost & ansible_target

    User->>Wrapper: ./RUN_PLAYBOOK.bash
    Note over Wrapper: Prepares environment, SSH keys, container, etc.
    Wrapper->>Wrapper: Calls setup_roles()
    Wrapper->>AnsibleGalaxy: "Install roles from roles/requirements.yml"
    AnsibleGalaxy->>GitRepo: Downloads ans_dev_sandbox_role
    GitRepo-->>AnsibleGalaxy: Role content
    AnsibleGalaxy->>LocalRolesDir: Saves role files
    LocalRolesDir-->>Wrapper: Role is now installed locally
    Wrapper->>Ansible: "Run playbook/sample_playbook.yml"
    Ansible->>Playbook: Reads playbook
    Playbook->>Ansible: "Apply role: ans_dev_sandbox_role"
    Ansible->>LocalRolesDir: Finds the installed role
    LocalRolesDir-->>Ansible: Provides role's tasks
    Ansible->>Targets: Executes tasks from the role
    Targets-->>Ansible: Returns task results
    Ansible-->>Wrapper: Playbook execution complete
    Wrapper-->>User: Displays output
```

### Diving into the Code: `RUN_PLAYBOOK.bash` (setup_roles function)

The `RUN_PLAYBOOK.bash` script is responsible for installing the role. Let's look at the simplified `setup_roles` function.

```bash
# File: RUN_PLAYBOOK.bash (simplified setup_roles)
setup_roles() {
    # Check if 'roles' directory is present
    [[ ! -d roles ]] && {
        echo "roles/ directory not present — skipping role check"
        return 0
    }
    
    # Check if any roles are already installed in 'roles/'
    local role_count
    role_count=$(find roles -mindepth 1 -maxdepth 1 \( -type l -o -type d \) | wc -l)
    
    [[ $role_count -gt 0 ]] && return 0 # If roles are there, do nothing

    # If no roles are found, and requirements.yml exists, install them
    if [[ -f roles/requirements.yml ]]; then
        echo "No roles found in roles/ — installing from roles/requirements.yml"
        ansible-galaxy install --role-file roles/requirements.yml # Installs roles!
    else
        echo "No roles found and roles/requirements.yml missing — skipping role install"
    fi
}
```

*   **Explanation:**
    *   The script first checks if the `roles/` directory exists and if it already contains any roles. If roles are already present, it skips the installation to save time.
    *   If no roles are found but `roles/requirements.yml` exists, it proceeds to install.
    *   `ansible-galaxy install --role-file roles/requirements.yml`: This is the key command! It reads `roles/requirements.yml` and downloads the specified `ans_dev_sandbox_role` (from GitHub in our case) into the `./roles` directory. This makes the role available for the subsequent `ansible-playbook` command.

### Diving into the Code: `playbooks/sample_playbook.yml` (roles section)

After `setup_roles` installs the role, the `ansible-playbook` command runs, reading our `sample_playbook.yml`.

```yaml
# File: playbooks/sample_playbook.yml (focus on roles section)
---
- name: Apply ans_dev_sandbox_role to localhost
  hosts: all
  gather_facts: false

  # ... other play settings ...

  roles: # This tells Ansible to include a role
    - role: ans_dev_sandbox_role # The name of the role to run
...
```

*   **Explanation:** When Ansible processes this play, it encounters the `roles:` directive. It then looks for a directory named `ans_dev_sandbox_role` within the `ANSIBLE_ROLES_PATH` (which is set to `./roles` in our environment). Once found, it executes the tasks defined within that role's `tasks/main.yml` file, along with any other components the role might contain.

## Conclusion

Ansible Roles are essential for creating organized, reusable, and maintainable automation. You've learned that a role is a self-contained unit of Ansible content, structured in a standard way, that can be easily included in your playbooks. In `ans_dev_sandbox_playbook`, the `RUN_PLAYBOOK.bash` script first uses `roles/requirements.yml` to install the `ans_dev_sandbox_role` and then the `playbooks/sample_playbook.yml` consumes it, demonstrating how to leverage external, pre-built automation.

Now that we understand how to organize tasks into roles, let's look at how we can make our roles and playbooks flexible and dynamic using variables.

[Next Chapter: Ansible Variables](07_ansible_variables_.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/README.md), [[2]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/RUN_PLAYBOOK.bash), [[3]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/playbooks/README.md), [[4]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/playbooks/sample_playbook.yml), [[5]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/roles/requirements.yml)</sup></sub>