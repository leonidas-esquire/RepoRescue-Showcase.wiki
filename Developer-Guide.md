# Developer Guide

Technical documentation for developers contributing to the Repo Rescue Showcase.

---

## Architecture Overview

The Repo Rescue Showcase follows a simple, modular architecture designed for clarity and maintainability.

### High-Level Structure

```
┌─────────────────────────────────────┐
│         Documentation Site          │
│         (MkDocs Material)           │
└─────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────┐
│      Repository Structure           │
│  ┌──────────┬──────────┬─────────┐ │
│  │   src/   │  tests/  │  docs/  │ │
│  └──────────┴──────────┴─────────┘ │
└─────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────┐
│       GitHub Actions                │
│  (CI/CD & Quality Checks)           │
└─────────────────────────────────────┘
```

---

## Development Workflow

### 1. Set Up Development Environment

```bash
# Clone the repository
git clone https://github.com/leonidas-esquire/RepoRescue-Showcase.git
cd RepoRescue-Showcase

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 3. Make Changes

Follow these guidelines:
- Write clean, readable code
- Add tests for new features
- Update documentation
- Follow the code style guide

### 4. Run Tests

```bash
pytest
```

### 5. Commit Changes

```bash
git add .
git commit -m "feat: add your feature description"
```

Use conventional commit messages:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `test:` - Test additions or changes
- `refactor:` - Code refactoring

### 6. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a pull request on GitHub.

---

## Code Structure

### Source Code (`src/`)

Contains the main application code:

```python
# src/main.py
def main():
    """Main function of the application."""
    print("Welcome to the Repo Rescue™ Showcase!")

if __name__ == "__main__":
    main()
```

### Tests (`tests/`)

All tests follow pytest conventions:

```python
# tests/test_main.py
from src.main import main

def test_main(capsys):
    """Tests the main function."""
    main()
    captured = capsys.readouterr()
    assert captured.out == "Welcome to the Repo Rescue™ Showcase!\n"
```

### Documentation (`docs/`)

Documentation is written in Markdown and built with MkDocs.

---

## Testing

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src

# Run specific test
pytest tests/test_main.py
```

### Writing Tests

Follow these principles:
- One test file per source file
- Use descriptive test names
- Test edge cases
- Aim for high coverage

---

## Documentation

### Building Documentation

```bash
# Serve locally
mkdocs serve

# Build static site
mkdocs build

# Deploy to GitHub Pages
mkdocs gh-deploy
```

### Writing Documentation

- Use clear, concise language
- Include code examples
- Add diagrams where helpful
- Keep it up-to-date

---

## Code Style

### Python

Follow PEP 8 guidelines:
- 4 spaces for indentation
- Max line length: 88 characters (Black formatter)
- Use type hints where appropriate
- Write docstrings for all functions

### Markdown

- Use ATX-style headers (`#`)
- Include blank lines around blocks
- Use tables for structured data
- Follow markdownlint rules

---

## GitHub Actions

### Workflows

The repository includes three workflows:

1. **Documentation Build** (`.github/workflows/docs-build.yml`)
   - Triggers on push to main
   - Builds and deploys documentation

2. **Markdown Lint** (`.github/workflows/markdown-lint.yml`)
   - Checks markdown formatting
   - Runs on pull requests

3. **Link Check** (`.github/workflows/link-check.yml`)
   - Verifies all links work
   - Runs on pull requests

---

## Best Practices

### Version Control

- Commit often with clear messages
- Keep commits focused and atomic
- Review your own code before pushing
- Use pull requests for all changes

### Code Quality

- Write tests first (TDD)
- Refactor regularly
- Remove dead code
- Keep functions small and focused

### Documentation

- Document as you code
- Update docs with code changes
- Include examples
- Explain the "why" not just the "what"

---

## Related Resources

- **[API Reference](API-Reference)** - Complete API documentation
- **[Contributing Guide](Contributing)** - How to contribute
- **[Code Style Guide](Code-Style)** - Coding standards
- **[Testing Guide](Testing)** - Testing best practices

---

**[← Back to User Guide](User-Guide)** | **[Next: Contributing →](Contributing)**

