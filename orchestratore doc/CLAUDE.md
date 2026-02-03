# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

BMAD Auto-Test System: a Docker-based CI/CD system that autonomously runs Playwright E2E tests and fixes bugs using Claude AI agents in a feedback loop. When a developer pushes a commit containing "fai test", the system automatically creates a test branch, runs tests via a QA Agent (Sonnet), and if tests fail, dispatches a Dev Agent (Opus 4.5) to fix bugs. This loop repeats until all tests pass or max iterations (default 10) are reached.

The project documentation and commit messages use Italian language conventions.

## Architecture

```
Monitor (polling-monitor.js)  ──HTTP POST──►  Orchestrator (orchestrator-server.js)
     │                                              │
     │ polls GitHub every 30s                       │ creates test-auto-* branch
     │ detects "fai test" commits                   │ spawns agents via run-agent.sh
     │ ignores loop-generated commits               │ manages test/fix loop
     │                                              │
     │                                         ┌────┴────┐
     │                                    QA Agent    Dev Agent
     │                                   (Sonnet)    (Opus 4.5)
     │                                         └────┬────┘
     │                                              │
     └──────── shared volumes: projects/, logs/ ────┘
```

**State machine via commit messages**: The system uses commit message keywords to drive the loop — no database or external state store.
- `"fai test"` — trigger keyword (developer initiates)
- `"ok"` — QA Agent signals all tests pass → merge to main
- `"bug da risolvere"` — QA Agent signals test failures → Dev Agent runs
- `"test da realizzare"` — Dev Agent signals fixes applied → QA Agent re-runs

**Per-repo config override**: Projects can include `.claude/test-auto-config.md` to override keywords, models, max iterations, and timeout. The orchestrator extracts values via regex from markdown formatting.

### Key Components

- **`docker/monitor/polling-monitor.js`** — Node.js polling service (Alpine container). Maintains persistent state in `/app/state/repo-state.json`. Communicates with orchestrator via `http://orchestrator:3456/trigger`.
- **`docker/orchestrator/orchestrator-server.js`** — HTTP server on port 3456 with `/health`, `/status`, `/trigger` endpoints. Manages active loops in a `Map`. Spawns agents via `/usr/local/bin/run-agent` shell script. Sends Slack notifications on completion.
- **`docker/scripts/run-agent.sh`** — Invokes `claude -p` CLI with `--dangerously-skip-permissions --max-turns 50 --output-format stream-json`. Injects CLAUDE.md content and BMAD context variables into the prompt.
- **`docker/scripts/agent-entrypoint.sh`** — Container entrypoint for agent images. Substitutes `[PROJECT_PATH]`, `[BRANCH_NAME]`, `[N]`, `[TIMESTAMP]` placeholders in CLAUDE.md before passing to Claude CLI.
- **`docker/agents/bmad-qa/CLAUDE.md`** — QA Agent instructions: run Playwright tests, generate `test-results/bugs.md` with structured bug reports, commit with appropriate keyword.
- **`docker/agents/bmad-dev/CLAUDE.md`** — Dev Agent instructions: read bugs.md, implement fixes respecting architecture.md patterns, generate `test-results/fixes-applied.md`, commit with keyword.

### Docker Services

| Service | Dockerfile | Base Image | Starts |
|---------|-----------|------------|--------|
| monitor | Dockerfile.monitor | node:20-alpine | Always (docker-compose up) |
| orchestrator | Dockerfile.orchestrator | node:20-bookworm | Always (depends on monitor) |
| qa-agent | Dockerfile.agent | playwright:v1.40.0-jammy | On-demand (profile: agents) |
| dev-agent | Dockerfile.agent | playwright:v1.40.0-jammy | On-demand (profile: agents) |
| dashboard | Dockerfile.dashboard | — | Optional (profile: dashboard) |

## Common Commands

```bash
# Start the system (monitor + orchestrator)
docker-compose up -d

# Stop all services
docker-compose down

# Rebuild images (after code changes)
docker-compose build --no-cache

# View logs
docker-compose logs -f                    # all services
docker-compose logs -f orchestrator       # single service

# Check orchestrator health and status
curl http://localhost:3456/health
curl http://localhost:3456/status

# Enter a running container for debugging
docker-compose exec orchestrator bash
docker-compose exec monitor bash

# Run an agent container manually
docker-compose run --rm qa-agent bash

# Clean everything including volumes
docker-compose down -v
```

## Configuration

**Required**: `docker/.env` (copy from `.env.example`) — must set `ANTHROPIC_API_KEY`.

**Repository setup**: `docker/config/repos.json` — defines repositories to monitor, with `localPath`, `remoteUrl`, `mainBranch`, polling settings, and defaults for `qaModel`, `devModel`, `maxIterations` (10), `agentTimeout` (900s).

**SSH**: Host `~/.ssh` is mounted read-only into containers for GitHub access. Ensure `ssh-keyscan github.com >> ~/.ssh/known_hosts` has been run.

## Code Conventions

- Pure Node.js (no TypeScript, no bundler, no external npm dependencies beyond Claude Code CLI)
- All services use `require()` (CommonJS)
- Logging format: `[ISO-timestamp] [LEVEL] message` written to both stdout and file
- Git user in containers: `BMAD Test Agent <bmad-test@docker.local>`
- Config is reloaded every 5 minutes in both monitor and orchestrator
