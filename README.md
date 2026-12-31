# horizonridge-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m horizonridge_kit.cli --help
```

```python
from horizonridge_kit.core import HorizonridgeTool

tool = HorizonridgeTool()
print(tool)
```

## Layout

```
horizonridge_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 horizonridge
