# tinygrad Development Setup Guide

This document provides instructions for setting up a development environment for tinygrad.

## Virtual Environment Setup

```bash
# Create a virtual environment
python3 -m venv tinygrad_env

# Activate the virtual environment
source tinygrad_env/bin/activate

# Install tinygrad in development mode
pip install -e .

# Install development dependencies
pip install -e ".[linting]"

# For testing, install pytest and related packages
pip install pytest pytest-xdist

# Install pre-commit hooks
pre-commit install
```

## Running Tests

Basic test suite:
```bash
# Run the minimal test suite
python -m pytest test/test_tiny.py

# Run specific tests with verbose output
python -m pytest test/test_tiny.py -v

# Run the entire test suite (might require additional dependencies)
python -m pytest test/
```

## Pre-commit Hooks

The project uses pre-commit hooks to ensure code quality. These hooks run automatically when you commit changes and include:

- ruff (linting)
- mypy (static type checking)
- pylint (linting)
- Subset of tests

## Development Workflow

1. Make changes to the code
2. Run appropriate tests to verify your changes
3. Commit changes and let pre-commit hooks run
4. If code fails the hooks, fix issues and try again
5. Push changes and create a pull request

## Important Guidelines from README

- Focus on simplicity rather than code golf
- Include regression tests for bug fixes and new features
- Benchmark performance improvements
- For refactors, ensure they pass process replay tests

## Available Accelerators

tinygrad supports multiple accelerators:
- GPU (OpenCL)
- CPU (C Code)
- LLVM
- METAL
- CUDA
- AMD
- NV
- QCOM
- WEBGPU

Check your default accelerator with:
```python
from tinygrad import Device
print(Device.DEFAULT)
```

## Documentation

For more detailed information, refer to the [official documentation](https://docs.tinygrad.org/).