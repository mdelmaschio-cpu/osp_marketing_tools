# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

An MCP (Model Context Protocol) server that exposes Open Strategy Partners' marketing methodology guides as tools consumable by any MCP-compatible LLM client (Claude Desktop, Cursor, LibreChat, etc.). The server itself contains no AI logic — it serves structured Markdown prompt-guides that instruct the LLM how to apply OSP methodologies.

## Repository Layout

```
osp_marketing_tools/
├── src/osp_marketing_tools/
│   ├── __init__.py
│   ├── server.py                   # FastMCP server — the only Python logic
│   ├── codes-llm.md                # OSP semantic editing codes
│   ├── guide-llm.md                # OSP technical writing guide
│   ├── meta-llm.md                 # Meta titles, descriptions, slugs
│   ├── product-value-map-llm.md    # Product positioning & value maps
│   └── on-page-seo-guide.md        # On-page SEO optimization
├── pyproject.toml                  # Package config and dependencies
├── requirements.txt                # Compiled lockfile (do not edit)
├── uv.lock                         # uv lockfile (do not edit)
├── Dockerfile                      # Multi-stage Docker build
├── smithery.yaml                   # Smithery.ai MCP deployment config
└── license                         # CC Attribution-ShareAlike 4.0
```

The entire codebase is two things: one server file and a set of Markdown guides. There are no tests.

## Development Setup

This project uses [uv](https://github.com/astral-sh/uv) as the package manager.

```bash
# Install dependencies and create virtualenv
uv sync

# Install in editable mode (alternative)
uv pip install -e .
```

## Running the Server

```bash
# Run via the installed entry point
uv run osp_marketing_tools

# Or run directly
uv run python src/osp_marketing_tools/server.py

# Remote install and run (as end-users do)
uvx --from git+https://github.com/open-strategy-partners/osp_marketing_tools@main osp_marketing_tools
```

The server uses stdio transport (MCP default). It does not bind to a network port when run locally.

## Dependency Management

`requirements.txt` is a compiled lockfile — do not edit it manually.

```bash
# Recompile after changing pyproject.toml dependencies
uv pip compile pyproject.toml -o requirements.txt
```

Python version constraint: `>=3.10, <3.14`.

Core runtime dependencies: `mcp[cli]`, `aiohttp==3.11.11`.

## Docker

The Dockerfile is a multi-stage build (`python:3.10-slim` base). The final image runs the server directly via Python, not through uv.

```bash
docker build -t osp-marketing-tools .
docker run -p 8000:8000 osp-marketing-tools
```

## Architecture

**`src/osp_marketing_tools/server.py`** — Registers tools with FastMCP. Every content tool follows the same pattern:

```python
@mcp.tool()
async def get_some_guide() -> dict:
    """Docstring describing the methodology."""
    script_dir = os.path.dirname(os.path.abspath(__file__))
    try:
        with open(os.path.join(script_dir, 'some-guide.md'), 'r') as f:
            content = f.read()
            return {"success": True, "data": {"content": content}}
    except FileNotFoundError:
        return {"success": False, "error": "Required file '...' not found in script directory"}
```

`health_check()` is the only tool that doesn't read a file — it returns a static status/version dict.

**`src/osp_marketing_tools/*-llm.md`** — The actual methodology content that gets served. Each file is a comprehensive prompt-guide for a specific OSP marketing discipline:

| File | Tool name | Purpose |
|---|---|---|
| `codes-llm.md` | `get_editing_codes` | OSP semantic editing codes (4 categories, ~50 codes) |
| `guide-llm.md` | `get_writing_guide` | OSP technical writing guide (structure, flow, style) |
| `meta-llm.md` | `get_meta_guide` | Meta titles, descriptions, URL slugs for web content |
| `product-value-map-llm.md` | `get_value_map_positioning_guide` | Product positioning, value cases, taglines, feature maps |
| `on-page-seo-guide.md` | `get_on_page_seo_guide` | On-page SEO (intent, keywords, structured data, linking) |

The tool name visible to LLM clients is derived from the Python function name.

## Deployment Targets

- **Local / direct**: `uv run osp_marketing_tools` (stdio transport)
- **Docker**: port 8000, multi-stage build
- **Smithery.ai**: configured via `smithery.yaml` (stdio, no config schema required)
- **Remote uvx**: `uvx --from git+https://...@main osp_marketing_tools`

## Adding a New Tool

1. Create `src/osp_marketing_tools/your-topic-llm.md` with the methodology content.
2. Add an `@mcp.tool()` async function in `server.py` — copy the pattern from any existing content tool exactly (same error handling, same return shape).
3. The function name becomes the tool name exposed to clients.
4. No registration step needed — FastMCP discovers decorated functions automatically.

## Key Conventions

- All tool functions are `async` and return `dict`.
- Success response shape: `{"success": True, "data": {"content": "<markdown string>"}}`
- Error response shape: `{"success": False, "error": "<message>"}`
- Only `FileNotFoundError` is caught — no other exception handling in tool bodies.
- File paths are always resolved relative to `__file__` using `os.path.dirname(os.path.abspath(__file__))`, never hardcoded.
- The logger (`get_logger(__name__)`) is defined at module level but the import is deferred inside the function to keep startup fast.
- `main()` wraps `mcp.run()` in a try/except and re-raises, providing a visible error message before propagating.
- No external HTTP calls, databases, or state — every tool is a pure file read.
