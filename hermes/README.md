# RTK Plugin for Hermes

Transparently rewrites shell commands executed via Hermes's `terminal` tool to their RTK equivalents, achieving 60-90% LLM token savings.

This is the Hermes equivalent of the Claude Code hooks in `hooks/claude/rtk-rewrite.sh` and the OpenClaw plugin in `openclaw/`.

## How it works

The plugin registers a `pre_tool_call` hook that intercepts `terminal` tool calls. When the agent runs a command like `git status`, the plugin delegates to `rtk rewrite` which returns the optimized command (e.g. `rtk git status`). The compressed output enters the agent's context window, saving tokens.

All rewrite logic lives in RTK itself (`rtk rewrite`). This plugin is a thin delegate -- when new filters are added to RTK, the plugin picks them up automatically with zero changes.

```
Agent runs: terminal(command="cargo test --nocapture")
  → Plugin intercepts pre_tool_call hook
  → Calls `rtk rewrite "cargo test --nocapture"`
  → Mutates args["command"] = "rtk cargo test --nocapture"
  → Agent executes the rewritten command
  → Filtered output reaches LLM (~90% fewer tokens)
```

## Installation

### Prerequisites

RTK must be installed and available in `$PATH`:

```bash
brew install rtk
# or
curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
```

### Install the plugin

#### Method 1: Manual installation

```bash
# Copy the plugin to Hermes's plugins directory
mkdir -p ~/.hermes/plugins/rtk-rewrite
cp hermes/__init__.py hermes/plugin.yaml ~/.hermes/plugins/rtk-rewrite/

# Restart the gateway (if running)
hermes gateway restart
```

#### Method 2: Install via Hermes CLI

```bash
# Install from local directory
hermes plugins install /path/to/hermse-rtk

# Or install from a git repository
hermes plugins install https://github.com/your-org/hermse-rtk
```

#### Method 3: Install via pip (if published)

```bash
pip install hermse-rtk
hermes plugins install hermse-rtk
```

## Configuration

The plugin is enabled by default when RTK is found in `$PATH`. To disable it, add to `~/.hermes/config.yaml`:

```yaml
plugins:
  disabled:
    - rtk-rewrite
```

## Architecture

Hermes uses a Python plugin system with lifecycle hooks. Plugins live in `~/.hermes/plugins/<name>/` and must contain:

- `plugin.yaml` — manifest (name, version, hooks declared)
- `__init__.py` — module with a `register(ctx)` function

The `register(ctx)` function receives a `PluginContext` that provides:
- `ctx.register_hook(name, callback)` — subscribe to lifecycle events
- `ctx.register_tool(...)` — add new tools to the agent

This plugin uses the `pre_tool_call` hook, which fires before every tool execution with `tool_name`, `args` (mutable dict), and `task_id`. Mutating `args["command"]` in-place rewrites the command before the terminal executes it.

## What gets rewritten

Everything that `rtk rewrite` supports (30+ commands). See the [full command list](https://github.com/rtk-ai/rtk#commands).

## What's NOT rewritten

Handled by `rtk rewrite` guards:
- Commands already using `rtk`
- Piped commands (`|`, `&&`, `;`) — handled by RTK's compound command logic
- Heredocs (`<<`)
- Commands without an RTK filter

## Measured savings

| Command | Token savings |
|---------|--------------|
| `git log --stat` | 87% |
| `ls -la` | 78% |
| `git status` | 66% |
| `grep` (single file) | 52% |
| `find -name` | 48% |

## Graceful degradation

The plugin is **non-blocking** — it never prevents a command from executing:

- RTK binary not found: warning logged, plugin disabled (no hook registered)
- `rtk rewrite` times out (>2s): command passes through unchanged
- `rtk rewrite` crashes: command passes through unchanged
- `rtk rewrite` returns exit code 1 (no equivalent): command passes through unchanged
- Non-terminal tool calls: hook returns immediately (no-op)

## Testing

```bash
# Run the test suite (26 tests)
cd /path/to/hermse-rtk
python -m pytest hermes/test_rtk_plugin.py -v
```

Tests cover: binary detection, rewrite logic, hook behavior, edge cases, error handling, and full integration flow.

## Development

### Project Structure

```
hermse-rtk/
├── hermes/
│   ├── __init__.py              # Thin delegate to `rtk rewrite` (~75 lines)
│   ├── plugin.yaml              # Manifest declaring pre_tool_call hook
│   ├── README.md                # Installation, architecture, usage docs
│   └── test_rtk_plugin.py       # 26 tests (binary detection, rewrite, hooks, edge cases)
├── pyproject.toml               # Package metadata for pip installation
└── README.md                    # Project overview
```

### Design principles

- **Thin delegate**: all rewrite logic in `rtk rewrite` (Rust registry)
- **Graceful degradation**: never blocks command execution
- **In-place mutation**: Hermes passes a mutable dict, no return value needed
- **2-second timeout** on rtk rewrite subprocess
- **Zero dependencies**: uses only Python stdlib (`subprocess`, `shutil`, `logging`)

## License

MIT — same as RTK.
