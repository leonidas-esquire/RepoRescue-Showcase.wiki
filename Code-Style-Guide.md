# Code Style Guide

Coding standards and conventions for the Repo Rescue Showcase project.

## Overview

This guide establishes coding standards to ensure consistency and maintainability across the codebase.

## Python Style

### PEP 8 Compliance

All Python code must follow [PEP 8](https://pep8.org/) guidelines.

### Formatting

- **Line Length:** Maximum 88 characters (Black formatter default)
- **Indentation:** 4 spaces (no tabs)
- **Quotes:** Double quotes for strings

### Naming Conventions

- **Functions:** `snake_case`
- **Classes:** `PascalCase`
- **Constants:** `UPPER_SNAKE_CASE`
- **Private methods:** `_leading_underscore`

**Example:**
```python
class DataProcessor:
    MAX_RETRIES = 3
    
    def process_data(self, input_data):
        return self._transform(input_data)
    
    def _transform(self, data):
        # Private method
        pass
```

## Documentation

### Docstrings

Use Google-style docstrings for all public functions and classes.

```python
def calculate_total(items, tax_rate=0.0):
    """Calculate the total cost including tax.
    
    Args:
        items (list): List of item prices
        tax_rate (float): Tax rate as decimal (default: 0.0)
    
    Returns:
        float: Total cost with tax applied
    
    Raises:
        ValueError: If tax_rate is negative
    """
    pass
```

## Testing

- All new features must include tests
- Aim for 80%+ code coverage
- Use descriptive test names

## See Also

- [Developer Guide](Developer-Guide) - Development workflow
- [Contributing](Contributing) - Contribution guidelines
- [Testing Guide](Testing-Guide) - Testing practices

[← Back to Home](Home)
