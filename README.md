# uv-skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) skill for taking over Python projects with messy or missing dependency management and getting them onto [uv](https://docs.astral.sh/uv/).

## Why this exists

Writing your own project? Just `uv add`. This skill is for the other case — inheriting someone else's code where dependencies are a mess: missing `pyproject.toml`, stale `requirements.txt`, undeclared imports, or production and test dependencies jumbled together. It scans the actual codebase, figures out what's needed, and sets everything up so you can get to work.

## Install

```bash
# User-level (all projects)
git clone https://github.com/SiyiZhao/uv-skill ~/.claude/skills/uv-skill

# Project-level
git clone https://github.com/SiyiZhao/uv-skill .claude/skills/uv-skill
```

## Usage

```
/uv-dep-init    # first-time setup
/uv-dep-check   # after code changes
```

Or just describe what you want — Claude Code auto-activates the skill when you mention migrating to uv or fixing dependencies.

## Requirements

- Claude Code (Pro / Max / Team / Enterprise)
- [uv](https://docs.astral.sh/uv/) installed

<details>
<summary>Install uv</summary>

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# With pipx
pipx install uv

# With Homebrew
brew install uv
```

Verify: `uv --version`
</details>
