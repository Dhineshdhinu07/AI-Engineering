# Python Virtual Environments (`venv`)

A virtual environment is an isolated Python setup for one project. It keeps the project's packages and versions separate from Python installations and environments used by other projects.

## Why use a virtual environment?

Different projects may require different or incompatible package versions. For example, one project might need `requests==2.31.0` while another needs a newer release. Installing everything globally can make upgrades or experiments affect other projects unexpectedly.

A virtual environment helps you:

- Keep project dependencies isolated.
- Reproduce a project more reliably.
- Avoid changing your system Python installation.
- Identify exactly which packages a project needs.
- Remove a broken setup and recreate it without affecting other projects.

## What `venv` contains

A virtual environment usually includes:

- A Python interpreter entry point.
- `pip`, Python's package installer.
- The project's installed third-party packages.
- Activation scripts.

The environment itself is normally stored in a folder such as `.venv` or `venv`. It is generated locally and should not be committed to Git.

## Create and activate an environment on macOS

From the project directory:

```bash
# Create the project folder only if it does not already exist
mkdir venv-practice
cd venv-practice

# Create an environment named .venv
python3 -m venv .venv

# Activate it
source .venv/bin/activate
```

When activation succeeds, the terminal prompt should begin with `(.venv)`.

### Confirm that activation worked

```bash
which python
python --version
pip --version
pip list
```

The paths printed by `which python` and `pip --version` should include `.venv` for an activated project environment. `pip list` should show only the packages available in that environment; a new environment may include a small set of base packages such as `pip`.

## Install and manage packages

With the environment active:

```bash
python -m pip install requests
python -m pip show requests
python -m pip list
```

Using `python -m pip` ensures packages are installed for the Python interpreter currently selected in the terminal.

Save the project's dependencies in a requirements file:

```bash
python -m pip freeze > requirements.txt
```

Install those dependencies in another environment:

```bash
python -m pip install -r requirements.txt
```

For applications, consider reviewing `pip freeze` output before committing it because it can include transitive dependencies and platform-specific details. Keep `requirements.txt` or `pyproject.toml` in source control, but keep `.venv/` out of it.

## Deactivate or remove the environment

To leave the environment:

```bash
deactivate
```

To remove and recreate the environment from the project directory:

```bash
rm -rf .venv
python3 -m venv .venv
```

Virtual environments are disposable. Recreate them whenever they are broken or need a clean dependency state.

## Add the environment to `.gitignore`

If the project uses Git, add `.venv/` to `.gitignore`:

```gitignore
.venv/
venv/
__pycache__/
*.py[cod]
```

This keeps generated environment files and Python cache files out of the repository.

## Use the environment in VS Code

1. Open the project folder in VS Code.
2. Press `Cmd+Shift+P`.
3. Run **Python: Select Interpreter**.
4. Choose the interpreter inside the project's `.venv` folder.

VS Code terminals should then activate the environment if terminal activation is configured. If VS Code is using a different interpreter, packages installed in the terminal may not be available to the editor or debug runner.

You can also open a terminal in VS Code and verify the selected environment:

```bash
which python
python -m pip --version
```

## Common activation commands

### macOS or Linux

```bash
source .venv/bin/activate
```

### Windows Command Prompt

```bat
.venv\Scripts\activate.bat
```

### Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, review the execution policy for your organization or use VS Code's terminal and interpreter selection instead of changing system-wide policy.

## Everyday workflow

1. Enter the project directory.
2. Activate `.venv`.
3. Install or update dependencies.
4. Run scripts and tests with the environment active.
5. Update `requirements.txt` or `pyproject.toml` when dependencies change.
6. Deactivate when finished.

## Troubleshooting

### `python3` or `python` is not found

- Confirm Python is installed: `python3 --version`.
- Restart the terminal after installing Python or updating your shell.
- If the project requires Python 3.12+, use the matching command available on your system, such as `python3.12`.

### A package is not found after installation

Check that both installation and execution use the same environment:

```bash
which python
python -m pip show package-name
python -m pip install package-name
python -c "import package_name"
```

Replace `package-name` and `package_name` with the appropriate package names.

### The terminal prompt does not show `(.venv)`

Run the activation command again. Check that the environment exists:

```bash
ls -la
ls .venv
```

If activation scripts are missing or the environment is damaged, remove `.venv` and recreate it.

### The environment is slow or broken

Delete and recreate it, then reinstall dependencies:

```bash
rm -rf .venv
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Quick reference

| Task | Command |
| --- | --- |
| Create `.venv` | `python3 -m venv .venv` |
| Activate on macOS/Linux | `source .venv/bin/activate` |
| Check interpreter | `which python` |
| Check Python version | `python --version` |
| Install a package | `python -m pip install package-name` |
| List packages | `python -m pip list` |
| Save dependencies | `python -m pip freeze > requirements.txt` |
| Install saved dependencies | `python -m pip install -r requirements.txt` |
| Leave environment | `deactivate` |
| Remove environment | `rm -rf .venv` |