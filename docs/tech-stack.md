# Technical Stack

> Last Updated: 2026-04-01
> Version: 1.0.0

## Core Language
- **Language:** Python 3.11+
- **Package Manager:** uv (for the tool itself); mamba/conda for managed HPC environments

## Agent Framework
- **Multi-Agent Orchestration:** Custom file-based handoff (agents communicate via shared filesystem directories)
- **LLM Client:** OpenAI-compatible Python SDK (works with local inference servers)
- **LLM Backend:** Self-hosted on Nvidia DGX Spark; OpenAI-compatible API (configurable endpoint)

## Phase 1: CLI Application
- **Framework:** Typer (CLI) or Click
- **Config:** TOML (site configuration file)
- **Logging:** Python stdlib logging + structured output

## Phase 2: Web UI + API
- **API Framework:** FastAPI
- **Web UI:** React + Vite + TailwindCSS
- **Containerization:** Docker (runs on a docker-capable cluster node)
- **Note:** Cluster compute jobs use Apptainer (rootless); Docker only for the web service node

## HPC Integration
- **Job Scheduler:** Slurm (via subprocess / `sbatch` calls)
- **Module System:** LMOD (Lua-based)
- **Container Runtime (cluster):** Apptainer

## Knowledge Ingestion & RAG
- **Vector Store:** TBD (ChromaDB or similar embeddable option preferred for on-premise deployment)
- **Embeddings:** Local model on DGX Spark
- **Ingestion Sources:** Wiki/HTML docs, existing modulefiles, working Slurm scripts, build scripts

## Hardware Scanner
- **Protocol:** SSH to all cluster nodes (using existing `software` user credentials or dedicated scan user)
- **Data Format:** JSON per node, aggregated cluster inventory file

## Install Path Conventions
- **Cluster-wide app installs:** `/packages/apps/<appname>/<version>/`
- **Cluster-wide build workspace:** `/packages/apps/build/<appname>/<version>/`
- **Cluster-wide Spack (existing):** `/packages/apps/spack/21/opt/spack/...` (read-only awareness, no writes)
- **User installs:** `~/apps/<appname>/<version>/`
- **User build workspace:** `~/apps/build/<appname>/<version>/`
- **Agent working directories:** Under the relevant build workspace path

## Infrastructure
- **Deployment (Phase 1):** Runs directly on cluster login/build node as `software` user
- **Deployment (Phase 2):** Docker on dedicated docker-capable cluster node
- **Code Repository:** GitHub — standalone `tuvr` repo (cloned at `tools/omd/ai/DGXSpark/tuvr/`)
- **SSO:** TBD — investigate institutional SSO options (SAML, LDAP, CAS) for Phase 2

## Ticketing
- **Initial Integration:** ServiceNow (configurable URL per site)
- **Interface:** Template-based ticket generation with pluggable backend
