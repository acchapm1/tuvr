# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

An AI-driven HPC software lifecycle manager. A multi-agent Python system that installs, configures, and documents software on HPC clusters using a locally-hosted LLM fine-tuned on site-specific hardware, documentation, and build history. Eliminates the expert-knowledge barrier of traditional HPC package managers.

**No dependency on Spack or EasyBuild** — they are referenced only as prior art. This tool replaces that role entirely.

## Agent OS Documentation

### Product Context
- **Mission & Vision:** @.agent-os/product/mission.md
- **Technical Architecture:** @.agent-os/product/tech-stack.md
- **Development Roadmap:** @.agent-os/product/roadmap.md
- **Decision History:** @.agent-os/product/decisions.md

### Development Standards
- **Code Style:** @~/.agent-os/standards/code-style.md
- **Best Practices:** @~/.agent-os/standards/best-practices.md

### Project Management
- **Active Specs:** @.agent-os/specs/
- **Phase 1 Spec:** @.agent-os/specs/2026-04-01-phase1-cli-foundation/spec.md
- **Phase 1 Tasks:** @.agent-os/specs/2026-04-01-phase1-cli-foundation/tasks.md
- **Spec Planning:** Use `@~/.agent-os/instructions/create-spec.md`
- **Tasks Execution:** Use `@~/.agent-os/instructions/execute-tasks.md`

## Architecture

### Agent Pipeline (file-based handoff)
```
User Request
  → Planning Agent     → TODO.md
  → Coding Agent       → build/install scripts
  → LMOD Agent         → modulefile (.lua)
  → Documentation Agent → usage docs
  → Validation Agent   → test + pass/fail report
```

Each agent operates in the build workspace directory for the software being installed. Agents communicate by reading/writing files — no message bus.

### Install Path Conventions
| Context | Install path | Build workspace |
|---|---|---|
| Cluster-wide | `/packages/apps/<app>/<ver>/` | `/packages/apps/build/<app>/<ver>/` |
| User home | `~/apps/<app>/<ver>/` | `~/apps/build/<app>/<ver>/` |

### Supporting Subsystems
- **Hardware Scanner** — SSH to all nodes, produces JSON cluster inventory
- **Knowledge Ingestion** — ingests wiki, modulefiles, Slurm/build scripts into RAG vector store
- **Slurm Integration** — submits build jobs when GPU/FPGA/large builds needed
- **Site Config** — TOML file with paths, LLM endpoint, cluster name, ticket URL
- **Ticket Generator** — structured template output + configurable ticket system URL

### Phases
- **Phase 1:** Python CLI (`install`, `scan`, `ingest`, `status` commands), runs on cluster as `software` user
- **Phase 2:** FastAPI + React web portal in Docker, adds researcher self-serve and ticket recommendation logic
- **Phase 3:** Fine-tuning pipeline on DGX Spark
- **Phase 4:** Multi-institution open-source release

### LLM Backend
OpenAI-compatible API, defaults to local DGX Spark inference server. Endpoint is a site config value — swappable without code changes.

## Workflow Instructions

When asked to work on this codebase:

1. **First**, check @.agent-os/product/roadmap.md for current priorities
2. **Then**, follow the appropriate instruction file:
   - For new features: @~/.agent-os/instructions/create-spec.md
   - For tasks execution: @~/.agent-os/instructions/execute-tasks.md
3. **Always**, adhere to the standards in the files listed above

## Important Notes

- Product-specific files in `.agent-os/product/` override any global standards
- The `scripts/` directory will contain the institutional LMOD template and example scripts — treat these as canonical references for modulefile generation
- `software` user context: cluster-wide installs run as a dedicated `software` user with elevated permissions to install paths
- SSO for Phase 2 is unresolved — leave auth hooks in the design but don't implement yet
