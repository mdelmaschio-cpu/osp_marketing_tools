# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

An MCP (Model Context Protocol) server that exposes Open Strategy Partners' marketing methodology guides as tools consumable by any MCP-compatible LLM client (Claude Desktop, Cursor, LibreChat, etc.). The server itself contains no AI logic — it serves structured Markdown prompt-guides that instruct the LLM how to apply OSP methodologies.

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

## Dependency Management

`requirements.txt` is a compiled lockfile — do not edit it manually.

```bash
# Recompile after changing pyproject.toml dependencies
uv pip compile pyproject.toml -o requirements.txt
```

## Docker

```bash
docker build -t osp-marketing-tools .
docker run -p 8000:8000 osp-marketing-tools
```

## Architecture

The entire codebase is two things: one server file and a set of Markdown guides.

**`src/osp_marketing_tools/server.py`** — Registers tools with FastMCP. Every tool follows the same pattern: find the script directory, open a `*-llm.md` file, and return its content as `{"success": True, "data": {"content": "..."}}`.

**`src/osp_marketing_tools/*-llm.md`** — The actual methodology content that gets served. Each file is a comprehensive prompt-guide for a specific OSP marketing discipline:

| File | Tool | Purpose |
|---|---|---|
| `codes-llm.md` | `get_editing_codes` | OSP semantic editing codes |
| `guide-llm.md` | `get_writing_guide` | OSP technical writing guide |
| `meta-llm.md` | `get_meta_guide` | Meta titles, descriptions, slugs |
| `product-value-map-llm.md` | `get_value_map_positioning_guide` | Product positioning & value maps |
| `on-page-seo-guide.md` | `get_on_page_seo_guide` | On-page SEO optimization |

## Adding a New Tool

1. Create `src/osp_marketing_tools/your-topic-llm.md` with the methodology content.
2. Add an `@mcp.tool()` async function in `server.py` that reads it — copy the pattern from any existing tool exactly.
3. The tool name visible to LLM clients is derived from the function name.

There are no tests in this repository.
