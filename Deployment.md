# Deployment Guide

Deploy the Repo Rescue Showcase to various environments.

---

## GitHub Pages Deployment

### Automatic Deployment

The documentation site deploys automatically via GitHub Actions on every push to `main`.

### Manual Deployment

```bash
mkdocs gh-deploy --force
```

---

## Local Deployment

### Development Server

```bash
mkdocs serve
```

Access at: http://127.0.0.1:8000

### Production Build

```bash
mkdocs build
```

Output in `site/` directory.

---

## Custom Domain

1. Add CNAME file to `docs/`
2. Configure DNS
3. Enable in GitHub Pages settings

---

**[← Back to Configuration](Configuration)** | **[Home](Home)**
