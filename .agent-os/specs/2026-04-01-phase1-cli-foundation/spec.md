# Spec Requirements Document

> Spec: Phase 1 — Tuvr CLI Foundation
> Created: 2026-04-01
> Status: Planning

## Overview

Build the complete Phase 1 CLI tool for Tuvr — an AI-driven HPC software lifecycle manager. A sysadmin runs a single command and the multi-agent pipeline produces a working software installation, a valid LMOD modulefile written to the cluster's modulefile directory, and user-facing documentation — with no manual intervention required for common cases. All LLM inference runs against a local OpenAI-compatible endpoint (Intel Gaudi 2 interim, DGX Spark target).

## User Stories

### Sysadmin installs cluster-wide software

As an HPC sysadmin, I want to run `tuvr install <name> <version>` and have the system plan, build, install, generate a modulefile, and document the software automatically, so that I spend minutes instead of hours on routine software installs and get consistent, well-documented results every time.

The sysadmin runs the command on a login or build node as the `software` user. Tuvr queries its RAG knowledge base (seeded with the cluster's own docs and scripts), generates a `TODO.md` install plan, writes and executes build/install scripts, generates a modulefile at the configured cluster path, writes documentation, and validates the install — reporting pass/fail at each stage.

### Sysadmin onboards a new cluster

As an HPC sysadmin deploying Tuvr at a new site, I want to run `tuvr scan` to capture the cluster's hardware inventory and `tuvr ingest` to seed the knowledge base with existing scripts and documentation, so that the system has site-specific context before any installs are attempted.

### Sysadmin checks install status

As an HPC sysadmin, I want to run `tuvr status` to see the current state of an in-progress or completed install, so that I can monitor long-running builds or diagnose failures without reading raw log files.

## Spec Scope

1. **Project scaffolding** — Python project with `uv`, `pyproject.toml`, package structure, and a working `tuvr` CLI entry point
2. **Site config system** — `config.toml` governing all site-specific settings including LLM endpoint, install paths, modulefile output directory, template path, domain, privileged users, ticket URL, and cluster name; all settings previously in `createmodule/config.json` superseded by this file
3. **Hardware scanner** — SSH to all cluster nodes, capture CPU model/count, GPU model/count/VRAM, FPGA presence, InfiniBand topology, hostname and IP; output structured JSON inventory to a configured path; gracefully handle unreachable nodes
4. **Knowledge ingestion pipeline** — recursively ingest wiki/HTML docs, existing `.lua` modulefiles, Slurm job scripts, and build scripts from configured source paths into a local ChromaDB vector store with metadata tagging by source type
5. **Planning Agent** — accepts software name, version, and optional requirements; queries RAG + LLM; produces `TODO.md` and `install-plan.json` in the build workspace
6. **Coding Agent** — reads `TODO.md` and `install-plan.json`; writes install/build shell scripts to the build workspace; handles both mamba environment creation and direct compilation paths
7. **LMOD Agent** — reads install plan and installed file tree; generates a complete `.lua` modulefile by reading the template from the path configured in `config.toml`; intelligently fills commented-out sections (setenv, prepend_path, dependencies, source_sh) based on what was installed; writes output to `<modulefile_output_dir>/<name>/<version>.lua`
8. **Documentation Agent** — generates `INSTALL.md` (sysadmin record) and `USAGE.md` (user-facing) in the install directory
9. **Validation Agent** — executes the install scripts, verifies key binaries exist and are executable, loads the modulefile in a clean environment and checks for errors, writes `validation-report.json`
10. **Slurm integration** — detects when a build requires GPU, FPGA, or significant compute; generates and submits a `build.slurm` job script; polls for completion and feeds stdout/stderr back to the pipeline
11. **Ticket template generator** — when a requested install is flagged as requiring sysadmin review, produces a structured plain-text ticket template and a configurable link to the institution's ticket system URL
12. **CLI interface** — `tuvr install`, `tuvr scan`, `tuvr ingest`, `tuvr status` commands via Typer with consistent output formatting and logging

## Out of Scope

- Web UI, REST API, Docker packaging (Phase 2)
- Multi-cluster support (Phase 2)
- User home directory install path (Phase 1.5 — after cluster-wide is stable)
- Fine-tuning pipeline (Phase 3)
- SSO or user authentication (Phase 2)
- Direct ticket system API integration — Phase 1 generates a template only
- Awareness of or interaction with existing Spack installs

## Expected Deliverable

1. A sysadmin on the cluster can run `tuvr install pytorch 2.5.1 --cuda 12.4` and receive a working install at `/packages/apps/pytorch/2.5.1/`, a valid modulefile at `/packages/modulefiles/apps/pytorch/2.5.1.lua`, and generated documentation — with the full agent pipeline run logged to the build workspace
2. A sysadmin can run `tuvr scan` and receive a `cluster-inventory.json` file capturing all reachable nodes' hardware specs
3. A sysadmin can run `tuvr ingest --source /path/to/docs` and have that content queryable by the Planning Agent on the next install
4. All site-specific settings (paths, LLM endpoint, domain, ticket URL) are controlled by a single `config.toml` file with no hardcoded values anywhere in the codebase

## Spec Documentation

- Tasks: @.agent-os/specs/2026-04-01-phase1-cli-foundation/tasks.md
- Technical Specification: @.agent-os/specs/2026-04-01-phase1-cli-foundation/sub-specs/technical-spec.md
- Database Schema: @.agent-os/specs/2026-04-01-phase1-cli-foundation/sub-specs/database-schema.md
- API Specification: @.agent-os/specs/2026-04-01-phase1-cli-foundation/sub-specs/api-spec.md
- Tests Specification: @.agent-os/specs/2026-04-01-phase1-cli-foundation/sub-specs/tests.md
