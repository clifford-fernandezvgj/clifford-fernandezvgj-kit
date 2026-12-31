# clifford-fernandezvgj-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m clifford_fernandezvgj_kit.cli --help
```

```python
from clifford_fernandezvgj_kit.core import CliffordFernandezvgjTool

tool = CliffordFernandezvgjTool()
print(tool)
```

## Layout

```
clifford_fernandezvgj_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 clifford-fernandezvgj
