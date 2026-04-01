# Configuration Guide

For full details, see the [docs/configuration.md](../docs/configuration.md).

- **Priority:** Python code > Environment variables > YAML file > Defaults
- Supports `.env` files, YAML, and direct arguments.

## Example

```python
from logifyx import Logifyx
log = Logifyx(name="myapp", level="DEBUG", color=True)
```

See the [Configuration Guide](https://github.com/Madhur-Prakash/Logifyx-Py/docs/configuration.md) for all options and examples.