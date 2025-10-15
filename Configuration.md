# Configuration Guide

Learn how to configure the Repo Rescue Showcase for your specific needs.

---

## Configuration Files

The project uses the following configuration files:

| File | Purpose |
| :--- | :--- |
| `mkdocs.yml` | Documentation site configuration |
| `requirements.txt` | Python dependencies |
| `.markdownlint.json` | Markdown linting rules |
| `.gitignore` | Git ignore patterns |

---

## MkDocs Configuration

The `mkdocs.yml` file controls the documentation site. Key settings:

```yaml
site_name: Repo Rescue™ Showcase
site_url: https://leonidas-esquire.github.io/RepoRescue-Showcase/

theme:
  name: material

plugins:
  - search
```

### Customizing the Theme

To customize the Material theme, add these options:

```yaml
theme:
  name: material
  palette:
    primary: indigo
    accent: indigo
  font:
    text: Roboto
    code: Roboto Mono
```

---

## Development Environment

### Virtual Environment

Always use a virtual environment for development:

```bash
python -m venv venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows
```

### Editor Configuration

Recommended VS Code extensions:
- Python
- Markdown All in One
- markdownlint

---

## Testing Configuration

Tests are configured using pytest. Create a `pytest.ini` file for custom settings:

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
```

---

## Git Configuration

### Pre-commit Hooks

Set up pre-commit hooks for code quality:

```bash
pip install pre-commit
pre-commit install
```

---

## Environment Variables

The project doesn't require environment variables by default, but you can create a `.env` file for local development:

```bash
# .env
ENVIRONMENT=development
DEBUG=true
```

---

## Next Steps

- **[Deployment Guide](Deployment)** - Deploy to production
- **[Performance Tuning](Performance)** - Optimize configuration
- **[Security Guide](Security)** - Secure your configuration

---

**[← Back to Quickstart](Quickstart)** | **[Next: User Guide →](User-Guide)**

