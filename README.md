# Project Name

Add your project description here.

## Setup

1. [Use this template](https://github.com/YOUR_USERNAME/python-template/generate) to create a new repository
2. Clone your new repository
3. Update `name` and `description` in `pyproject.toml`
4. Run `uv sync` to create the virtual environment and install dependencies
5. Start building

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
