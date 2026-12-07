# Umutcan Yılmaz

Open-source developer building **zero-plaintext MCP security tooling**, **multi-agent Git worktree workflows**, and **production cloud/ERP automation** in Python, TypeScript, and Go.

- Website: [umutcanyilmaz.com](https://umutcanyilmaz.com)
- Contact: [contact@umutcanyilmaz.com](mailto:contact@umutcanyilmaz.com)

---

## Featured Open-Source Projects

### [`openbao-mcp`](https://github.com/UmutcanYilmaz/openbao-mcp) — Zero-Dependency OpenBao & Vault KV v2 MCP + Credential Injector
- **Zero third-party runtime dependencies** (100% Python 3.10+ standard library) to keep secret-handling pathways auditable and supply-chain safe.
- **`openbao-mcp` (stdio JSON-RPC 2.0 MCP Server):** AppRole authentication with lease-TTL caching, automatic `403` token renewal, multi-mount KV v2 isolation, and context-safe secret discovery (`include_values: false` by default).
- **`openbao-mcp-exec` (Zero-Plaintext Launcher):** Eliminates hardcoded API tokens from `.mcp.json`, `~/.claude.json`, `~/.codex/config.toml`, and IDE configs by resolving KV v2 secrets in memory and `execvp`-wrapping any `uvx`, `npx`, or `pnpm dlx` MCP server.

### [`paseo-powerpack`](https://github.com/UmutcanYilmaz/paseo-powerpack) — Git Checkpoints, Worktree PR Inbox & Multi-Agent DAG Workflows
- **Non-Destructive Git Checkpoints (`refs/paseo-checkpoints/`):** Snapshots tracked, modified, and untracked files via temporary Git index files with automatic `auto-before-rewind` recovery snapshots and 1-click worktree forking.
- **Multi-Repo GitHub PR Inbox:** Discovers local repositories, lists open pull requests via `gh`, and checks out sibling worktrees with optional review-agent launch.
- **DAG Agent Pipelines:** Runs multi-stage asynchronous coding, security-review, and QA pipelines across `claude`, `codex`, `opencode-acp`, and `mistral-vibe`.
