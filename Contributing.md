# Contributing Guide

Thank you for your interest in contributing to the Repo Rescue Showcase! This guide will help you get started.

---

## How to Contribute

There are many ways to contribute:

- 🐛 Report bugs
- 💡 Suggest features
- 📝 Improve documentation
- 🔧 Submit code changes
- ⭐ Star the repository
- 📢 Share with others

---

## Getting Started

### 1. Fork the Repository

Click the "Fork" button at the top of the repository page.

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR-USERNAME/RepoRescue-Showcase.git
cd RepoRescue-Showcase
```

### 3. Set Up Development Environment

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 4. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

---

## Making Changes

### Code Contributions

1. **Write clean code** following our [Code Style Guide](Code-Style)
2. **Add tests** for new features
3. **Update documentation** as needed
4. **Run tests** before committing

```bash
pytest
```

### Documentation Contributions

1. Edit markdown files in `docs/` or the wiki
2. Test locally with `mkdocs serve`
3. Check for broken links
4. Follow the [Wiki Style Guide](Wiki-Style-Guide)

---

## Commit Guidelines

Use conventional commit messages:

```
feat: add new feature
fix: bug fix
docs: documentation changes
test: add or update tests
refactor: code refactoring
style: formatting changes
chore: maintenance tasks
```

**Example:**
```bash
git commit -m "feat: add user authentication"
```

---

## Submitting Changes

### 1. Push Your Branch

```bash
git push origin feature/your-feature-name
```

### 2. Create a Pull Request

1. Go to the original repository
2. Click "New Pull Request"
3. Select your branch
4. Fill out the PR template
5. Submit for review

### 3. Respond to Feedback

- Address reviewer comments
- Make requested changes
- Push updates to your branch

---

## Pull Request Checklist

Before submitting, ensure:

- [ ] Code follows the style guide
- [ ] Tests pass locally
- [ ] Documentation is updated
- [ ] Commit messages are clear
- [ ] PR description explains changes
- [ ] No merge conflicts

---

## Code Review Process

1. **Submission** - You submit a PR
2. **Review** - Maintainers review your code
3. **Feedback** - You address comments
4. **Approval** - PR is approved
5. **Merge** - Changes are merged

**Timeline:** Most PRs are reviewed within 2-3 days.

---

## Reporting Bugs

Use the [bug report template](https://github.com/leonidas-esquire/RepoRescue-Showcase/issues/new?template=bug_report.md).

Include:
- Clear description
- Steps to reproduce
- Expected vs actual behavior
- Environment details
- Screenshots if applicable

---

## Suggesting Features

Use the [feature request template](https://github.com/leonidas-esquire/RepoRescue-Showcase/issues/new?template=feature_request.md).

Include:
- Problem you're solving
- Proposed solution
- Alternatives considered
- Additional context

---

## Code of Conduct

All contributors must follow our [Code of Conduct](https://github.com/leonidas-esquire/RepoRescue-Showcase/blob/main/CODE_OF_CONDUCT.md).

**Key principles:**
- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive feedback
- Assume good intentions

---

## Getting Help

Need help contributing?

- Check the [Developer Guide](Developer-Guide)
- Ask in [Discussions](https://github.com/leonidas-esquire/RepoRescue-Showcase/discussions)
- Open an issue with the "question" label

---

## Recognition

Contributors are recognized in:
- The [Team & Contributors](Team) page
- Release notes
- The repository's contributor graph

---

**[← Back to Developer Guide](Developer-Guide)** | **[Home](Home)**

