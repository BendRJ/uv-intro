# UV Introduction & Quick Reference

A reference guide for getting familiar with `uv` - a fast Python package installer and resolver.

## Project Initialization

### Create a New Project

Initialize a new project with a specific Python version:

```bash
uv init my-project --python 3.12
```

This creates a new project directory containing:
- `pyproject.toml` - Project configuration and dependencies
- `.python-version` - Specifies the Python version
- Basic project structure

## Dependency Management

### Add Dependencies from Requirements File

Import dependencies from an existing `requirements.txt`:

```bash
uv add -r requirements.txt
```

This command:
- Reads all packages from `requirements.txt`
- Adds them to `pyproject.toml`
- Creates/updates `uv.lock` for reproducible installs

### Add Individual Packages

Add a single package:

```bash
uv add requests
```

Add a package with a specific version:

```bash
uv add "django>=4.0,<5.0"
```

Add development dependencies:

```bash
uv add --dev pytest black ruff
```

## Common Workflows

### Install Project Dependencies

Install all dependencies defined in `pyproject.toml`:

```bash
uv sync
```

### Run Python Scripts

Execute a script with the project's Python environment:

```bash
uv run python main.py
```

Run a module:

```bash
uv run -m pytest
```

### Update Dependencies

Update all packages to their latest compatible versions:

```bash
uv lock --upgrade
```

Update a specific package:

```bash
uv lock --upgrade-package requests
```

Resolve and lock dependencies listed in an input file, producing a fully pinned output file (e.g. requirements.txt):
```bash
uv pip compile requirements.in -o requirements.txt --python-version 3.12 --upgrade
```


### Remove Dependencies

Remove a package:

```bash
uv remove requests
```

## Virtual Environment Management

### Create a Virtual Environment

```bash
uv venv
```

### Activate the Virtual Environment

On macOS/Linux:
```bash
source .venv/bin/activate
```

On Windows:
```bash
.venv\Scripts\activate
```

## Python Version Management

### Install a Specific Python Version

```bash
uv python install 3.12
```

### List Available Python Versions

```bash
uv python list
```

### Pin Python Version for Project

```bash
uv python pin 3.12
```

## Useful Tips

- **Lock file**: `uv.lock` ensures reproducible installs across environments
- **Fast installs**: `uv` is significantly faster than `pip` for most operations
- **Compatibility**: Works with standard Python packaging (PEP 621)
- **No separate activation needed**: `uv run` automatically uses the project environment

## Additional Resources

- [UV Documentation](https://docs.astral.sh/uv/)
- [UV GitHub Repository](https://github.com/astral-sh/uv)
