# Development Environment

Set up your local development environment for the Repo Rescue Showcase.

## Prerequisites

- Python 3.8+
- Git
- pip
- Virtual environment tool (venv or virtualenv)

## Setup Steps

### 1. Clone the Repository

```bash
git clone https://github.com/leonidas-esquire/RepoRescue-Showcase.git
cd RepoRescue-Showcase
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scriptsctivate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt  # Development dependencies
```

### 4. Install Pre-commit Hooks

```bash
pre-commit install
```

### 5. Run Tests

```bash
pytest
```

## Development Tools

### Recommended IDE

- **VS Code** with Python extension
- **PyCharm** Professional or Community

### Useful Extensions (VS Code)

- Python
- Pylance
- GitLens
- Markdown All in One

## Running Locally

### Documentation Site

```bash
mkdocs serve
```

Visit: http://127.0.0.1:8000

### Application

```bash
python src/main.py
```

## Code Quality Tools

### Linting

```bash
flake8 src/
pylint src/
```

### Formatting

```bash
black src/
isort src/
```

### Type Checking

```bash
mypy src/
```

## See Also

- [Developer Guide](Developer-Guide) - Development workflow
- [Testing Guide](Testing-Guide) - Testing practices
- [Contributing](Contributing) - Contribution guidelines

[← Back to Home](Home)
