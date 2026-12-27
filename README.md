# Claude FlowFrame

[![License: MIT](https://img.shields.io/github/license/frankbria/claude-flowframe)](LICENSE)
[![Follow on X](https://img.shields.io/twitter/follow/FrankBria18044?style=social)](https://x.com/FrankBria18044)

> A small CLI for scripted AI workflows: namespaced key-value state in JSON files, and
> lifecycle hooks that run your own scripts.

FlowFrame is for people who drive Claude Code from shell scripts and want somewhere to keep
state between steps (the prompt, the issue ID, a result) and a fixed place to hang pre-task,
post-task and session-end scripts. It needs no API key and no server: everything lives in
`~/.claude-flowframe/`.

**Status: early prototype (v0.1.0).** Memory and hooks work. The `swarm` commands are a
placeholder: they record a task file per agent role and report `completed`, but no agents
are started (see [Swarm commands](#swarm-commands)).

```text
$ claude-flowframe memory store "issue-123/prompt" "Build REST API" --namespace workflow --metadata '{"issue_id": "123"}'
Stored: issue-123/prompt in namespace 'workflow'
$ claude-flowframe memory query "issue-123/prompt" --namespace workflow
Build REST API
$ claude-flowframe memory list --namespace workflow
Keys in 'workflow':
  - issue-123/prompt
```

## Quick start

Python 3.10 or later. It isn't on PyPI, so install from a clone:

```bash
git clone https://github.com/frankbria/claude-flowframe.git
cd claude-flowframe
uv tool install .          # or: pip install .
claude-flowframe --help
```

It depends on click, pydantic and rich.

## Memory

Each entry is a JSON file holding the key, the value, the namespace and optional metadata.

```bash
claude-flowframe memory store KEY VALUE [--namespace NS] [--metadata JSON]
claude-flowframe memory query KEY [--namespace NS] [--format text|json]
claude-flowframe memory list [--namespace NS]
claude-flowframe memory delete KEY [--namespace NS]
```

- The namespace defaults to `default`. A namespace with `/` in it becomes nested folders.
- The file name is the key with `/` replaced by `_`, so `a/b` and `a_b` are the same entry.
- `query` exits 1 when the key isn't found, so scripts can test for it. `delete` of a
  missing key prints a warning and exits 0.
- `store` overwrites an existing key. It writes a temporary file, then renames it.

From Python, `claude_flowframe.memory.MemoryManager` offers the same operations plus
`get_metadata()`.

## Hooks

```bash
claude-flowframe hooks pre-task --description TEXT --session-id ID
claude-flowframe hooks post-task --task-id ID [--export-metrics]
claude-flowframe hooks session-end --session-id ID [--export-metrics]
```

Each command writes a record to `~/.claude-flowframe/hooks/logs/<id>_<hook>.json`, then
runs `~/.claude-flowframe/hooks/<hook>.sh` if that file exists:

```bash
mkdir -p ~/.claude-flowframe/hooks
# noclobber makes the redirect fail instead of replacing a pre-task.sh you already have
( set -o noclobber
  printf '#!/bin/bash\necho "starting $CLAUDE_FLOWFRAME_SESSION_ID" >> /tmp/flowframe.log\n' \
    > ~/.claude-flowframe/hooks/pre-task.sh ) && chmod +x ~/.claude-flowframe/hooks/pre-task.sh

claude-flowframe hooks pre-task --description "Implement issue 123" --session-id issue-123
```

What to know about hook scripts:

- **The environment is replaced, not extended.** A script sees only
  `CLAUDE_FLOWFRAME_SESSION_ID` and `CLAUDE_FLOWFRAME_EXPORT_METRICS` (`True` or `False`).
  `HOME` is empty and `PATH` falls back to the system default, so tools in `~/.local/bin`,
  a virtualenv or nvm aren't found unless you use full paths. It runs in the folder you ran
  `claude-flowframe` from.
- Output is captured and not shown. If the script exits non-zero, its exit code and output
  go to `hooks/logs/error_<id>.txt`, and the command still prints "executed" and exits 0.
- The script must be executable. If it isn't, the command fails with a Python traceback.
- `--export-metrics` only sets the environment variable. FlowFrame collects no metrics itself.
- **Don't use `/` in a session or task ID.** The log path then points into a folder that
  doesn't exist, and the command fails with `FileNotFoundError`.

## Swarm commands

```bash
claude-flowframe swarm init --namespace NS [--topology hierarchical|mesh|auto] [--max-agents N]
claude-flowframe swarm spawn --namespace NS --objective TEXT --agents coder,tester [--strategy S] [--parallel]
claude-flowframe swarm status --namespace NS [--json]
```

These keep a swarm's configuration and status under `~/.claude-flowframe/swarms/<NS>/`.
`spawn` writes one `task_<n>_<role>.txt` per role (marked `Status: pending`) and then sets
the swarm's status to `completed`. It doesn't start Claude Code or any other agent.
`--topology`, `--max-agents` and `--strategy` are saved in `config.json` but change nothing.
`--parallel` is accepted and ignored: it isn't saved.
`MCPClient` in `mcp_client.py` is a placeholder for the planned Claude Code integration and
isn't called anywhere.

## Development

```bash
uv venv && uv pip install -e ".[dev]"
uv run pytest
uv run ruff check src/
uv run mypy src/
```

The tests cover `MemoryManager` only. `ruff check` and `mypy` currently report findings
(mainly `Optional[...]` style and one return type).

## Contributing

Issues and pull requests are welcome. The aim is to stay small. The obvious gaps are real
agent spawning behind `swarm spawn`, and the hook issues listed above.

## License

MIT. See [LICENSE](LICENSE).

## Credits

Inspired by [claude-flow](https://github.com/ruvnet/claude-flow) by Reuven Cohen, cut down
to a few commands.
