# randa-lucastgh-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m randa_lucastgh_kit.cli --help
```

```python
from randa_lucastgh_kit.core import RandaLucastghTool

tool = RandaLucastghTool()
print(tool)
```

## Layout

```
randa_lucastgh_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 randa-lucastgh
