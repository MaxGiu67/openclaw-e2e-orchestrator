# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **documentation repository** containing a practical Italian-language guide for building agentic systems with OpenClaw. The main file is `Guida_OpenClaw_Sistemi_Agentici.md`.

There is no source code, build system, tests, or dependencies to manage.

## Content Structure

The guide covers OpenClaw concepts in this order:

1. **Agentic systems fundamentals** - Input/triggers, reasoning, tools, state/memory, output
2. **OpenClaw components** - Gateway (runtime), Workspace (agent home), Tools vs Skills, Sessions
3. **Three levels of agenticity**:
   - Reactive (chat-driven)
   - Proactive (heartbeat + cron scheduling)
   - Orchestrated (sub-agents, multi-agent, Lobster workflows)
4. **Development setup** - Installation, onboarding, security guardrails
5. **Bootstrap files** - AGENTS.md, SOUL.md, USER.md, TOOLS.md, HEARTBEAT.md
6. **Custom skills** - Structure and precedence rules
7. **Scheduling** - Heartbeat vs cron patterns
8. **Multi-agent coordination** - Sub-agents for parallelism, multi-agent for specialization
9. **Lobster workflows** - Deterministic pipelines with approval gates
10. **Observability** - CLI commands for debugging and monitoring

## Key OpenClaw Concepts

- **Workspace**: Agent's home directory (`~/.openclaw/workspace`) with bootstrap files injected into system prompt
- **Tools**: Primitive capabilities (exec, read/write, cron, browser, message)
- **Skills**: Reusable instruction modules (folders with `SKILL.md`) - not executables
- **Heartbeat**: Periodic runs in main session for batched awareness checks
- **Cron**: Precise scheduling with one-shot or recurring patterns
- **Lobster**: Deterministic shell workflows with approval gates and resume tokens

## Official Documentation

All technical references point to https://docs.openclaw.ai/
