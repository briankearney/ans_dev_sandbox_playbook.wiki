# Chapter 7: Ansible Variables

In [Chapter 6: Ansible Role](06_ansible_role_.md), you learned how to organize your automation tasks into reusable `roles`. Roles are great for structuring your code, but what if you want to use the *same role* in different situations, but with slightly different settings or messages? For example, perhaps you want a different "welcome message" when deploying to a development environment versus a production environment.

Imagine you have a cookie recipe. The recipe itself (your Ansible playbook or role) is largely the same: mix flour, sugar, eggs. But what if you want to make chocolate chip cookies sometimes, and oatmeal raisin cookies other times? You don't want to rewrite the whole recipe! Instead, you'd have a **placeholder** in your recipe for "flavouring," and then you'd provide "chocolate chips" or "oatmeal and raisins" as the actual value for that placeholder.

This "placeholder" concept is exactly what **Ansible Variables** are for your automation projects!

## What Problem Does It Solve?

When you write Ansible playbooks and roles, you'll often encounter values that need to change depending on *where* or *when* your automation runs. Hardcoding these values directly into your tasks makes your automation rigid and difficult to adapt.

Ansible Variables solve this by providing:

1.  **Flexibility:** Easily change configuration values (like server names, file paths, messages, ports, etc.) without modifying the core playbook or role logic.
2.  **Reusability:** Make your playbooks and roles truly generic, allowing them to be applied to many different scenarios.
3.  **Customization:** Tailor automation behavior for specific environments, hosts, or user preferences.

In our `ans_dev_sandbox_playbook` project, we'll see how a simple variable called `sample_message` allows us to customize the message printed by our playbook and role.

## Key Concepts

Let's break down the main ideas behind Ansible Variables.

### 1. What are Variables?

Ansible variables are essentially named placeholders that store values. Think of them like "settings" that you can adjust. When Ansible runs, it replaces the variable's name with its actual value.

*   **Analogy:** Imagine a form you need to fill out. The labels like "Name:", "Address:", "City:" are the variable *names*. The information you write in the blank spaces (`John Doe`, `123 Main St`, `Anytown`) are the variable *values*.
*   **Why it's important:** They make your automation dynamic. Instead of writing `msg: "Hello from sample playbook"` directly in a task, you write `msg: "{{ sample_message }}"`. Now, you can change the value of `sample_message` without touching the task itself.

### 2. How to Define Variables (Simple Ways)

Variables can be defined in many places, and Ansible has a specific order of precedence (which values override others). For this beginner chapter, we'll focus on two common, simple places:

#### a) In a Playbook (`vars:` block)

You can define variables directly within a playbook, specifically in a `vars:` block inside a play. These variables are local to that specific play and any roles it calls.

*   **Analogy:** This is like writing a specific note at the *top of your recipe* saying, "For *this* batch of cookies, the 'flavouring' is 'chocolate chips'." This overrides any general default flavouring.
*   **Example from `sample_playbook.yml`:**
    ```yaml
    # ...
    - name: Apply ans_dev_sandbox_role to localhost
      hosts: all
      # ...
      vars:
        sample_message: "Custom message from playbook" # Defined here
      # ...
    ```

#### b) In a Role's `defaults/main.yml`

Roles can come with their own default variable values. These are defined in a file usually found at `roles/your_role_name/defaults/main.yml`. These are the "fallback" values that are used if no other, higher-precedence variable definition (like a playbook's `vars:` block) is provided.

*   **Analogy:** This is like a general recommendation in your cookie recipe that says, "If not specified, the 'flavouring' is 'sugar cookies'."
*   **Example from `ans_dev_sandbox_role/defaults/main.yml` (simplified):**
    ```yaml
    # ...
    sample_message: "Hello from role defaults" # Default value
    # ...
    ```

### 3. How to Use Variables

Once a variable is defined, you use a special syntax to reference it within your playbooks, tasks, or templates: `{{ variable_name }}`. This is called **Jinja2 templating**, and it's how Ansible knows to substitute the variable's value.

*   **Analogy:** On your form, you put `{{ Name }}` in a letter template, and when printed, it automatically fills in "John Doe."
*   **Example in a task:**
    ```yaml
    - name: Debug sample_message
      ansible.builtin.debug:
        msg: "{{ sample_message }}" # Using the variable here
    ```

### 4. Variable Precedence (Simplified)

When Ansible encounters the same variable name defined in multiple places, it needs to know which value to use. This is called **variable precedence**. For our current scope:

*   **A variable defined in a playbook's `vars:` block will *override* a variable defined in a role's `defaults/main.yml`.**

This means if `sample_message` is in both places, the value from the playbook's `vars:` block wins. If it's only in `defaults/main.yml`, that value is used.

## How to Use Ansible Variables in This Project

Let's see how `sample_message` is used in our `ans_dev_sandbox_playbook` project.

The `sample_message` variable is defined in two places in our project:

1.  **`playbooks/sample_playbook.yml`**: In the `vars:` block of the main play.
2.  **`roles/ans_dev_sandbox_role/defaults/main.yml`**: As a default value within the role.

The `ans_dev_sandbox_role` itself contains a task that uses this variable to print a debug message:

```yaml
# Inside the role's tasks/main.yml (simplified)
- name: Debug sample_message
  ansible.builtin.debug:
    msg: "{{ sample_message }}"
```

Let's run the playbook and observe!

1.  **Ensure your sandbox environment is active:**
    ```bash
    source ACTIVATE_SANDBOX_ENV.bash
    ```

2.  **Run the wrapper script from the project root:**
    ```bash
    ./RUN_PLAYBOOK.bash
    ```

You'll see output similar to this:

```
# (Output from RUN_PLAYBOOK.bash, simplified)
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
...
```

Notice the message: `"msg": "Hello from sample playbook"`. This is the value of `sample_message`.

### Hands-on: Changing Variable Values

Let's try modifying the `sample_message` variable to see how it affects the output:

#### Exercise 1: Change the variable in the playbook's `vars:` block.

1.  **Open `playbooks/sample_playbook.yml`** in your editor.
2.  **Find the `vars:` block** (around line 7-8).
3.  **Change the value of `sample_message`** to something new, like "Hello from my customized playbook!".

    ```yaml
    # File: playbooks/sample_playbook.yml (modified snippet)
    # ...
    - name: Apply ans_dev_sandbox_role to localhost
      hosts: all
      gather_facts: false

      vars:
        sample_message: "Hello from my customized playbook!" # <--- CHANGED THIS!

      roles:
        - role: ans_dev_sandbox_role
    # ...
    ```
4.  **Save the file.**
5.  **Run the wrapper script again:**
    ```bash
    ./RUN_PLAYBOOK.bash
    ```

Now, the output will reflect your change:

```
# (Output after changing variable, simplified)
...
TASK [ans_dev_sandbox_role : Debug sample_message] *****************************
ok: [localhost] => {
    "msg": "Hello from my customized playbook!"
}
ok: [ansible_target] => {
    "msg": "Hello from my customized playbook!"
}
...
```

This demonstrates that the variable defined in the playbook's `vars:` block takes precedence.

#### Exercise 2: Change the variable in the role's `defaults/main.yml`.

What if we comment out the variable in the playbook? Then the role's default value should be used.

1.  **Open `playbooks/sample_playbook.yml`** again.
2.  **Comment out the entire `vars:` block** by adding `#` in front of `vars:` and `sample_message:`.

    ```yaml
    # File: playbooks/sample_playbook.yml (modified snippet)
    # ...
    - name: Apply ans_dev_sandbox_role to localhost
      hosts: all
      gather_facts: false

      # vars:
      #   sample_message: "Hello from my customized playbook!" # <--- COMMENTED OUT!

      roles:
        - role: ans_dev_sandbox_role
    # ...
    ```
3.  **Save the file.**
4.  **Open `defaults/main.yml`** (located at `roles/ans_dev_sandbox_role/defaults/main.yml` if you navigated into the `roles/ans_dev_sandbox_role` directory).
5.  **Change the `sample_message` value** there to "Hello from the role's defaults!".

    ```yaml
    # File: defaults/main.yml (modified snippet from inside the role)
    ---
    # sample plain text variable
    sample_message: "Hello from the role's defaults!" # <--- CHANGED THIS!
    ...
    ```
6.  **Save the file.**
7.  **Run the wrapper script from the project root:**
    ```bash
    ./RUN_PLAYBOOK.bash
    ```

Now, the output will show the message from the role's `defaults/main.yml`:

```
# (Output after changing defaults, simplified)
...
TASK [ans_dev_sandbox_role : Debug sample_message] *****************************
ok: [localhost] => {
    "msg": "Hello from the role's defaults!"
}
ok: [ansible_target] => {
    "msg": "Hello from the role's defaults!"
}
...
```

This neatly illustrates how variables provide flexibility and how variable precedence works!

## Under the Hood: How Variables Work

Let's trace how Ansible resolves the `sample_message` variable when `RUN_PLAYBOOK.bash` executes the `sample_playbook.yml`.

### Step-by-Step Walkthrough

```mermaid
sequenceDiagram
    participant User
    participant Wrapper as RUN_PLAYBOOK.bash
    participant Ansible as Ansible Engine
    participant Playbook as playbooks/sample_playbook.yml
    participant RoleDefaults as ans_dev_sandbox_role/defaults/main.yml
    participant RoleTasks as ans_dev_sandbox_role/tasks/main.yml
    participant Targets as localhost & ansible_target

    User->>Wrapper: ./RUN_PLAYBOOK.bash
    Wrapper->>Ansible: Executes "ansible-playbook ..."
    Ansible->>Playbook: Reads play
    Playbook->>Ansible: Defines optional vars: `sample_message`
    Ansible->>Playbook: Calls `ans_dev_sandbox_role`
    Ansible->>RoleDefaults: Reads role default vars: `sample_message`
    Ansible->>Ansible: Determines `sample_message` value based on precedence
    Ansible->>RoleTasks: Executes task using `{{ sample_message }}`
    RoleTasks-->>Ansible: Passes task with resolved variable value
    Ansible->>Targets: Executes task (e.g., prints message)
    Targets-->>Ansible: Returns task results
    Ansible-->>Wrapper: Playbook complete
    Wrapper-->>User: Displays output
```

### Diving into the Code: `playbooks/sample_playbook.yml` (`vars:` block)

This is where you can define variables that apply specifically to this playbook's execution, overriding any default values provided by roles.

```yaml
# File: playbooks/sample_playbook.yml (focus on vars)
---
- name: Apply ans_dev_sandbox_role to localhost
  hosts: all
  gather_facts: false

  vars: # Variable defined in the playbook
    sample_message: "Hello from sample playbook" # This value will be used

  roles:
    - role: ans_dev_sandbox_role

  post_tasks:
    - name: Clean up temporary directory created by ans_dev_sandbox_role
      ansible.builtin.file:
        path: "{{ temp_dir_results.path }}"
        state: absent
      when: temp_dir_results is defined and temp_dir_results.path is defined
      failed_when: false
...
```

*   **Explanation:** The `vars:` block within a play allows you to declare variables that will be available to all tasks within that play, including any roles called by the play. If `sample_message` is defined here, it will take precedence over the default defined within the role.

### Diving into the Code: `roles/ans_dev_sandbox_role/defaults/main.yml`

This file provides default values for variables used by the `ans_dev_sandbox_role`. These values are easily overridden by higher-precedence sources, such as a playbook's `vars:` block.

```yaml
# File: defaults/main.yml (from inside the ans_dev_sandbox_role)
---
# sample plain text variable (https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#simple-variables)
sample_message: "Hello from role defaults" # This is the fallback value
...
```

*   **Explanation:** The `defaults/main.yml` file serves as a place to set "sensible defaults" for role variables. If a playbook or inventory doesn't provide a value for `sample_message`, the value defined here will be used. This makes roles highly customizable without requiring users to define every single variable.

### Diving into the Code: `roles/ans_dev_sandbox_role/tasks/main.yml` (Variable Usage)

This task within the `ans_dev_sandbox_role` actually uses the `sample_message` variable.

```yaml
# File: roles/ans_dev_sandbox_role/tasks/main.yml (simplified)
---
- name: Create a temporary directory
  ansible.builtin.tempfile:
    state: directory
  register: temp_dir_results

- name: Debug sample_message
  ansible.builtin.debug:
    msg: "{{ sample_message }}" # Variable is referenced here

- name: List files in temp directory
  ansible.builtin.command: ls -al {{ temp_dir_results.path }}
  changed_when: false
...
```

*   **Explanation:** The `msg: "{{ sample_message }}"` line shows the Jinja2 templating syntax in action. Ansible will look up the current effective value of `sample_message` (based on precedence rules) and insert it here before executing the `debug` module.

## Conclusion

Ansible Variables are fundamental to creating flexible and reusable automation. You've learned that they act as "placeholders" for values that can change, allowing you to customize your automation without altering the core logic. You now understand how to define variables in a playbook's `vars:` block and a role's `defaults/main.yml`, how to use them with the `{{ variable_name }}` syntax, and how Ansible determines which variable value to use based on precedence. By leveraging variables, your Ansible projects become much more adaptable to different environments and requirements.

This concludes our journey through the `ans_dev_sandbox_playbook` tutorial chapters. You now have a solid foundation for setting up your environment, running playbooks, managing target containers, defining inventory, structuring playbooks, organizing with roles, and making your automation dynamic with variables. Keep exploring and automating!

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/.github/.copilot-instructions.md), [[2]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/defaults/README.md), [[3]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/defaults/main.yml), [[4]](https://github.com/briankearney/ans_dev_sandbox_playbook/blob/b343d4acf457979a36de7388abcf262eca794dfc/playbooks/sample_playbook.yml)</sup></sub>