# uv-dep-manager

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) skill for auditing Python dependencies and setting up [uv](https://docs.astral.sh/uv/) environments.

## What it does

- Scans your actual code to find every third-party import
- Analyzes usage context to determine if version constraints are needed
- Reconciles findings with `pyproject.toml`
- Sets up a uv environment with optional `.venv` symlink for shared/HPC systems
- Detects dependency changes after code edits

## Install

```bash
# User-level (all projects)
git clone https://github.com/YOUR_USERNAME/uv-dep-manager ~/.claude/skills/uv-dep-manager

# Project-level
git clone https://github.com/YOUR_USERNAME/uv-dep-manager .claude/skills/uv-dep-manager
```

## Usage

```
/uv-dep-init    # first-time setup
/uv-dep-check   # after code changes
```

Or just describe what you want — Claude Code auto-activates the skill when you mention migrating to uv or fixing dependencies.

## Requirements

- Claude Code (Pro / Max / Team / Enterprise)
- [uv](https://docs.astral.sh/uv/getting-started/installation/) installed
