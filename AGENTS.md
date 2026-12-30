# Set up itops-rag

Instructions for any AI assistant (Claude, Codex, Cursor, Gemini or another) setting this up on a new computer.

**What it is:** search and cited answers over IT documentation, with a command line, web page and MCP server. Search runs locally and is free. Only written answers use the Claude API.

If this copy has a `private/` folder, you're in the owner's private version. Do the steps here, then read `private/README.md`.

## Prerequisites

git, [uv](https://docs.astral.sh/uv/) and Python 3.11 to 3.13. About 110 MB of models download on first use.

## Clone and install

```bash
git clone https://github.com/chamu262/itops-rag && cd itops-rag
```

```bash
uv venv --python 3.12 .venv
```

```bash
uv pip install -e '.[web,mcp]' --group dev
```

If `uv` says a public package "was not found in the package registry", a global uv config is pointing at a private index. Put `UV_NO_CONFIG=1` in front of the command.

Without uv, use the `venv` and `pip` steps in the README.

## Check it works

```bash
.venv/bin/python -m pytest -q
```

```bash
.venv/bin/itops-rag ingest data/demo/kestrel-cloud
```

```bash
.venv/bin/itops-rag search "MG-401 after macOS update"
```

The search should return a MeshGate ticket or runbook. None of this needs a key.

## Run it

- **Web page:** `.venv/bin/itops-rag serve`, then open http://127.0.0.1:8080.
- **MCP server:** use the `claude mcp add` command in the README. Other clients can copy `examples/mcp-config.json`.

## Secrets

Only `itops-rag ask` needs one: `ANTHROPIC_API_KEY`. **The person** copies `.env.example` to `.env` and adds it. Don't ask for it in chat. `ask --dry-run` works without it.

## Working on it

- Start with `docs/architecture.md` and `docs/how-it-works.md`.
- The public repo uses made-up data only. Real documents, exports and indexes never go in git.
- Never copy anything from `private/` to the public repo.
