# Troubleshooting

Common issues and solutions for the Repo Rescue Showcase.

---

## Installation Issues

### Python version incompatible

**Problem:** Error about Python version

**Solution:**
```bash
python --version  # Check version
# Upgrade to Python 3.8+
```

### Dependencies won't install

**Problem:** `pip install` fails

**Solution:**
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## Documentation Issues

### MkDocs won't start

**Problem:** `mkdocs serve` fails

**Solution:**
1. Ensure MkDocs is installed: `pip install mkdocs mkdocs-material`
2. Check for syntax errors in `mkdocs.yml`
3. Verify all linked files exist

### Broken links in documentation

**Problem:** Links don't work

**Solution:**
- Use relative paths
- Check file names match exactly
- Run link checker: see [Testing Guide](Testing)

---

## Testing Issues

### Tests fail

**Problem:** pytest shows failures

**Solution:**
```bash
# Ensure virtual environment is activated
source venv/bin/activate

# Reinstall dependencies
pip install -r requirements.txt

# Run tests with verbose output
pytest -v
```

---

## Git Issues

### Can't push changes

**Problem:** Permission denied

**Solution:**
- Fork the repository first
- Push to your fork
- Create a pull request

### Merge conflicts

**Problem:** Conflicts when merging

**Solution:**
```bash
git fetch origin
git rebase origin/main
# Resolve conflicts
git add .
git rebase --continue
```

---

## Need More Help?

- Check the [FAQ](FAQ)
- Open an [issue](https://github.com/leonidas-esquire/RepoRescue-Showcase/issues)
- Ask in [Discussions](https://github.com/leonidas-esquire/RepoRescue-Showcase/discussions)

---

**[← Back to FAQ](FAQ)** | **[Home](Home)**
