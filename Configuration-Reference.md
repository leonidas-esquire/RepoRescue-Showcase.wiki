# Configuration Reference

Complete reference for all configuration options.

## Overview

This page documents all available configuration options for the Repo Rescue Showcase.

## Configuration File

Configuration is stored in `config.yaml` or can be set via environment variables.

### Basic Configuration

```yaml
# Application Settings
app:
  name: "Repo Rescue Showcase"
  version: "1.0.0"
  debug: false
  port: 8000

# Logging
logging:
  level: "INFO"
  format: "json"
  file: "logs/app.log"
```

## Environment Variables

| Variable | Description | Default |
| :--- | :--- | :--- |
| `APP_DEBUG` | Enable debug mode | `false` |
| `APP_PORT` | Application port | `8000` |
| `LOG_LEVEL` | Logging level | `INFO` |

## Advanced Configuration

### Performance Settings

```yaml
performance:
  cache_enabled: true
  max_workers: 4
  timeout: 30
```

### Security Settings

```yaml
security:
  secret_key: "${SECRET_KEY}"
  allowed_hosts:
    - "localhost"
    - "127.0.0.1"
```

## See Also

- [Configuration Guide](Configuration) - Quick configuration guide
- [Deployment](Deployment) - Production deployment
- [Security Guide](Security-Guide) - Security best practices

[← Back to Home](Home)
