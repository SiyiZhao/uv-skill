---
name: uv-dep-manager
description: >
  Audits Python project dependencies by scanning actual import usage,
  reconciles with pyproject.toml, and sets up a uv environment.
  Use /uv-dep-init for first-time setup, /uv-dep-check after code changes.
---

# uv Python Dependency Manager

## /uv-dep-init — 初始化

### Step 1：扫描所有 import

运行以下 Python 代码扫描项目（临时写入并运行）：

```python
import ast, sys
from pathlib import Path

STDLIB = sys.stdlib_module_names
SKIP = {".venv", "venv", "__pycache__", ".git", "dist", "build"}
DEV_DIRS = {"tests", "test", "scripts", "benchmarks"}

def top(name): return name.split(".")[0]
def is_dev(path): return any(p in DEV_DIRS for p in path.parts) or path.name.startswith("test_") or path.name == "conftest.py"

pkgs = {}
for f in Path(".").rglob("*.py"):
    if any(p in SKIP for p in f.parts): continue
    try: tree = ast.parse(f.read_text(errors="ignore"))
    except: continue
    dev = is_dev(f)
    for node in ast.walk(tree):
        optional = isinstance(node, ast.Try) and any(
            h.type is None or (isinstance(h.type, ast.Name) and "ImportError" in h.type.id)
            for h in (node.handlers if isinstance(node, ast.Try) else [])
        )
        names = []
        if isinstance(node, ast.Import): names = [top(a.name) for a in node.names]
        elif isinstance(node, ast.ImportFrom) and node.module and not node.level: names = [top(node.module)]
        for n in names:
            if n in STDLIB or n.startswith("_"): continue
            e = pkgs.setdefault(n, {"files": [], "opt": [], "dev": []})
            key = "opt" if optional else ("dev" if dev else "files")
            if str(f) not in e[key]: e[key].append(str(f))

for pkg, d in sorted(pkgs.items()):
    tag = "[optional]" if not d["files"] and not d["dev"] else ("[dev]" if not d["files"] and not d["opt"] else "")
    src = (d["files"] or d["opt"] or d["dev"])[:2]
    print(f"{pkg:<30} {tag:<12} {', '.join(src)}")
```

### Step 1.5：import 名 → PyPI 包名映射

扫描输出的是 Python import 名，部分与 PyPI 发布名不一致。对照 [import-map.md](import-map.md) 修正，不在表中的用 `uv add <import名>` 尝试，失败则搜索确认。

默认不锁版本（`uv add <pkg>`）。仅在能确定的情况下标注版本约束（如代码中明确用了 `torch.compile` → `>=2.0`）。不确定的，可尝试用 `uv run python -c "import <pkg>; <pkg>.<API>()"` 运行相关 API，若报错信息中包含版本要求则据此标注；仍无法确定的用 ⏳ 标记，留给人类判断。

### Step 2：对照 pyproject.toml

若存在则读取，将扫描结果与声明对比，标注：

- ✅ 已正确声明
- ❌ 缺失（需要添加）
- ⚠️ 约束过严（如 `==x.y` 应改为 `>=x.y`）
- 🗑️ 多余（声明了但未使用）
- 📦 应放入 optional-dependencies
- 🔧 应放入 dependency-groups dev

### Step 3：展示报告，等待确认

> ⏸️ 确认报告无误后再继续

### Step 4：更新 pyproject.toml

展示 diff，再次确认后写入。若文件不存在则创建最小骨架：

```toml
[project]
name = "<目录名>"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = []
```

### Step 5：初始化 uv 环境

1. 询问 Python 版本（`uv python list`，推荐 3.12 或 3.13）
2. 询问 .venv 位置（默认放项目里；若需放外部路径，用软链接指回）
3. 若无 `[project]` 则 `uv init --bare`，然后 `uv venv` + `uv sync`
4. 确保 `.venv` 在 `.gitignore` 中

---

## /uv-dep-check — 维护检查

代码变更后运行。

```bash
# 找出变更的 .py 文件
git diff --name-only HEAD~1 HEAD -- "*.py" 2>/dev/null \
  || git status --short | grep '\.py' | awk '{print $2}'
```

对变更文件提取新增/删除的 import，与当前 pyproject.toml 对比，输出影响报告。

有变化时展示 diff，确认后：

```bash
uv sync
```

---

## 注意事项

- 修改 pyproject.toml 前必须展示 diff 并等待确认
- `uv sync` 出现冲突时逐条列出，不自动强制解决
- `uv.lock` 应提交到 git；`.venv` 不应提交
