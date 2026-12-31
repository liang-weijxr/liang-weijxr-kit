# liang-weijxr-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m liang_weijxr_kit.cli --help
```

```python
from liang_weijxr_kit.core import LiangWeijxrTool

tool = LiangWeijxrTool()
print(tool)
```

## Layout

```
liang_weijxr_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 liang-weijxr
