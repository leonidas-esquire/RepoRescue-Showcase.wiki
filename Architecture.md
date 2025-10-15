# Architecture Overview

High-level architecture of the Repo Rescue Showcase.

---

## System Architecture

```
┌─────────────────────────────────────────────┐
│          GitHub Repository                  │
│  ┌────────────────────────────────────────┐ │
│  │  Source Code (src/)                    │ │
│  │  Tests (tests/)                        │ │
│  │  Documentation (docs/)                 │ │
│  │  Scripts (scripts/)                    │ │
│  │  GitHub Config (.github/)              │ │
│  └────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
              │                    │
              ▼                    ▼
    ┌──────────────────┐  ┌──────────────────┐
    │  GitHub Actions  │  │  GitHub Pages    │
    │  (CI/CD)         │  │  (Docs Site)     │
    └──────────────────┘  └──────────────────┘
```

---

## Components

### Source Code (`src/`)
- Main application logic
- Modular structure
- Python-based

### Tests (`tests/`)
- pytest test suite
- Unit tests
- Integration tests

### Documentation (`docs/`)
- MkDocs source files
- Markdown format
- Organized by topic

### GitHub Actions
- Automated builds
- Quality checks
- Deployment automation

---

## Data Flow

1. Developer pushes code
2. GitHub Actions trigger
3. Tests run automatically
4. Documentation builds
5. Site deploys to GitHub Pages

---

**[← Back to Project Overview](Project-Overview)** | **[Next: Developer Guide →](Developer-Guide)**
