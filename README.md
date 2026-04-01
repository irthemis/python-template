# Project Name

Add your project description here.

## Setup

### Using GitHub CLI

```bash
gh repo create my-new-project --template irthemis/python-template --clone
cd my-new-project
```

### Using GitHub UI

1. Click [Use this template](https://github.com/irthemis/python-template/generate)
2. Clone your new repository

### After creating

1. Update `name` and `description` in `pyproject.toml`
2. Run `uv sync` to create the virtual environment and install dependencies
3. Start building

## Development

```bash
# Run linter
uv run ruff check

# Auto-fix lint issues
uv run ruff check --fix

# Format code
uv run ruff format

# Type check
uv run mypy .

# Run tests
uv run pytest
```
