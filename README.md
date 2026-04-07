# local-mcp

Docker Compose configurations for running MCP servers locally.

## Services

- [qmd](#qmd) — Hybrid search engine for local markdown knowledge bases

---

## qmd

[qmd](https://github.com/tobi/qmd) indexes local markdown files and exposes a hybrid search MCP server combining BM25 keyword search, vector similarity, and LLM re-ranking — all running on-device.

### Prerequisites

- Docker and Docker Compose
- ~3 GB disk space for GGUF model downloads (cached after first run)

### Setup

1. Place your markdown files in `qmd/notes/`:

   ```
   qmd/
   └── notes/
       ├── my-notes.md
       └── ...
   ```

2. Start the server:

   ```bash
   docker compose up -d
   ```

   On first boot, qmd downloads ~3 GB of GGUF models. Wait for the health check to pass before connecting a client:

   ```bash
   docker compose ps          # check health status
   curl localhost:8181/health # should return {"status":"ok",...}
   ```

3. To re-index after adding or changing files:

   ```bash
   docker compose restart qmd
   ```

   Or exec into the container:

   ```bash
   docker compose exec qmd qmd update
   ```

### Using with Claude Code

Add the following to your Claude Code settings (`~/.claude/settings.json`):

```json
{
  "mcpServers": {
    "qmd": {
      "type": "http",
      "url": "http://localhost:8181/mcp"
    }
  }
}
```

Then restart Claude Code. You can verify the server is connected by running `/mcp` in the Claude Code prompt — `qmd` should appear with its four tools: `query`, `get`, `multi_get`, and `status`.

### Configuration

To customize collections, edit the `configs.qmd-index.content` block in `docker-compose.yml`:

```yaml
configs:
  qmd-index:
    content: |
      collections:
        notes:
          path: /data/notes
          pattern: "**/*.md"
          context:
            "/": "Brief description of what these notes contain"
```

To disable GPU (CPU-only mode), add `QMD_LLAMA_GPU: "false"` under `environment` in `docker-compose.yml`.
