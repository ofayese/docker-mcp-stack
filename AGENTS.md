# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is an Infrastructure-as-Code project (Docker MCP Stack) — a Docker Compose-based platform for running multiple open-source AI/LLM models locally with MCP integration. There is no application source code to compile; the codebase consists of Docker Compose configs, shell scripts, Nginx configs, and Prometheus configs.

### Development tools

- **Markdown linting**: `npx markdownlint "**/*.md" --config .markdownlint.json` (the Makefile `lint-docs` target uses PowerShell and does not work on Linux)
- **Shell script linting**: `shellcheck run.sh scripts/*.sh`
- **Docker Compose validation**: `docker compose -f compose.yaml config --quiet`
- Standard commands documented in `Makefile` (`make help`) and `README.md`

### Key caveats

- The AI model runner images (`ai/smollm2`, `ai/llama3`, etc.) are Docker Desktop Model Runner images, **not** standard Docker Hub images. They cannot be pulled or run in a standard Docker environment or cloud VM. Only standard images like `postgres:15-alpine`, `nginx:alpine`, and `prom/prometheus:latest` can be pulled.
- The `compose.yaml` postgres service uses `user: "999:999"`, `read_only: true`, and `cap_drop: ALL` security hardening. In a nested Docker (Docker-in-Docker) environment, this causes permission errors. To test PostgreSQL, run it directly: `docker run -d --name mcp-postgres-demo -e POSTGRES_DB=mcp -e POSTGRES_USER=mcp -e POSTGRES_PASSWORD=mcp_password -p 5432:5432 postgres:15-alpine`
- The `run.sh` script has a structural issue (incomplete `case` statement at line 478 before `main()` definition) that causes shellcheck parse errors. This is a pre-existing issue in the codebase.
- The `lint-docs` and `lint-docs-fix` Makefile targets invoke PowerShell (`scripts/lint-docs.ps1`), which is unavailable on Linux. Use `npx markdownlint` directly instead.
