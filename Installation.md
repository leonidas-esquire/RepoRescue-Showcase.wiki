# Installation

This guide provides step-by-step instructions for installing the Repo Rescue Showcase repository and its dependencies.

---

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **[Python](https://www.python.org/downloads/)** version 3.8 or higher
- **[pip](https://pip.pypa.io/en/stable/installation/)** Python package installer
- **[Git](https://git-scm.com/downloads/)** version control system

---

## Installation Steps

### 1. Clone the Repository

Open your terminal and run the following command:

```bash
git clone https://github.com/leonidas-esquire/RepoRescue-Showcase.git
cd RepoRescue-Showcase
```

### 2. Create a Virtual Environment (Recommended)

Creating a virtual environment helps isolate project dependencies:

```bash
python -m venv venv
```

Activate the virtual environment:

**On macOS/Linux:**
```bash
source venv/bin/activate
```

**On Windows:**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

Install all required Python packages:

```bash
pip install -r requirements.txt
```

This will install:
- MkDocs
- MkDocs Material theme
- pytest (for testing)

### 4. Verify Installation

Verify that everything is installed correctly:

```bash
python --version
pip list
```

You should see MkDocs and other dependencies listed.

---

## Running the Documentation Site

To view the documentation site locally:

```bash
mkdocs serve
```

Open your browser and navigate to: **http://127.0.0.1:8000**

---

## Troubleshooting

### Issue: `pip install` fails

**Solution:** Ensure you have the latest version of pip:

```bash
pip install --upgrade pip
```

### Issue: Permission denied errors

**Solution:** Use a virtual environment or install with user permissions:

```bash
pip install --user -r requirements.txt
```

### Issue: MkDocs command not found

**Solution:** Ensure the virtual environment is activated or add Python scripts to your PATH.

---

## Next Steps

- **[Quickstart Tutorial](Quickstart)** - Get started with your first example
- **[Configuration Guide](Configuration)** - Configure the project for your needs
- **[User Guide](User-Guide)** - Learn about all features

---

**[← Back to Home](Home)** | **[Next: Quickstart →](Quickstart)**

