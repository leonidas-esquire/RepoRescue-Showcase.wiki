# Testing Guide

How to write and run tests for the Repo Rescue Showcase.

## Overview

This guide covers testing practices, tools, and procedures for ensuring code quality.

## Running Tests

### Run All Tests

```bash
pytest
```

### Run Specific Test File

```bash
pytest tests/test_main.py
```

### Run with Coverage

```bash
pytest --cov=src --cov-report=html
```

## Writing Tests

### Test Structure

```python
import pytest
from src.main import example_function

def test_example_function():
    """Test that example_function works correctly."""
    result = example_function("input")
    assert result == "expected_output"
```

### Test Fixtures

Use pytest fixtures for reusable test data:

```python
@pytest.fixture
def sample_data():
    return {"key": "value"}

def test_with_fixture(sample_data):
    assert sample_data["key"] == "value"
```

## Test Categories

### Unit Tests

Test individual functions and methods in isolation.

**Location:** `tests/unit/`

### Integration Tests

Test interactions between components.

**Location:** `tests/integration/`

### End-to-End Tests

Test complete workflows.

**Location:** `tests/e2e/`

## Best Practices

1. **One assertion per test** (when possible)
2. **Use descriptive test names**
3. **Test edge cases and error conditions**
4. **Keep tests independent**
5. **Mock external dependencies**

## Continuous Integration

Tests run automatically on:
- Every push to main branch
- Every pull request
- Nightly builds

## See Also

- [Developer Guide](Developer-Guide) - Development workflow
- [Code Style Guide](Code-Style-Guide) - Coding standards
- [Contributing](Contributing) - Contribution guidelines

[← Back to Home](Home)
