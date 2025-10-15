# API Reference

Complete API documentation for the Repo Rescue Showcase.

## Overview

This page provides comprehensive documentation for all public APIs, methods, and interfaces available in the Repo Rescue Showcase.

## Core API

### Main Module

#### `initialize(config)`

Initializes the application with the provided configuration.

**Parameters:**
- `config` (dict): Configuration dictionary

**Returns:**
- `bool`: True if initialization successful

**Example:**
```python
from repo_rescue import initialize

config = {
    "debug": True,
    "port": 8000
}
initialize(config)
```

### Configuration API

#### `load_config(path)`

Loads configuration from a file.

**Parameters:**
- `path` (str): Path to configuration file

**Returns:**
- `dict`: Configuration dictionary

## REST API Endpoints

### Health Check

```
GET /health
```

Returns the health status of the application.

**Response:**
```json
{
    "status": "healthy",
    "version": "1.0.0"
}
```

## See Also

- [Developer Guide](Developer-Guide) - Development workflow
- [Configuration](Configuration) - Configuration options
- [Troubleshooting](Troubleshooting) - Common issues

[← Back to Home](Home)
