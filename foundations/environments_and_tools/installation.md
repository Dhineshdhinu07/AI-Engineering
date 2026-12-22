# Package Installation and Debugging

## 1. Installing packages with pip

With your virtual environment activated, use `pip` to install and manage packages:

```bash
pip install requests
pip install "requests==2.32.3"  # Install an exact version
pip list                        # List installed packages
pip show requests               # Show package details
pip install --upgrade requests  # Upgrade a package
pip uninstall requests          # Remove a package
```

Packages may install additional dependencies automatically. Before installing, confirm that the correct virtual environment is active.

## 2. Installing packages with uv

`uv` is a fast tool for managing Python projects and environments.

```bash
brew install uv
# Alternative: curl -LsSf https://astral.sh/uv/install.sh | sh

uv venv                         # Create .venv
uv pip install requests         # Install a package
uv init my-app && cd my-app     # Create a project
uv add requests httpx           # Add dependencies
uv remove httpx                 # Remove a dependency
uv run python main.py           # Run in the project environment
uv sync                         # Rebuild the environment
```

## 3. Dependency files

Dependency files let others recreate a project's Python environment.

### `requirements.txt`

```bash
pip freeze > requirements.txt
pip install -r requirements.txt
```

`pip freeze` includes direct and transitive dependencies. For clearer, manually maintained files, list only the main packages your project uses.

### `pyproject.toml`

`pyproject.toml` is the modern project configuration format used by tools such as `uv`.

- `[project]` contains project metadata.
- `dependencies` lists required packages.
- `requires-python` specifies supported Python versions.
- `uv.lock` records exact resolved versions for reproducibility.

`uv init` creates the project configuration, while `uv add` adds dependencies and updates the project files.

## 4. Reading tracebacks

Read a traceback from the bottom up:

1. Start with the final line for the error type and message.
2. Find the file and line number shown above it.
3. Follow the call chain upward if you need to understand how the code reached the error.

Common errors:

| Error | Typical cause |
| --- | --- |
| `NameError` | Variable or name is misspelled or undefined |
| `TypeError` | Operation used with the wrong data type |
| `KeyError` | Dictionary key does not exist |
| `IndexError` | List or sequence index is out of range |
| `ModuleNotFoundError` | Package is missing or the wrong interpreter is selected |
| `FileNotFoundError` | Path or working directory is incorrect |
| `IndentationError` / `SyntaxError` | Python syntax or indentation is invalid |

## 5. Debugging

### Print debugging

Use `print()` to inspect values and types:

```python
x = 42
print(x)
print(f"{x=}")
print(f"{type(x)=}")
print(repr(text))
```

Remove temporary print statements after resolving the issue.

### VS Code debugger

1. Click beside a line number to add a breakpoint.
2. Press `F5` and select **Python File**.
3. Inspect variables when the program pauses.

Useful debugger controls:

- **Continue** (`F5`): Run to the next breakpoint.
- **Step Over** (`F10`): Run the current line.
- **Step Into** (`F11`): Enter the called function.
- **Step Out** (`Shift+F11`): Leave the current function.

The Variables, Watch, Call Stack, and Debug Console panels provide additional ways to inspect program state. A breakpoint can also be configured to pause only when a condition is met.
