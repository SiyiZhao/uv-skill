# import 名 → PyPI 包名映射

部分 Python import 名与 PyPI 发布名不一致，扫描后对照此表修正。

| import 名 | PyPI 包名 |
|---|---|
| `cv2` | `opencv-python` |
| `PIL` | `Pillow` |
| `sklearn` | `scikit-learn` |
| `bs4` | `beautifulsoup4` |
| `yaml` | `PyYAML` |
| `dotenv` | `python-dotenv` |
| `dateutil` | `python-dateutil` |
| `attr` | `attrs` |
| `serial` | `pyserial` |
| `jwt` | `PyJWT` |
| `Crypto` | `pycryptodome` |
| `gi` | `PyGObject` |
| `git` | `GitPython` |
| `flask_cors` | `Flask-Cors` |

不在表中的，用 `uv add <import名>` 尝试；若失败，搜索确认正确的 PyPI 包名。
