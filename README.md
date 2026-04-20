# hermse-rtk

RTK plugin for Hermes agent that transparently rewrites shell commands to their RTK equivalents, achieving 60-90% LLM token savings.

## Overview

This is a Python plugin for [Hermes](https://github.com/NousResearch/hermes-agent) (AI coding agent by Nous Research) that intercepts `terminal` tool calls and rewrites commands using RTK before execution.

## Installation

### Prerequisites

RTK must be installed and available in `$PATH`:

```bash
brew install rtk
# or
curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
```

### Install via Hermes CLI

```bash
# Install from local directory
hermes plugins install /path/to/hermse-rtk

# Or install from a git repository
hermes plugins install https://github.com/your-org/hermse-rtk
```

### Install via pip

```bash
pip install hermse-rtk
hermes plugins install hermse-rtk
```

### Manual Installation

```bash
mkdir -p ~/.hermes/plugins/rtk-rewrite
cp hermes/__init__.py hermes/plugin.yaml ~/.hermes/plugins/rtk-rewrite/
hermes gateway restart  # if running
```

## How it works

```
Agent runs: terminal(command="git status")
  → Plugin intercepts pre_tool_call hook
  → Calls `rtk rewrite "git status"`
  → Mutates args["command"] = "rtk git status"
  → Agent executes the rewritten command
  → Filtered output reaches LLM (~66% fewer tokens)
```

## Token Savings

| Command | Token savings |
|---------|--------------|
| `git log --stat` | 87% |
| `ls -la` | 78% |
| `git status` | 66% |
| `grep` (single file) | 52% |
| `find -name` | 48% |

## Development

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run tests
pytest hermes/test_rtk_plugin.py -v
```

## License

MIT
