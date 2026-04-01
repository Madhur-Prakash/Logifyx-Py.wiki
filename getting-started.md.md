# Getting Started

Welcome to Logifyx! This guide will help you get up and running quickly.

## Installation

```bash
pip install logifyx
```

For Kafka streaming support:

```bash
pip install logifyx[kafka]
```

- See the [PyPI page](https://pypi.org/project/logifyx/) for more details.
- For a project overview, see the [README](../README.md).

## Basic Usage

```python
from logifyx import Logifyx

log = Logifyx(name="myapp")
log.info("Application started")
```

For more advanced usage, see the [Configuration Guide](configuration.md).
