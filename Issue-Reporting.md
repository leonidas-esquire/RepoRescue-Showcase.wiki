# Issue Reporting

How to report bugs and issues for the Repo Rescue Showcase.

## Before Reporting

1. **Search existing issues** - Your issue may already be reported
2. **Check the FAQ** - Common questions are answered there
3. **Try troubleshooting** - See the [Troubleshooting Guide](Troubleshooting)

## Reporting a Bug

### Use the Bug Report Template

Go to [GitHub Issues](https://github.com/leonidas-esquire/RepoRescue-Showcase/issues/new?template=bug_report.md) and fill out the bug report template.

### Include This Information

1. **Description** - Clear description of the bug
2. **Steps to Reproduce** - Exact steps to reproduce the issue
3. **Expected Behavior** - What should happen
4. **Actual Behavior** - What actually happens
5. **Environment** - OS, Python version, etc.
6. **Screenshots** - If applicable

### Example Bug Report

```markdown
**Description:**
Application crashes when loading configuration file.

**Steps to Reproduce:**
1. Create config.yaml with invalid syntax
2. Run `python src/main.py`
3. Application crashes

**Expected Behavior:**
Should show error message about invalid configuration.

**Actual Behavior:**
Application crashes with stack trace.

**Environment:**
- OS: Ubuntu 22.04
- Python: 3.11.0
- Version: 1.0.0
```

## Issue Lifecycle

1. **Reported** - Issue is submitted
2. **Triaged** - Team reviews and labels
3. **In Progress** - Someone is working on it
4. **Fixed** - Fix is implemented
5. **Closed** - Issue is resolved

## See Also

- [Feature Requests](Feature-Requests) - Request new features
- [Contributing](Contributing) - Contribute fixes
- [Troubleshooting](Troubleshooting) - Common issues

[← Back to Home](Home)
