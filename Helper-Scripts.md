# Helper CLI and Utilities

This project now uses a single Python CLI, `sandbox.py`, plus the vault helper `DECRYPT_VAULTED_ITEMS.py`. Legacy bash wrappers have been removed.

## sandbox.py

- **Subcommands:**
  - `activate` – create/update `.venv`, install requirements, write `.env` with ANSIBLE_* defaults (no `ansible.cfg`)
  - `run` – generate SSH keys, build/run container (Podman preferred), install role/collections, run playbook, cleanup
- **Defaults:** container name `ansible_target`, host port `2222`, runtime `podman` (falls back to docker)
- **Usage:**
  ```bash
  python sandbox.py activate
  source .venv/bin/activate
  python sandbox.py run
  # localhost only
  python sandbox.py run --skip-container --limit localhost
  # override runtime/port
  python sandbox.py run --container-runtime docker --container-host-port 2223
  ```
- **Env handoff:** `.env` is written by `activate`; `run` reads it and allows CLI overrides (CLI wins, with warnings).

## DECRYPT_VAULTED_ITEMS.py

- **Purpose:** inspect and decrypt Ansible vault blocks; optional base64 decode; colorized output unless `--no-color`.
- **Examples:**
  ```bash
  python3 DECRYPT_VAULTED_ITEMS.py --file vars/file.yml --vault-id dev
  python3 DECRYPT_VAULTED_ITEMS.py --file vars/file.yml --vault-id dev --decode
  ```

## Notes
- No `ansible.cfg` is created; configuration stays environment-driven via `.env`.
- Virtualenv and `.env` are generated artifacts—keep them out of git.
- Container cleanup: `run` stops the container on exit; use `--skip-container` for localhost-only runs.
