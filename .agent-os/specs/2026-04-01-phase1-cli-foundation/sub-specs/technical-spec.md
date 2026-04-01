# Technical Specification

This is the technical specification for the spec detailed in @.agent-os/specs/2026-04-01-phase1-cli-foundation/spec.md

> Created: 2026-04-01
> Version: 1.0.0

## Project Structure

```
tuvr/
├── pyproject.toml
├── config.toml.example          # Annotated example — never commit real config
├── README.md
├── scripts/
│   └── createmodule/            # Existing module creation scripts (reference)
├── src/
│   └── tuvr/
│       ├── __init__.py
│       ├── cli.py               # Typer app, all command definitions
│       ├── config.py            # Config loader — reads config.toml, validates, exposes settings
│       ├── agents/
│       │   ├── __init__.py
│       │   ├── base.py          # BaseAgent class: workspace setup, logging, state file r/w
│       │   ├── planning.py      # PlanningAgent
│       │   ├── coding.py        # CodingAgent
│       │   ├── lmod.py          # LmodAgent
│       │   ├── docs.py          # DocumentationAgent
│       │   └── validation.py    # ValidationAgent
│       ├── pipeline.py          # Orchestrates agent sequence, handles failures/restarts
│       ├── scanner.py           # Hardware scanner — SSH to all nodes
│       ├── ingest.py            # Knowledge ingestion pipeline — docs/scripts → ChromaDB
│       ├── rag.py               # RAG query interface wrapping ChromaDB
│       ├── llm.py               # LLM client — thin wrapper around OpenAI SDK
│       ├── slurm.py             # Slurm job generation and submission
│       ├── ticket.py            # Ticket template generator
│       └── utils.py             # Shared utilities
└── tests/
    ├── unit/
    ├── integration/
    └── fixtures/
```

## Technical Requirements

### Config System (`config.toml`)

Single TOML file controls all site-specific settings. Location resolution order:
1. `--config` CLI flag
2. `$TUVR_CONFIG` environment variable
3. `~/.config/tuvr/config.toml`
4. `/etc/tuvr/config.toml`

```toml
[cluster]
name = "sol"
domain = "asu.edu"
privileged_users = ["root", "software"]

[paths]
apps_install = "/packages/apps"
apps_build   = "/packages/apps/build"
modulefiles  = "/packages/modulefiles/apps"
module_template = "/packages/modulefiles/apps/template/module.tmpl"  # Read from live cluster path (Option A)
rag_store    = "/packages/apps/tuvr/rag"
inventory    = "/packages/apps/tuvr/inventory/cluster-inventory.json"

[llm]
base_url  = "https://gaudi2.cluster.asu.edu/v1"   # Swap to DGX Spark URL when available
api_key   = "..."                                   # Or set TUVR_LLM_API_KEY env var
model     = "meta-llama/Llama-3.1-70B-Instruct"    # Configurable — whatever is served
max_tokens = 4096
temperature = 0.2                                   # Low temp for deterministic build decisions

[scanner]
ssh_user     = "software"
ssh_key_path = "/home/software/.ssh/id_ed25519"
node_list    = "/etc/tuvr/nodelist.txt"            # One hostname per line, or CIDR range
timeout_sec  = 10

[ticket]
system = "servicenow"
url    = "https://asu.service-now.com/sp?id=sc_cat_item&sys_id=..."
```

All settings previously in `scripts/createmodule/config.json` (`output_dir`, `domain`, `module_template`, `privileged_users`) are superseded by this file. The `createmodule` script remains unchanged as a standalone tool.

### Agent Base Class

All agents inherit from `BaseAgent`:
- Accept a `workspace_dir` (the build directory for this install)
- Read input artifacts from workspace
- Write output artifacts to workspace
- Write a `<agent-name>-state.json` on completion: `{status, timestamp, artifacts_produced, errors}`
- Pipeline checks state files to determine whether to skip, re-run, or fail

This makes the pipeline **resumable** — if the LMOD Agent fails, re-running skips Planning and Coding and restarts from LMOD.

### Agent Workspace Layout

For a cluster-wide install of `pytorch 2.5.1`:
```
/packages/apps/build/pytorch/2.5.1/
├── TODO.md                    # Planning Agent output
├── install-plan.json          # Planning Agent output (structured)
├── install.sh                 # Coding Agent output
├── build.slurm                # Slurm job script (if needed)
├── pytorch-2.5.1.lua          # LMOD Agent output (before moving to modulefile dir)
├── INSTALL.md                 # Documentation Agent output
├── USAGE.md                   # Documentation Agent output
├── validation-report.json     # Validation Agent output
├── planning-state.json
├── coding-state.json
├── lmod-state.json
├── docs-state.json
├── validation-state.json
└── logs/
    ├── planning.log
    ├── coding.log
    ├── lmod.log
    ├── docs.log
    └── validation.log
```

### LLM Client (`llm.py`)

Thin wrapper around the OpenAI Python SDK. All agents call through this interface — never instantiate the OpenAI client directly in agent code.

```python
class TuvrLLM:
    def complete(self, system_prompt: str, user_prompt: str) -> str: ...
    def complete_with_context(self, system_prompt: str, user_prompt: str, rag_context: list[str]) -> str: ...
```

The `base_url`, `api_key`, and `model` come from config. Switching from Gaudi 2 to DGX Spark is a `config.toml` edit, not a code change.

### Planning Agent

**Input:** Software name, version, optional flags (--cuda, --mpi, --compiler)
**RAG query:** Searches vector store for: existing modulefiles for similar software, build scripts that succeeded, hardware inventory entries relevant to requested features (GPU nodes if CUDA requested)
**LLM prompt:** System prompt includes cluster hardware summary + retrieved RAG context. User prompt is the install request. Output is structured JSON parsed into `install-plan.json`.
**Output artifacts:** `TODO.md` (human-readable checklist), `install-plan.json` (structured: install_type, dependencies, build_steps, requires_gpu, requires_slurm, install_path, modulefile_path)

### Coding Agent

**Input:** `install-plan.json`, `TODO.md`
**Logic:** Determines install path (mamba env vs. direct compile). Generates `install.sh` — environment-explicit (no assumed module state, all paths absolute or loaded explicitly).
**Output artifacts:** `install.sh`, optionally `build.slurm`

### LMOD Agent

**Input:** `install-plan.json`, installed file tree (walks `install_path` after Coding Agent runs)
**Template source:** Reads from `config.paths.module_template` — the live cluster path (Option A). Falls back to `scripts/createmodule/module.tmpl` if cluster path is unreachable.
**LLM task:** Given the template, the install plan, and the actual installed file tree (bin/, lib/, include/ contents), fill in all relevant sections: `setenv`, `prepend_path`, `load()` dependencies, `source_sh`. Leave commented-out sections that don't apply.
**Output artifacts:** `<name>-<version>.lua` in workspace, then copied to `<modulefile_output_dir>/<name>/<version>.lua`

### Hardware Scanner

- Reads node list from `config.scanner.node_list`
- SSH to each node using Paramiko with key-based auth
- Per node: runs `lscpu`, `nvidia-smi --query-gpu=name,memory.total --format=csv,noheader`, `lspci | grep -i fpga`, `ibstat`, `hostname -f`, `cat /proc/meminfo | grep MemTotal`
- Writes one JSON object per node, aggregated into `cluster-inventory.json`
- Unreachable nodes logged with `status: unreachable` — does not abort
- Summary printed to stdout on completion

### Knowledge Ingestion

- Source types auto-detected by file extension: `.lua` → modulefile, `.sh`/`.slurm` → script, `.md`/`.html`/`.txt` → documentation
- Each chunk stored in ChromaDB with metadata: `{source_type, source_path, app_name (if detectable), date_ingested}`
- Re-ingesting a path that was previously ingested updates existing records (upsert by source_path hash)
- ChromaDB store persists at `config.paths.rag_store`

### Slurm Integration

- Planning Agent sets `requires_slurm: true` in `install-plan.json` when: CUDA requested, FPGA requested, or estimated build time > threshold
- Coding Agent generates `build.slurm` with appropriate `#SBATCH` directives (partition, GPUs, time, output log path)
- `slurm.py` submits via `sbatch`, captures job ID, polls `squeue` until completion, streams output log back to pipeline
- Build workspace path passed as working directory in the Slurm script

### Ticket Generator

- Triggered when Planning Agent determines install requires sysadmin review (license-restricted software, unusual hardware, multi-user scope)
- Generates a plain-text ticket body with: software name/version, requesting user, hardware requirements, justification, proposed install path, expected users
- Appends `config.ticket.url` as a clickable link
- Printed to stdout and written to `ticket-template.txt` in the workspace

## External Dependencies

- **typer** — CLI framework. Well-maintained, type-safe, generates help text automatically.
- **tomllib** (stdlib, Python 3.11+) — TOML config parsing. No external dependency needed.
- **openai** — LLM client SDK. Used for OpenAI-compatible API calls to Gaudi 2 / DGX Spark.
- **chromadb** — Embedded vector store. No server required, runs fully on-premise, persistent storage.
- **paramiko** — SSH client for hardware scanner. Mature, widely used in HPC tooling.
- **rich** — Terminal output formatting. Consistent, readable CLI output for long-running pipeline operations.
- **pytest** — Test framework.
- **pytest-mock** — Mocking for LLM and SSH calls in tests.
