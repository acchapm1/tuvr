# API Specification

This is the API specification for the spec detailed in @.agent-os/specs/2026-04-01-phase1-cli-foundation/spec.md

> Created: 2026-04-01
> Version: 1.0.0

## Overview

Phase 1 has no HTTP API — the interface is the CLI. This document specifies the internal Python interfaces between components so agents and subsystems have stable contracts.

---

## `TuvrConfig`

```python
# src/tuvr/config.py

@dataclass
class ClusterConfig:
    name: str
    domain: str
    privileged_users: list[str]

@dataclass
class PathsConfig:
    apps_install: str       # /packages/apps
    apps_build: str         # /packages/apps/build
    modulefiles: str        # /packages/modulefiles/apps
    module_template: str    # /packages/modulefiles/apps/template/module.tmpl
    rag_store: str
    inventory: str

@dataclass
class LLMConfig:
    base_url: str
    api_key: str
    model: str
    max_tokens: int
    temperature: float

@dataclass
class ScannerConfig:
    ssh_user: str
    ssh_key_path: str
    node_list: str
    timeout_sec: int

@dataclass
class TicketConfig:
    system: str
    url: str

@dataclass
class TuvrConfig:
    cluster: ClusterConfig
    paths: PathsConfig
    llm: LLMConfig
    scanner: ScannerConfig
    ticket: TicketConfig

def load_config(path: str | None = None) -> TuvrConfig: ...
```

---

## `TuvrLLM`

```python
# src/tuvr/llm.py

class TuvrLLM:
    def __init__(self, config: LLMConfig): ...

    def complete(
        self,
        system_prompt: str,
        user_prompt: str
    ) -> str:
        """Single-turn completion. Returns model response as string."""

    def complete_with_context(
        self,
        system_prompt: str,
        user_prompt: str,
        rag_context: list[str]
    ) -> str:
        """Injects RAG context chunks into the system prompt before completion."""
```

---

## `RAGStore`

```python
# src/tuvr/rag.py

class RAGStore:
    def __init__(self, store_path: str): ...

    def ingest(
        self,
        file_path: str,
        source_type: str,          # 'modulefile' | 'build_script' | 'slurm_script' | 'documentation'
        cluster_name: str,
        app_name: str = ""
    ) -> int:
        """Ingest a file into the vector store. Returns number of chunks stored."""

    def query(
        self,
        query_text: str,
        n_results: int = 5,
        filter_source_type: str | None = None
    ) -> list[str]:
        """Return top-n matching document chunks as plain strings."""
```

---

## `BaseAgent`

```python
# src/tuvr/agents/base.py

@dataclass
class AgentResult:
    status: str                    # 'completed' | 'failed' | 'skipped'
    artifacts: list[str]           # Paths of files produced
    errors: list[str]

class BaseAgent:
    def __init__(
        self,
        workspace_dir: str,
        config: TuvrConfig,
        llm: TuvrLLM,
        rag: RAGStore
    ): ...

    def run(self) -> AgentResult: ...            # Implemented by each subclass
    def is_complete(self) -> bool: ...           # Checks <agent>-state.json
    def write_state(self, result: AgentResult) -> None: ...
    def read_workspace_file(self, filename: str) -> str: ...
    def write_workspace_file(self, filename: str, content: str) -> None: ...
```

---

## `InstallPipeline`

```python
# src/tuvr/pipeline.py

@dataclass
class InstallRequest:
    app_name: str
    version: str
    features: list[str]            # e.g. ['cuda=12.4', 'mpi=openmpi']
    install_context: str           # 'cluster' | 'user'
    requesting_user: str | None

class InstallPipeline:
    def __init__(self, config: TuvrConfig): ...

    def run(self, request: InstallRequest) -> None:
        """
        Runs agents in sequence: Planning → Coding → LMOD → Docs → Validation.
        Skips any agent whose state.json reports 'completed'.
        Stops and reports on first 'failed' agent.
        """

    def resume(self, workspace_dir: str) -> None:
        """Resume a previously interrupted pipeline from its last completed agent."""

    def status(self, workspace_dir: str) -> dict: ...
```

---

## `HardwareScanner`

```python
# src/tuvr/scanner.py

@dataclass
class NodeSpec:
    hostname: str
    status: str                    # 'reachable' | 'unreachable'
    cpu: dict | None
    memory_gb: int | None
    gpus: list[dict]
    fpga: list[dict]
    infiniband: dict | None
    ip: str | None
    error: str | None

class HardwareScanner:
    def __init__(self, config: TuvrConfig): ...

    def scan_all(self) -> list[NodeSpec]:
        """SSH to all nodes in node_list. Returns results for all nodes."""

    def scan_node(self, hostname: str) -> NodeSpec:
        """Scan a single node."""

    def write_inventory(self, nodes: list[NodeSpec], output_path: str) -> None:
        """Write cluster-inventory.json."""
```

---

## `KnowledgeIngestor`

```python
# src/tuvr/ingest.py

@dataclass
class IngestResult:
    files_processed: int
    chunks_stored: int
    files_skipped: int
    errors: list[str]

class KnowledgeIngestor:
    def __init__(self, config: TuvrConfig, rag: RAGStore): ...

    def ingest_path(
        self,
        source_path: str,
        recursive: bool = True
    ) -> IngestResult:
        """Ingest all supported files under source_path."""

    def ingest_file(self, file_path: str) -> int:
        """Ingest a single file. Returns chunks stored."""
```

---

## `SlurmRunner`

```python
# src/tuvr/slurm.py

@dataclass
class SlurmJob:
    job_id: str
    script_path: str
    status: str               # 'submitted' | 'running' | 'completed' | 'failed'
    exit_code: int | None

class SlurmRunner:
    def __init__(self, config: TuvrConfig): ...

    def submit(self, script_path: str) -> SlurmJob: ...
    def poll(self, job: SlurmJob) -> SlurmJob: ...
    def wait_for_completion(self, job: SlurmJob, poll_interval_sec: int = 30) -> SlurmJob: ...
    def get_output(self, job: SlurmJob) -> str: ...
```

---

## CLI Commands

```
tuvr install <name> <version> [OPTIONS]
  --cuda TEXT          CUDA version requirement (e.g. 12.4)
  --mpi TEXT           MPI variant requirement
  --compiler TEXT      Compiler requirement
  --user               Install to user home dir instead of cluster-wide
  --resume             Resume a previously interrupted install
  --config PATH        Path to config.toml (overrides default search)

tuvr scan [OPTIONS]
  --output PATH        Override inventory output path
  --node TEXT          Scan a single node only

tuvr ingest <source_path> [OPTIONS]
  --type TEXT          Force source type (modulefile|build_script|slurm_script|documentation)
  --no-recurse         Do not recurse into subdirectories

tuvr status <name> <version> [OPTIONS]
  --json               Output as JSON instead of formatted table
```
